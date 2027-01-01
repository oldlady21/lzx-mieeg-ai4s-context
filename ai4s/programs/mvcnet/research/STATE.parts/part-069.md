# State 阅读分段 69

完整脱敏文件：`ai4s/programs/mvcnet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`b33e7c73ae8f99cedf1826b019198b5cbb302b9510022e3b30aa4e40fac38f82`。UTF-8 字节范围：[34000000, 34406103) / 34406103。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
": 9.823702767160203,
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
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-coextent-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-coextent-v1",
      "round_id": "mvcnet-md5-coextent-v1",
      "run": {
        "bundle_id": "2026-12-30_mvcnet_coextent_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 3.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 296,
        "recorded_at": "2026-12-30T06:49:01.013161+00:00",
        "round_id": "mvcnet-md5-coextent-v1",
        "run_prefix": "2026-12-30_mvcnet_coextent_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-30T06:54:05.603380+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-30_mvcnet_coextent_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-30T06:54:57.561738+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-30_mvcnet_coextent_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-30T06:55:57.271352+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-30_mvcnet_coextent_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "c7136dd103b8f3bf1e24295666ccb9eb634ccd85eed4893ebaff67b79732a2f2",
                "execution_seconds": 56.56320834159851,
                "queue_seconds": 0.8347635269165039,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-30_mvcnet_coextent_lab10-full-w1",
                "transaction_id": "2026-12-30_mvcnet_coextent_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 57.397971868515015
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-30T07:28:35.327274+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-30_mvcnet_coextent_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "c7136dd103b8f3bf1e24295666ccb9eb634ccd85eed4893ebaff67b79732a2f2",
                "execution_seconds": 1761.373018026352,
                "queue_seconds": 7.618211507797241,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-30_mvcnet_coextent_lab10-full-w1",
                "transaction_id": "2026-12-30_mvcnet_coextent_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1768.9912295341492
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-30T07:39:26.259489+00:00",
            "result": {
              "analysis_receipt_sha256": "24d436643bdfd4f37a05a2ee18699544ec4b7d5c6fc85617cf31f5acc7ff1e22",
              "artifact_manifest_sha256": "78480cd1d501ca306275adb430684e35c3c0180e89a76efd056f2ac3ec5c3088",
              "contract_sha256": "c7136dd103b8f3bf1e24295666ccb9eb634ccd85eed4893ebaff67b79732a2f2",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-30_mvcnet_coextent_lab10-full-w1",
              "transaction_id": "2026-12-30_mvcnet_coextent_lab10-tx",
              "transfer_bytes": 70811468,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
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
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cocompact-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-cocompact-v1",
      "round_id": "mvcnet-md5-cocompact-v1",
      "run": {
        "bundle_id": "2026-12-30_mvcnet_cocompact_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 2.25,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 296,
        "recorded_at": "2026-12-30T08:43:02.203326+00:00",
        "round_id": "mvcnet-md5-cocompact-v1",
        "run_prefix": "2026-12-30_mvcnet_cocompact_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-30T08:44:15.776512+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-30_mvcnet_cocompact_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-30T08:44:21.842867+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-30_mvcnet_cocompact_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-30T08:44:39.084115+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-30_mvcnet_cocompact_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "6c1529d075436e7f67734749072f0c85f037528ea7fd09542aa56d82aaa77dc1",
                "execution_seconds": 14.073534965515137,
                "queue_seconds": 0.806903600692749,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-30_mvcnet_cocompact_lab10-full-w1",
                "transaction_id": "2026-12-30_mvcnet_cocompact_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 14.880438566207886
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-30T09:13:40.285077+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-30_mvcnet_cocompact_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "6c1529d075436e7f67734749072f0c85f037528ea7fd09542aa56d82aaa77dc1",
                "execution_seconds": 1485.2957165241241,
                "queue_seconds": 3.4045755863189697,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-30_mvcnet_cocompact_lab10-full-w1",
                "transaction_id": "2026-12-30_mvcnet_cocompact_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1488.7002921104431
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-30T09:33:01.403288+00:00",
            "result": {
              "analysis_receipt_sha256": "773703f006dab245ba5478f29bdfa1c3c0ba9b883a9e79583ef4f41cb6973cd8",
              "artifact_manifest_sha256": "f25b73460ea5a9a02227ad7e0d6db2f8afd3fd8743d6be4e0e4850411aa29f5b",
              "contract_sha256": "6c1529d075436e7f67734749072f0c85f037528ea7fd09542aa56d82aaa77dc1",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-30_mvcnet_cocompact_lab10-full-w1",
              "transaction_id": "2026-12-30_mvcnet_cocompact_lab10-tx",
              "transfer_bytes": 86111879,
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
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cuejoint-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-cuejoint-v1",
      "round_id": "mvcnet-md5-cuejoint-v1",
      "run": {
        "bundle_id": "2026-12-30_mvcnet_cuejoint_lab10-bundle",
        "compact_mvcnet_v5_history": true,
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 9.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 592,
        "recorded_at": "2026-12-30T13:33:13.777864+00:00",
        "round_id": "mvcnet-md5-cuejoint-v1",
        "run_prefix": "2026-12-30_mvcnet_cuejoint_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-30T13:34:50.757729+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-30_mvcnet_cuejoint_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-30T13:34:56.273667+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-30_mvcnet_cuejoint_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-30T13:35:04.325229+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-30_mvcnet_cuejoint_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "3f14a0fffe078472d64742ca2252422c9a6d1dcf6f84843a4ecb191f5c7c29ae",
                "execution_seconds": 5.623729228973389,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-30_mvcnet_cuejoint_lab10-full-w1",
                "transaction_id": "2026-12-30_mvcnet_cuejoint_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 5.623729228973389
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-30T14:12:24.273917+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-30_mvcnet_cuejoint_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "3f14a0fffe078472d64742ca2252422c9a6d1dcf6f84843a4ecb191f5c7c29ae",
                "execution_seconds": 1887.9256026744843,
                "queue_seconds": 2.975416660308838,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-30_mvcnet_cuejoint_lab10-full-w1",
                "transaction_id": "2026-12-30_mvcnet_cuejoint_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1890.901019334793
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-30T14:32:03.654905+00:00",
            "result": {
              "analysis_receipt_sha256": "e3bfaadc5de67c502d62536a93974e09da16310733c295f96367301120bdb8c3",
              "artifact_manifest_sha256": "88f1fd7ebc421e4dc14b143f287157d3d42f23344ff0eace3778340632a5bf64",
              "contract_sha256": "3f14a0fffe078472d64742ca2252422c9a6d1dcf6f84843a4ecb191f5c7c29ae",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-30_mvcnet_cuejoint_lab10-full-w1",
              "transaction_id": "2026-12-30_mvcnet_cuejoint_lab10-tx",
              "transfer_bytes": 143923023,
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
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cuepeer-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-cuepeer-v1",
      "round_id": "mvcnet-md5-cuepeer-v1",
      "run": {
        "bundle_id": "2026-12-30_mvcnet_cuepeer_lab10-bundle",
        "compact_mvcnet_v5_history": true,
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 12.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 370,
        "recorded_at": "2026-12-30T15:36:15.464480+00:00",
        "round_id": "mvcnet-md5-cuepeer-v1",
        "run_prefix": "2026-12-30_mvcnet_cuepeer_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-30T15:37:40.131850+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-30_mvcnet_cuepeer_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-30T15:37:45.416439+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-30_mvcnet_cuepeer_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-30T15:38:14.198104+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-30_mvcnet_cuepeer_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "b88b09d5156527d443eec15b9e1cd5f1a15f56ad05fed04078128c6509030ce8",
                "execution_seconds": 25.712352752685547,
                "queue_seconds": 0.9927971363067627,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-30_mvcnet_cuepeer_lab10-full-w1",
                "transaction_id": "2026-12-30_mvcnet_cuepeer_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 26.70514988899231
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-30T16:04:12.243952+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-30_mvcnet_cuepeer_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "b88b09d5156527d443eec15b9e1cd5f1a15f56ad05fed04078128c6509030ce8",
                "execution_seconds": 1546.679924249649,
                "queue_seconds": 3.0116465091705322,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-30_mvcnet_cuepeer_lab10-full-w1",
                "transaction_id": "2026-12-30_mvcnet_cuepeer_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1549.6915707588196
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-30T16:09:13.778396+00:00",
            "result": {
              "analysis_receipt_sha256": "a1f6ff527b6d88e40957dfc0902580ae626286b1e7e64705c5cad9a8fbe70284",
              "artifact_manifest_sha256": "e7abe18d9dd121cbf69d16be7d8ad611d72e3904551db82479317685f5bf7ad8",
              "contract_sha256": "b88b09d5156527d443eec15b9e1cd5f1a15f56ad05fed04078128c6509030ce8",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-30_mvcnet_cuepeer_lab10-full-w1",
              "transaction_id": "2026-12-30_mvcnet_cuepeer_lab10-tx",
              "transfer_bytes": 199770949,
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
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cuecross-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-cuecross-v1",
      "round_id": "mvcnet-md5-cuecross-v1",
      "run": {
        "bundle_id": "2026-12-31_mvcnet_cuecross_lab10-bundle",
        "compact_mvcnet_v5_history": true,
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 12.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 370,
        "recorded_at": "2026-12-30T16:40:52.485947+00:00",
        "round_id": "mvcnet-md5-cuecross-v1",
        "run_prefix": "2026-12-31_mvcnet_cuecross_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-30T16:42:21.402940+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-31_mvcnet_cuecross_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-30T16:42:26.688166+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-31_mvcnet_cuecross_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-30T16:42:51.858427+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "qualification",
              "run_id": "2026-12-31_mvcnet_cuecross_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "fc03f3b72893a2b3681549bc2d467536103217ce8445b873163500f805865c49",
                "execution_seconds": 6.4869468212127686,
                "queue_seconds": 15.555075407028198,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-31_mvcnet_cuecross_lab10-full-w1",
                "transaction_id": "2026-12-31_mvcnet_cuecross_lab10-tx",
                "waiting_for_resources": true,
                "wall_seconds": 22.042022228240967
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-30T17:46:17.865970+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-31_mvcnet_cuecross_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "fc03f3b72893a2b3681549bc2d467536103217ce8445b873163500f805865c49",
                "execution_seconds": 3581.4592611789703,
                "queue_seconds": 169.5962016582489,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-31_mvcnet_cuecross_lab10-full-w1",
                "transaction_id": "2026-12-31_mvcnet_cuecross_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3751.0554628372192
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-30T17:51:31.237268+00:00",
            "result": {
              "analysis_receipt_sha256": "fb7b3918767af0511be6993632136eba3ee614b427d89e21461d722b8e0f06aa",
              "artifact_manifest_sha256": "48f2c1948f1f93ed507dcb978b7d28a8d43c95625e3e07b858a4a251109fede4",
              "contract_sha256": "fc03f3b72893a2b3681549bc2d467536103217ce8445b873163500f805865c49",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-31_mvcnet_cuecross_lab10-full-w1",
              "transaction_id": "2026-12-31_mvcnet_cuecross_lab10-tx",
              "transfer_bytes": 199722791,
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
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cuetoken-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-cuetoken-v1",
      "round_id": "mvcnet-md5-cuetoken-v1",
      "run": {
        "bundle_id": "2026-12-31_mvcnet_cuetoken_lab10-bundle",
        "compact_mvcnet_v5_history": true,
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 12.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 370,
        "recorded_at": "2026-12-30T18:19:34.506781+00:00",
        "round_id": "mvcnet-md5-cuetoken-v1",
        "run_prefix": "2026-12-31_mvcnet_cuetoken_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-30T18:21:02.159998+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-31_mvcnet_cuetoken_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-30T18:21:07.399364+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-31_mvcnet_cuetoken_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-30T18:21:29.925761+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "qualification",
              "run_id": "2026-12-31_mvcnet_cuetoken_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "a59589d1cc8b542f7fff613ce7870d1e3c1203e4d10b0502d44fa36ccfb3eab7",
                "execution_seconds": 7.008160591125488,
                "queue_seconds": 11.816452503204346,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-31_mvcnet_cuetoken_lab10-full-w1",
                "transaction_id": "2026-12-31_mvcnet_cuetoken_lab10-tx",
                "waiting_for_resources": true,
                "wall_seconds": 18.824613094329834
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-30T19:27:37.020529+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-31_mvcnet_cuetoken_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "a59589d1cc8b542f7fff613ce7870d1e3c1203e4d10b0502d44fa36ccfb3eab7",
                "execution_seconds": 3718.6021530628204,
                "queue_seconds": 218.57699370384216,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-31_mvcnet_cuetoken_lab10-full-w1",
                "transaction_id": "2026-12-31_mvcnet_cuetoken_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3937.1791467666626
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-30T19:32:06.311619+00:00",
            "result": {
              "analysis_receipt_sha256": "1f594bac6cb654c5183b65d1e0fa3a9a09b35ee04aae0ac8c884628a426f064d",
              "artifact_manifest_sha256": "504b8d3e09414a5d181b54fc8784b3a36037b62951f55234fd65346f6f17060b",
              "contract_sha256": "a59589d1cc8b542f7fff613ce7870d1e3c1203e4d10b0502d44fa36ccfb3eab7",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-31_mvcnet_cuetoken_lab10-full-w1",
              "transaction_id": "2026-12-31_mvcnet_cuetoken_lab10-tx",
              "transfer_bytes": 199833526,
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
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cueband-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-cueband-v1",
      "round_id": "mvcnet-md5-cueband-v1",
      "run": {
        "bundle_id": "2026-12-31_mvcnet_cueband_lab10-bundle",
        "compact_mvcnet_v5_history": true,
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 12.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 370,
        "recorded_at": "2026-12-30T19:57:52.926065+00:00",
        "round_id": "mvcnet-md5-cueband-v1",
        "run_prefix": "2026-12-31_mvcnet_cueband_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-30T19:59:13.426577+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-31_mvcnet_cueband_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-30T19:59:18.877119+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-31_mvcnet_cueband_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-30T19:59:43.487474+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-31_mvcnet_cueband_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "7d9afc0574555858aab9d6c7e7146b15f11f2d9b0329eefda888e263551cb0a5",
                "execution_seconds": 20.335208415985107,
                "queue_seconds": 0.9065144062042236,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-31_mvcnet_cueband_lab10-full-w1",
                "transaction_id": "2026-12-31_mvcnet_cueband_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 21.24172282218933
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-30T21:11:58.434021+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-31_mvcnet_cueband_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "7d9afc0574555858aab9d6c7e7146b15f11f2d9b0329eefda888e263551cb0a5",
                "execution_seconds": 4036.545063495636,
                "queue_seconds": 250.8516697883606,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-31_mvcnet_cueband_lab10-full-w1",
                "transaction_id": "2026-12-31_mvcnet_cueband_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4287.396733283997
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-30T21:16:21.177030+00:00",
            "result": {
              "analysis_receipt_sha256": "a949af1bf97c37d057cc60dd920c173b399e28da5bc142415de459db79449b1d",
              "artifact_manifest_sha256": "d3d85e7c5253c6b8b471c573bf413160fd0e8842965d8b1f9ef7a8f2ea3129d7",
              "contract_sha256": "7d9afc0574555858aab9d6c7e7146b15f11f2d9b0329eefda888e263551cb0a5",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-31_mvcnet_cueband_lab10-full-w1",
              "transaction_id": "2026-12-31_mvcnet_cueband_lab10-tx",
              "transfer_bytes": 200344125,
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
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cuepair-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-cuepair-v1",
      "round_id": "mvcnet-md5-cuepair-v1",
      "run": {
        "bundle_id": "2026-12-31_mvcnet_cuepair_lab10-bundle",
        "compact_mvcnet_v5_history": true,
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 10.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 370,
        "recorded_at": "2026-12-30T21:45:27.988898+00:00",
        "round_id": "mvcnet-md5-cuepair-v1",
        "run_prefix": "2026-12-31_mvcnet_cuepair_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-30T21:46:40.766237+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-31_mvcnet_cuepair_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-30T21:46:45.852020+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-31_mvcnet_cuepair_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-30T21:47:09.887550+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-31_mvcnet_cuepair_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "34fed36dc27e4f5973a337a0bc45637ed69b2f4b9c95ee39b632f5c9619efc36",
                "execution_seconds": 19.32988739013672,
                "queue_seconds": 0.666041374206543,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-31_mvcnet_cuepair_lab10-full-w1",
                "transaction_id": "2026-12-31_mvcnet_cuepair_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 19.99592876434326
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-30T22:25:30.067899+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-31_mvcnet_cuepair_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "34fed36dc27e4f5973a337a0bc45637ed69b2f4b9c95ee39b632f5c9619efc36",
                "execution_seconds": 2266.427064180374,
                "queue_seconds": 2.3780784606933594,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-31_mvcnet_cuepair_lab10-full-w1",
                "transaction_id": "2026-12-31_mvcnet_cuepair_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2268.8051426410675
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-30T22:29:55.712024+00:00",
            "result": {
              "analysis_receipt_sha256": "caa9646a71a951691f402cb00cccc510cfbc391f0cac9a6c3527679942a40fde",
              "artifact_manifest_sha256": "7710da9679f5f122832d709bf5d21d7655dcf7a8f79dd3bd49bff7a002548d12",
              "contract_sha256": "34fed36dc27e4f5973a337a0bc45637ed69b2f4b9c95ee39b632f5c9619efc36",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-31_mvcnet_cuepair_lab10-full-w1",
              "transaction_id": "2026-12-31_mvcnet_cuepair_lab10-tx",
              "transfer_bytes": 224379491,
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
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cuerival-v1-cost1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-cuerival-v1-cost1",
      "round_id": "mvcnet-md5-cuerival-v1-cost1",
      "run": {
        "bundle_id": "2026-12-31_mvcnet_cuerival_lab10_cost1-bundle",
        "compact_mvcnet_v5_history": true,
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 10.25,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 148,
        "recorded_at": "2026-12-30T23:34:30.328029+00:00",
        "round_id": "mvcnet-md5-cuerival-v1-cost1",
        "run_prefix": "2026-12-31_mvcnet_cuerival_lab10_cost1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-30T23:35:47.000832+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-31_mvcnet_cuerival_lab10_cost1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-30T23:35:51.957131+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-31_mvcnet_cuerival_lab10_cost1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-30T23:36:10.712354+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-31_mvcnet_cuerival_lab10_cost1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "79139e1cbbb6ab91a809834af114eb9d707b7c9b003c44f979bdab88b1ed1c4c",
                "execution_seconds": 14.655028104782104,
                "queue_seconds": 0.7421448230743408,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-31_mvcnet_cuerival_lab10_cost1-full-w1",
                "transaction_id": "2026-12-31_mvcnet_cuerival_lab10_cost1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 15.397172927856445
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-31T02:50:25.627170+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-31_mvcnet_cuerival_lab10_cost1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "79139e1cbbb6ab91a809834af114eb9d707b7c9b003c44f979bdab88b1ed1c4c",
                "execution_seconds": 11517.823177814484,
                "queue_seconds": 1.562199354171753,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-31_mvcnet_cuerival_lab10_cost1-full-w1",
                "transaction_id": "2026-12-31_mvcnet_cuerival_lab10_cost1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 11519.385377168655
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-31T02:52:24.680079+00:00",
            "result": {
              "analysis_receipt_sha256": "2e3f47cb35c3c720dbf14df869bbfd30a943d8876eb27e1899563d30f4dde746",
              "artifact_manifest_sha256": "3c025bd466f7ecd3eb02437703f0bbd39e2079e1b1efd091d80725e5fb87a48c",
              "contract_sha256": "79139e1cbbb6ab91a809834af114eb9d707b7c9b003c44f979bdab88b1ed1c4c",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-31_mvcnet_cuerival_lab10_cost1-full-w1",
              "transaction_id": "2026-12-31_mvcnet_cuerival_lab10_cost1-tx",
              "transfer_bytes": 86172826,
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
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cuegain-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-cuegain-v1",
      "round_id": "mvcnet-md5-cuegain-v1",
      "run": {
        "bundle_id": "2026-12-31_mvcnet_cuegain_lab10-bundle",
        "compact_mvcnet_v5_history": true,
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 6.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 370,
        "recorded_at": "2026-12-31T03:37:02.247512+00:00",
        "round_id": "mvcnet-md5-cuegain-v1",
        "run_prefix": "2026-12-31_mvcnet_cuegain_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-31T03:38:11.159051+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-31_mvcnet_cuegain_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-31T03:38:16.272477+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-31_mvcnet_cuegain_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-31T03:38:23.234980+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-31_mvcnet_cuegain_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "bd3ae4c762e9f8f518962d6def7c503695b4744c14db212f1420ce290adc8b53",
                "execution_seconds": 4.781748533248901,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-31_mvcnet_cuegain_lab10-full-w1",
                "transaction_id": "2026-12-31_mvcnet_cuegain_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4.781748533248901
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-31T04:11:50.848838+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-31_mvcnet_cuegain_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "bd3ae4c762e9f8f518962d6def7c503695b4744c14db212f1420ce290adc8b53",
                "execution_seconds": 1989.4610917568207,
                "queue_seconds": 3.037635087966919,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-31_mvcnet_cuegain_lab10-full-w1",
                "transaction_id": "2026-12-31_mvcnet_cuegain_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1992.4987268447876
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-31T04:16:01.435900+00:00",
            "result": {
              "analysis_receipt_sha256": "9d71f1e17ed2843f08bc9260adadd8314f1b2a257ff00f4d83e5ab0bb0ec8be1",
              "artifact_manifest_sha256": "bc36ba09970484ce25a7a1982b70fd50affcc6f6e294a36b75473c8007eb44b7",
              "contract_sha256": "bd3ae4c762e9f8f518962d6def7c503695b4744c14db212f1420ce290adc8b53",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-31_mvcnet_cuegain_lab10-full-w1",
              "transaction_id": "2026-12-31_mvcnet_cuegain_lab10-tx",
              "transfer_bytes": 199893560,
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
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cuemarg-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-cuemarg-v1",
      "round_id": "mvcnet-md5-cuemarg-v1",
      "run": {
        "bundle_id": "2026-12-31_mvcnet_cuemarg_lab10-bundle",
        "compact_mvcnet_v5_history": true,
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 5.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 370,
        "recorded_at": "2026-12-31T05:01:32.161520+00:00",
        "round_id": "mvcnet-md5-cuemarg-v1",
        "run_prefix": "2026-12-31_mvcnet_cuemarg_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-31T05:02:47.048542+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-31_mvcnet_cuemarg_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-31T05:02:52.344103+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-31_mvcnet_cuemarg_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-31T05:02:59.919205+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-31_mvcnet_cuemarg_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "192456f56954a8cfe0616b951c39cd9d1a93ff248a08d0b9cb4aa79af544899f",
                "execution_seconds": 5.284530878067017,
                "queue_seconds": 0.0,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-31_mvcnet_cuemarg_lab10-full-w1",
                "transaction_id": "2026-12-31_mvcnet_cuemarg_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 5.284530878067017
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-31T07:14:16.351282+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-31_mvcnet_cuemarg_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "192456f56954a8cfe0616b951c39cd9d1a93ff248a08d0b9cb4aa79af544899f",
                "execution_seconds": 6897.305797100067,
                "queue_seconds": 2.892491102218628,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-31_mvcnet_cuemarg_lab10-full-w1",
                "transaction_id": "2026-12-31_mvcnet_cuemarg_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 6900.198288202286
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-31T07:52:00.146759+00:00",
            "result": {
              "analysis_receipt_sha256": "573d881e7dd96df20fd0961abcea98cf746a9c37ba943f6dae53eea868049b03",
              "artifact_manifest_sha256": "d75e815f99a31fb050d4db41165e694e851c70dc28fd0e08abb09df382a86afa",
              "contract_sha256": "192456f56954a8cfe0616b951c39cd9d1a93ff248a08d0b9cb4aa79af544899f",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-31_mvcnet_cuemarg_lab10-full-w1",
              "transaction_id": "2026-12-31_mvcnet_cuemarg_lab10-tx",
              "transfer_bytes": 218357373,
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
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cuevote-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-cuevote-v1",
      "round_id": "mvcnet-md5-cuevote-v1",
      "run": {
        "bundle_id": "2026-12-31_mvcnet_cuevote_lab10-bundle",
        "compact_mvcnet_v5_history": true,
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 2.25,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 296,
        "recorded_at": "2026-12-31T08:36:47.974400+00:00",
        "round_id": "mvcnet-md5-cuevote-v1",
        "run_prefix": "2026-12-31_mvcnet_cuevote_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-31T08:45:53.143157+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-31_mvcnet_cuevote_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-31T08:46:09.238464+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-31_mvcnet_cuevote_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-31T08:46:38.119535+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-31_mvcnet_cuevote_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "34159d65e060c72ece0c9eee7d66f938ebcd03ef6944ca6dc86733c9fde69d7b",
                "execution_seconds": 25.8419189453125,
                "queue_seconds": 0.9676389694213867,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-31_mvcnet_cuevote_lab10-full-w1",
                "transaction_id": "2026-12-31_mvcnet_cuevote_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 26.809557914733887
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-31T10:16:05.734210+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-31_mvcnet_cuevote_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "34159d65e060c72ece0c9eee7d66f938ebcd03ef6944ca6dc86733c9fde69d7b",
                "execution_seconds": 1540.6596171855927,
                "queue_seconds": 3.000178098678589,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-31_mvcnet_cuevote_lab10-full-w1",
                "transaction_id": "2026-12-31_mvcnet_cuevote_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1543.6597952842712
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-31T10:29:44.848737+00:00",
            "result": {
              "analysis_receipt_sha256": "59e7d00d279b95882ae1708cd378312b358dcfc42b3e3758154df6f209bc9e4e",
              "artifact_manifest_sha256": "5d4179bb6f93bcc7103cc7e4f11a85553097cd81ec609fbba9ae39bfaf224220",
              "contract_sha256": "34159d65e060c72ece0c9eee7d66f938ebcd03ef6944ca6dc86733c9fde69d7b",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-31_mvcnet_cuevote_lab10-full-w1",
              "transaction_id": "2026-12-31_mvcnet_cuevote_lab10-tx",
              "transfer_bytes": 216637687,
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
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cuegrid-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-cuegrid-v1",
      "round_id": "mvcnet-md5-cuegrid-v1",
      "run": {
        "bundle_id": "2026-12-31_mvcnet_gridclock_lab10-bundle",
        "compact_mvcnet_v5_history": true,
        "contract": "ai4s/programs/mvcnet/research/lean_factor_20261231/grid/mvcnet-md5-cuegrid-v1.yaml",
        "contract_sha256": "45cea1b2cabc7d20b6323a088f34f2a84c1c02cc137bf2385594d45cb5ed0b06",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 3.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 148,
        "recorded_at": "2027-01-01T03:07:42.657622+00:00",
        "registration_recheck": "698639eeb0581b50be18c40d38bb387e3d6e4df655a114635b584a9633929622",
        "replacement_reason_class": "USER_AUTHORIZED_REDEPLOYMENT",
        "replaces_interrupted_run": "2026-12-31_mvcnet_cuegrid_lab10-full-w1",
        "round_id": "mvcnet-md5-cuegrid-v1",
        "run_prefix": "2026-12-31_mvcnet_gridclock_lab10",
        "source_scientific_fits": 0,
        "source_task_attempts": 0,
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2027-01-01T03:11:41.489689+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-31_mvcnet_gridclock_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2027-01-01T03:13:15.091283+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-31_mvcnet_gridclock_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2027-01-01T03:13:33.736111+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-31_mvcnet_gridclock_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "45cea1b2cabc7d20b6323a088f34f2a84c1c02cc137bf2385594d45cb5ed0b06",
                "execution_seconds": 15.507888078689575,
                "queue_seconds": 0.9529237747192383,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-31_mvcnet_gridclock_lab10-full-w1",
                "transaction_id": "2026-12-31_mvcnet_gridclock_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 16.460811853408813
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2027-01-01T03:34:45.912345+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-31_mvcnet_gridclock_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "45cea1b2cabc7d20b6323a088f34f2a84c1c02cc137bf2385594d45cb5ed0b06",
                "execution_seconds": 1243.3977041244507,
                "queue_seconds": 2.9241700172424316,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-31_mvcnet_gridclock_lab10-full-w1",
                "transaction_id": "2026-12-31_mvcnet_gridclock_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1246.3218741416931
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2027-01-01T03:36:18.814644+00:00",
            "result": {
              "analysis_receipt_sha256": "692d87a542ba4b1588eb02b482f92cb124467440c9cea625c4f0f3fab72fffe0",
              "artifact_manifest_sha256": "8e151e9444e6340cc0f3bfadefff7b355a52a188c6975cbaa2366710d28f591e",
              "contract_sha256": "45cea1b2cabc7d20b6323a088f34f2a84c1c02cc137bf2385594d45cb5ed0b06",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-31_mvcnet_gridclock_lab10-full-w1",
              "transaction_id": "2026-12-31_mvcnet_gridclock_lab10-tx",
              "transfer_bytes": 108395992,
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
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cueremix-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-cueremix-v1",
      "round_id": "mvcnet-md5-cueremix-v1",
      "run": {
        "bundle_id": "2027-01-01_mvcnet_cueremix_lab10-bundle",
        "compact_mvcnet_v5_history": true,
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 2.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 222,
        "recorded_at": "2027-01-01T04:04:49.747156+00:00",
        "round_id": "mvcnet-md5-cueremix-v1",
        "run_prefix": "2027-01-01_mvcnet_cueremix_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2027-01-01T04:06:26.534484+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2027-01-01_mvcnet_cueremix_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2027-01-01T04:06:31.787489+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2027-01-01_mvcnet_cueremix_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2027-01-01T04:06:53.509487+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2027-01-01_mvcnet_cueremix_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "1535caf01663471cf8643c9858a65ee959026673b9e069d53e770323febdb8d8",
                "execution_seconds": 18.83345103263855,
                "queue_seconds": 0.9587182998657227,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2027-01-01_mvcnet_cueremix_lab10-full-w1",
                "transaction_id": "2027-01-01_mvcnet_cueremix_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 19.792169332504272
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2027-01-01T04:46:07.664849+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2027-01-01_mvcnet_cueremix_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "1535caf01663471cf8643c9858a65ee959026673b9e069d53e770323febdb8d8",
                "execution_seconds": 2300.991575717926,
                "queue_seconds": 3.1406121253967285,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2027-01-01_mvcnet_cueremix_lab10-full-w1",
                "transaction_id": "2027-01-01_mvcnet_cueremix_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2304.1321878433228
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2027-01-01T04:47:44.764227+00:00",
            "result": {
              "analysis_receipt_sha256": "d09458e2981f04f52bd417227dc483b8c00a3b21c8621828beb065739d8d71b2",
              "artifact_manifest_sha256": "bb4a772852736b97d88c219b93171f405cb009fc70990ed1917a6412d8723ddf",
              "contract_sha256": "1535caf01663471cf8643c9858a65ee959026673b9e069d53e770323febdb8d8",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2027-01-01_mvcnet_cueremix_lab10-full-w1",
              "transaction_id": "2027-01-01_mvcnet_cueremix_lab10-tx",
              "transfer_bytes": 162582368,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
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
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cueview-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-cueview-v1",
      "round_id": "mvcnet-md5-cueview-v1",
      "run": {
        "bundle_id": "2027-01-01_mvcnet_cueview_lab10-bundle",
        "compact_mvcnet_v5_history": true,
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 2.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 296,
        "recorded_at": "2027-01-01T05:19:07.575994+00:00",
        "round_id": "mvcnet-md5-cueview-v1",
        "run_prefix": "2027-01-01_mvcnet_cueview_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2027-01-01T05:20:29.252349+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2027-01-01_mvcnet_cueview_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2027-01-01T05:20:34.979532+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2027-01-01_mvcnet_cueview_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2027-01-01T05:20:51.039167+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "qualification",
              "run_id": "2027-01-01_mvcnet_cueview_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "40166863254c58844da3c0454626d8e8a9111dfb795a407dddbacd99ae3e33cf",
                "execution_seconds": 6.941483736038208,
                "queue_seconds": 6.549839973449707,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2027-01-01_mvcnet_cueview_lab10-full-w1",
                "transaction_id": "2027-01-01_mvcnet_cueview_lab10-tx",
                "waiting_for_resources": true,
                "wall_seconds": 13.491323709487915
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2027-01-01T06:15:35.054577+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2027-01-01_mvcnet_cueview_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "40166863254c58844da3c0454626d8e8a9111dfb795a407dddbacd99ae3e33cf",
                "execution_seconds": 3104.811628341675,
                "queue_seconds": 164.8561887741089,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2027-01-01_mvcnet_cueview_lab10-full-w1",
                "transaction_id": "2027-01-01_mvcnet_cueview_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3269.6678171157837
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2027-01-01T06:17:28.318666+00:00",
            "result": {
              "analysis_receipt_sha256": "f5e0f7d4bd42c1e0a7247937d26195e45186eb9fca757e957a02ab6c315fbe2d",
              "artifact_manifest_sha256": "0ea904baed59c1a2e5321693d12f08b35467d55738d9304ec3f98e08375e06eb",
              "contract_sha256": "40166863254c58844da3c0454626d8e8a9111dfb795a407dddbacd99ae3e33cf",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2027-01-01_mvcnet_cueview_lab10-full-w1",
              "transaction_id": "2027-01-01_mvcnet_cueview_lab10-tx",
              "transfer_bytes": 216658874,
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
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cuehead-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-cuehead-v1",
      "round_id": "mvcnet-md5-cuehead-v1",
      "run": {
        "bundle_id": "2027-01-01_mvcnet_cuehead_lab10-bundle",
        "compact_mvcnet_v5_history": true,
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 2.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 222,
        "recorded_at": "2027-01-01T06:41:10.176147+00:00",
        "round_id": "mvcnet-md5-cuehead-v1",
        "run_prefix": "2027-01-01_mvcnet_cuehead_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2027-01-01T06:42:20.500601+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2027-01-01_mvcnet_cuehead_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2027-01-01T06:42:25.802748+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2027-01-01_mvcnet_cuehead_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2027-01-01T06:42:39.534973+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "qualification",
              "run_id": "2027-01-01_mvcnet_cuehead_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "624d5552c1c19f9552345ae37ee0234d65b106b27222ec727b203451b0ef5727",
                "execution_seconds": 5.40941596031189,
                "queue_seconds": 5.528367042541504,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2027-01-01_mvcnet_cuehead_lab10-full-w1",
                "transaction_id": "2027-01-01_mvcnet_cuehead_lab10-tx",
                "waiting_for_resources": true,
                "wall_seconds": 10.937783002853394
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2027-01-01T07:18:29.939416+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2027-01-01_mvcnet_cuehead_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "624d5552c1c19f9552345ae37ee0234d65b106b27222ec727b203451b0ef5727",
                "execution_seconds": 2064.2352209091187,
                "queue_seconds": 66.46231198310852,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2027-01-01_mvcnet_cuehead_lab10-full-w1",
                "transaction_id": "2027-01-01_mvcnet_cuehead_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2130.697532892227
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2027-01-01T07:20:11.384314+00:00",
            "result": {
              "analysis_receipt_sha256": "2371938a8b6275d3c2e3da09f57d4b2fae0e1ffc2938d4f0ba8cd4c6c5dafd94",
              "artifact_manifest_sha256": "53c311a630bb099cfb2af7f34a2cf9f9fdb304e1ac89954dec49e620745b95f7",
              "contract_sha256": "624d5552c1c19f9552345ae37ee0234d65b106b27222ec727b203451b0ef5727",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2027-01-01_mvcnet_cuehead_lab10-full-w1",
              "transaction_id": "2027-01-01_mvcnet_cuehead_lab10-tx",
              "transfer_bytes": 130083186,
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
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cuemoment-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-cuemoment-v1",
      "round_id": "mvcnet-md5-cuemoment-v1",
      "run": {
        "bundle_id": "2027-01-01_mvcnet_cuemoment_lab10-bundle",
        "compact_mvcnet_v5_history": true,
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 2.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 222,
        "recorded_at": "2027-01-01T07:42:41.441746+00:00",
        "round_id": "mvcnet-md5-cuemoment-v1",
        "run_prefix": "2027-01-01_mvcnet_cuemoment_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2027-01-01T07:43:54.641051+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2027-01-01_mvcnet_cuemoment_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2027-01-01T07:44:00.267366+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2027-01-01_mvcnet_cuemoment_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2027-01-01T07:44:27.091617+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "qualification",
              "run_id": "2027-01-01_mvcnet_cuemoment_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "b8ef9e65753c59af5a064c97eeae0ba143db450f9627a32ca0d6e06c262d54ed",
                "execution_seconds": 5.6656718254089355,
                "queue_seconds": 18.332457542419434,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2027-01-01_mvcnet_cuemoment_lab10-full-w1",
                "transaction_id": "2027-01-01_mvcnet_cuemoment_lab10-tx",
                "waiting_for_resources": true,
                "wall_seconds": 23.99812936782837
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2027-01-01T08:26:33.206850+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2027-01-01_mvcnet_cuemoment_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "b8ef9e65753c59af5a064c97eeae0ba143db450f9627a32ca0d6e06c262d54ed",
                "execution_seconds": 2404.697617292404,
                "queue_seconds": 131.35079193115234,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2027-01-01_mvcnet_cuemoment_lab10-full-w1",
                "transaction_id": "2027-01-01_mvcnet_cuemoment_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2536.0484092235565
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2027-01-01T08:28:19.913593+00:00",
            "result": {
              "analysis_receipt_sha256": "068d8fcbeffd16999af5bf320a2ad1be575432259ba2ca0b4fb07ad2c1a5d85b",
              "artifact_manifest_sha256": "6d74c3a4a7dc0bfc4e5919c3c91d4316f789d200017e9d8582b68f2c125d57b1",
              "contract_sha256": "b8ef9e65753c59af5a064c97eeae0ba143db450f9627a32ca0d6e06c262d54ed",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2027-01-01_mvcnet_cuemoment_lab10-full-w1",
              "transaction_id": "2027-01-01_mvcnet_cuemoment_lab10-tx",
              "transfer_bytes": 162729748,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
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
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cuesingle-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-cuesingle-v1",
      "round_id": "mvcnet-md5-cuesingle-v1",
      "run": {
        "bundle_id": "2027-01-01_mvcnet_cuesingle_lab10-bundle",
        "compact_mvcnet_v5_history": true,
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 2.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 222,
        "recorded_at": "2027-01-01T08:50:13.593557+00:00",
        "round_id": "mvcnet-md5-cuesingle-v1",
        "run_prefix": "2027-01-01_mvcnet_cuesingle_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2027-01-01T08:51:30.492229+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2027-01-01_mvcnet_cuesingle_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2027-01-01T08:51:36.568168+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2027-01-01_mvcnet_cuesingle_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2027-01-01T08:51:55.850703+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2027-01-01_mvcnet_cuesingle_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "8cddf6b510fc75c652f70a25db0b1d4e974a184b21f7a852e23689a28a456888",
                "execution_seconds": 16.209142684936523,
                "queue_seconds": 0.8188388347625732,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2027-01-01_mvcnet_cuesingle_lab10-full-w1",
                "transaction_id": "2027-01-01_mvcnet_cuesingle_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 17.027981519699097
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2027-01-01T09:51:07.503258+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2027-01-01_mvcnet_cuesingle_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "8cddf6b510fc75c652f70a25db0b1d4e974a184b21f7a852e23689a28a456888",
                "execution_seconds": 3094.5759530067444,
                "queue_seconds": 333.5925567150116,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2027-01-01_mvcnet_cuesingle_lab10-full-w1",
                "transaction_id": "2027-01-01_mvcnet_cuesingle_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3428.168509721756
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2027-01-01T09:53:03.787437+00:00",
            "result": {
              "analysis_receipt_sha256": "b452dfb2a6050ab499b4ff82afb23def9a7a4e34d8e5013a30bf5ae10154b7c1",
              "artifact_manifest_sha256": "1d76aa5384759b45c19709bc26f00301623c42fd11c9f50e1e10c61c2b89a369",
              "contract_sha256": "8cddf6b510fc75c652f70a25db0b1d4e974a184b21f7a852e23689a28a456888",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2027-01-01_mvcnet_cuesingle_lab10-full-w1",
              "transaction_id": "2027-01-01_mvcnet_cuesingle_lab10-tx",
              "transfer_bytes": 162800253,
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
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cueshort-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-cueshort-v1",
      "round_id": "mvcnet-md5-cueshort-v1",
      "run": {
        "bundle_id": "2027-01-01_mvcnet_cueshort_lab10-bundle",
        "compact_mvcnet_v5_history": true,
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 2.5,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 222,
        "recorded_at": "2027-01-01T10:10:58.466736+00:00",
        "round_id": "mvcnet-md5-cueshort-v1",
        "run_prefix": "2027-01-01_mvcnet_cueshort_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2027-01-01T10:12:20.505656+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2027-01-01_mvcnet_cueshort_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2027-01-01T10:12:26.144853+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2027-01-01_mvcnet_cueshort_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2027-01-01T10:12:45.179382+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "qualification",
              "run_id": "2027-01-01_mvcnet_cueshort_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "36c66fcfb273263a15e5063dc0ebafa104996f151607d29b4ec15e4fe5f0289a",
                "execution_seconds": 9.637253999710083,
                "queue_seconds": 5.554662227630615,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2027-01-01_mvcnet_cueshort_lab10-full-w1",
                "transaction_id": "2027-01-01_mvcnet_cueshort_lab10-tx",
                "waiting_for_resources": true,
                "wall_seconds": 15.191916227340698
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2027-01-01T11:35:59.505461+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2027-01-01_mvcnet_cueshort_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "36c66fcfb273263a15e5063dc0ebafa104996f151607d29b4ec15e4fe5f0289a",
                "execution_seconds": 4819.9309821128845,
                "queue_seconds": 168.64788484573364,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2027-01-01_mvcnet_cueshort_lab10-full-w1",
                "transaction_id": "2027-01-01_mvcnet_cueshort_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4988.578866958618
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2027-01-01T11:37:45.762979+00:00",
            "result": {
              "analysis_receipt_sha256": "6283e8989812dbd20ebe7eb444b71a284b4b42ca57055fcbaf58be6e3cd11548",
              "artifact_manifest_sha256": "af473a99541b8e7c2975c3361cffa42c3d648caafe830689c77a2196d7744a20",
              "contract_sha256": "36c66fcfb273263a15e5063dc0ebafa104996f151607d29b4ec15e4fe5f0289a",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2027-01-01_mvcnet_cueshort_lab10-full-w1",
              "transaction_id": "2027-01-01_mvcnet_cueshort_lab10-tx",
              "transfer_bytes": 162471903,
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
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cueparts-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-cueparts-v1",
      "round_id": "mvcnet-md5-cueparts-v1",
      "run": {
        "bundle_id": "2027-01-01_mvcnet_cueparts_lab10-bundle",
        "compact_mvcnet_v5_history": true,
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 1.958,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 222,
        "recorded_at": "2027-01-01T12:04:14.803361+00:00",
        "round_id": "mvcnet-md5-cueparts-v1",
        "run_prefix": "2027-01-01_mvcnet_cueparts_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2027-01-01T12:06:04.424234+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2027-01-01_mvcnet_cueparts_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2027-01-01T12:06:12.867711+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2027-01-01_mvcnet_cueparts_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2027-01-01T12:06:38.545645+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "qualification",
              "run_id": "2027-01-01_mvcnet_cueparts_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "f545968c45704e442ce2d5f1b3aa7d73b9201422f045af76f5efdf631d64df7d",
                "execution_seconds": 9.370792865753174,
                "queue_seconds": 12.580658435821533,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2027-01-01_mvcnet_cueparts_lab10-full-w1",
                "transaction_id": "2027-01-01_mvcnet_cueparts_lab10-tx",
                "waiting_for_resources": true,
                "wall_seconds": 21.951451301574707
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2027-01-01T14:04:17.360695+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2027-01-01_mvcnet_cueparts_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "f545968c45704e442ce2d5f1b3aa7d73b9201422f045af76f5efdf631d64df7d",
                "execution_seconds": 4194.004238843918,
                "queue_seconds": 177.15011739730835,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2027-01-01_mvcnet_cueparts_lab10-full-w1",
                "transaction_id": "2027-01-01_mvcnet_cueparts_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4371.154356241226
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2027-01-01T14:10:17.727600+00:00",
            "result": {
              "analysis_receipt_sha256": "2dc6477c4f05981e3ae989dbd402d3c551174baef009a1a5cb003f85fb96a1c2",
              "artifact_manifest_sha256": "9b9a333ffecf863df713ad591efef8b3add993e3a2ef4a8138e26fa8cf4cb539",
              "contract_sha256": "f545968c45704e442ce2d5f1b3aa7d73b9201422f045af76f5efdf631d64df7d",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2027-01-01_mvcnet_cueparts_lab10-full-w1",
              "transaction_id": "2027-01-01_mvcnet_cueparts_lab10-tx",
              "transfer_bytes": 162664396,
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
    "failed_run_id": "2026-12-31_mvcnet_cuegrid_lab10-full-w1",
    "reason_class": "USER_AUTHORIZED_REDEPLOYMENT",
    "recorded_at": "2027-01-01T03:07:36.244211+00:00",
    "replacement_round_id": "mvcnet-md5-cuegrid-v1",
    "report": "ai4s/programs/mvcnet/research/lean_factor_20261231/recovery/STOP_ebca11794dc56c9ebad939c87fc4fb33.json",
    "research_gate": {
      "hypothesis_id": "mvcnet-cue4-co-grid-v1",
      "module_id": "mvcnet.v51.cue4.grid",
      "paired_seed_cap": 5,
      "paired_seeds_after_freeze": [
        0,
        1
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
    },
    {
      "attempt_class": "mvcnet_r166_expired_registration_before_upload",
      "engineering_reason": "Original R166 registration expired before upload. Dual identity checks verified no remote activity and zero attempts. Same scientific design and limits, renewed clock under explicit user authorization. Retain all prior costs.",
      "failed_run": {
        "bundle_id": "2026-12-31_mvcnet_cuegrid_lab10-bundle",
        "compact_mvcnet_v5_history": true,
        "dispatch_status": "PENDING_UPLOAD",
        "estimated_training_hours": 0.95,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 148,
        "recorded_at": "2026-12-31T10:56:38.050590+00:00",
        "round_id": "mvcnet-md5-cuegrid-v1",
        "run_prefix": "2026-12-31_mvcnet_cuegrid_lab10"
      },
      "failed_run_id": "2026-12-31_mvcnet_cuegrid_lab10-full-w1",
      "live_recheck": {
        "challenge": "bda7f5633cfcc23de1482c173c6ec35a",
        "checked": null,
        "identity": {
          "host": "[REDACTED_MACHINE]",
          "uid": 1001,
          "volume": [
            [
              "[REDACTED_MACHINE]",
              1001,
              448,
              2081,
              33030145
            ],
            [
              "[REDACTED_MACHINE]",
              1001,
              448,
              2081,
              33030146
            ],
            [
              "[REDACTED_MACHINE]",
              1001,
              448,
              2081,
              33030147
            ]
          ]
        },
        "mode": "vacant",
        "replacement": "2026-12-31_mvcnet_gridclock_lab10-full-w1",
        "samples": [
          {
            "coverage": {
              "commands": 385,
              "cwd_denied": 17,
              "verified_services": [
                [
                  "agent",
                  439475,
                  1779273923,
                  null
                ],
                [
                  "agent",
                  443592,
                  1779274082,
                  null
                ],
                [
                  "agent",
                  1234252,
                  1768908144,
                  null
                ],
                [
                  "agent",
                  3016391,
                  1778745469,
                  null
                ],
                [
                  "agent",
                  3071496,
                  1778758250,
                  null
                ],
                [
                  "agent",
                  3123646,
                  1778761580,
                  null
                ],
                [
                  "desktop_service",
                  439615,
                  1779273923,
                  null
                ],
                [
                  "desktop_service",
                  443723,
                  1779274082,
                  null
                ],
                [
                  "desktop_service",
                  695484,
                  1779290598,
                  null
                ],
                [
                  "desktop_service",
                  1234369,
                  1768908145,
                  null
                ],
                [
                  "desktop_service",
                  3016508,
                  1778745470,
                  null
                ],
                [
                  "desktop_service",
                  3071613,
                  1778758250,
                  null
                ],
                [
                  "desktop_service",
                  3123763,
                  1778761581,
                  null
                ],
                [
                  "idle_sftp",
                  2607868,
                  1798645273,
                  0
                ],
                [
                  "session",
                  4788,
                  1765613077,
                  null
                ],
                [
                  "ssh_login",
                  543597,
                  1798772861,
                  null
                ],
                [
                  "ssh_login",
                  2607867,
                  1798645273,
                  null
                ]
              ]
            },
            "paths": {
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-results/2026-12-31_mvcnet_cuegrid_lab10-full-w1": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-results/2026-12-31_mvcnet_cuegrid_lab10-full-w1.analysis-v1": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-results/2026-12-31_mvcnet_gridclock_lab10-full-w1": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-results/2026-12-31_mvcnet_gridclock_lab10-full-w1.analysis-v1": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-runs/2026-12-31_mvcnet_cuegrid_lab10-bundle": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-runs/2026-12-31_mvcnet_cuegrid_lab10-bundle/.launch-2026-12-31_mvcnet_cuegrid_lab10-full-w1": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-runs/2026-12-31_mvcnet_cuegrid_lab10-bundle/results": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-runs/2026-12-31_mvcnet_cuegrid_lab10-bundle/results/2026-12-31_mvcnet_cuegrid_lab10-full-w1": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-runs/2026-12-31_mvcnet_cuegrid_lab10-bundle/results/2026-12-31_mvcnet_cuegrid_lab10-full-w1.analysis-v1": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-runs/2026-12-31_mvcnet_cuegrid_lab10-bundle/source_manifest.json": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-runs/2026-12-31_mvcnet_cuegrid_lab10-bundle/transaction_contract.yaml": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-runs/2026-12-31_mvcnet_gridclock_lab10-bundle": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-runs/2026-12-31_mvcnet_gridclock_lab10-bundle/.launch-2026-12-31_mvcnet_gridclock_lab10-full-w1": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-runs/2026-12-31_mvcnet_gridclock_lab10-bundle/results": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-runs/2026-12-31_mvcnet_gridclock_lab10-bundle/results/2026-12-31_mvcnet_gridclock_lab10-full-w1": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-runs/2026-12-31_mvcnet_gridclock_lab10-bundle/results/2026-12-31_mvcnet_gridclock_lab10-full-w1.analysis-v1": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-runs/2026-12-31_mvcnet_gridclock_lab10-bundle/source_manifest.json": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-runs/2026-12-31_mvcnet_gridclock_lab10-bundle/transaction_contract.yaml": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-results/2026-12-31_mvcnet_cuegrid_lab10-full-w1": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-results/2026-12-31_mvcnet_cuegrid_lab10-full-w1.analysis-v1": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-results/2026-12-31_mvcnet_gridclock_lab10-full-w1": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-results/2026-12-31_mvcnet_gridclock_lab10-full-w1.analysis-v1": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-runs/2026-12-31_mvcnet_cuegrid_lab10-bundle": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-runs/2026-12-31_mvcnet_cuegrid_lab10-bundle/.launch-2026-12-31_mvcnet_cuegrid_lab10-full-w1": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-runs/2026-12-31_mvcnet_cuegrid_lab10-bundle/results": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-runs/2026-12-31_mvcnet_cuegrid_lab10-bundle/results/2026-12-31_mvcnet_cuegrid_lab10-full-w1": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-runs/2026-12-31_mvcnet_cuegrid_lab10-bundle/results/2026-12-31_mvcnet_cuegrid_lab10-full-w1.analysis-v1": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-runs/2026-12-31_mvcnet_cuegrid_lab10-bundle/source_manifest.json": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-runs/2026-12-31_mvcnet_cuegrid_lab10-bundle/transaction_contract.yaml": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-runs/2026-12-31_mvcnet_gridclock_lab10-bundle": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-runs/2026-12-31_mvcnet_gridclock_lab10-bundle/.launch-2026-12-31_mvcnet_gridclock_lab10-full-w1": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-runs/2026-12-31_mvcnet_gridclock_lab10-bundle/results": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-runs/2026-12-31_mvcnet_gridclock_lab10-bundle/results/2026-12-31_mvcnet_gridclock_lab10-full-w1": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-runs/2026-12-31_mvcnet_gridclock_lab10-bundle/results/2026-12-31_mvcnet_gridclock_lab10-full-w1.analysis-v1": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-runs/2026-12-31_mvcnet_gridclock_lab10-bundle/source_manifest.json": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-runs/2026-12-31_mvcnet_gridclock_lab10-bundle/transaction_contract.yaml": false
            },
            "processes": [],
            "roots": {
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226": [],
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-results": null,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-runs": [],
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg": [],
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-results": [],
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-runs": []
            },
            "unreadable": 0,
            "utc": "2027-01-01T03:07:43.226768+00:00"
          },
          {
            "coverage": {
              "commands": 385,
              "cwd_denied": 17,
              "verified_services": [
                [
                  "agent",
                  439475,
                  1779273923,
                  null
                ],
                [
                  "agent",
                  443592,
                  1779274082,
                  null
                ],
                [
                  "agent",
                  1234252,
                  1768908144,
                  null
                ],
                [
                  "agent",
                  3016391,
                  1778745469,
                  null
                ],
                [
                  "agent",
                  3071496,
                  1778758250,
                  null
                ],
                [
                  "agent",
                  3123646,
                  1778761580,
                  null
                ],
                [
                  "desktop_service",
                  439615,
                  1779273923,
                  null
                ],
                [
                  "desktop_service",
                  443723,
                  1779274082,
                  null
                ],
                [
                  "desktop_service",
                  695484,
                  1779290598,
                  null
                ],
                [
                  "desktop_service",
                  1234369,
                  1768908145,
                  null
                ],
                [
                  "desktop_service",
                  3016508,
                  1778745470,
                  null
                ],
                [
                  "desktop_service",
                  3071613,
                  1778758250,
                  null
                ],
                [
                  "desktop_service",
                  3123763,
                  1778761581,
                  null
                ],
                [
                  "idle_sftp",
                  2607868,
                  1798645273,
                  0
                ],
                [
                  "session",
                  4788,
                  1765613077,
                  null
                ],
                [
                  "ssh_login",
                  543597,
                  1798772861,
                  null
                ],
                [
                  "ssh_login",
                  2607867,
                  1798645273,
                  null
                ]
              ]
            },
            "paths": {
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-results/2026-12-31_mvcnet_cuegrid_lab10-full-w1": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-results/2026-12-31_mvcnet_cuegrid_lab10-full-w1.analysis-v1": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-results/2026-12-31_mvcnet_gridclock_lab10-full-w1": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-results/2026-12-31_mvcnet_gridclock_lab10-full-w1.analysis-v1": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-runs/2026-12-31_mvcnet_cuegrid_lab10-bundle": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-runs/2026-12-31_mvcnet_cuegrid_lab10-bundle/.launch-2026-12-31_mvcnet_cuegrid_lab10-full-w1": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-runs/2026-12-31_mvcnet_cuegrid_lab10-bundle/results": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-runs/2026-12-31_mvcnet_cuegrid_lab10-bundle/results/2026-12-31_mvcnet_cuegrid_lab10-full-w1": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-runs/2026-12-31_mvcnet_cuegrid_lab10-bundle/results/2026-12-31_mvcnet_cuegrid_lab10-full-w1.analysis-v1": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-runs/2026-12-31_mvcnet_cuegrid_lab10-bundle/source_manifest.json": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-runs/2026-12-31_mvcnet_cuegrid_lab10-bundle/transaction_contract.yaml": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-runs/2026-12-31_mvcnet_gridclock_lab10-bundle": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-runs/2026-12-31_mvcnet_gridclock_lab10-bundle/.launch-2026-12-31_mvcnet_gridclock_lab10-full-w1": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-runs/2026-12-31_mvcnet_gridclock_lab10-bundle/results": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-runs/2026-12-31_mvcnet_gridclock_lab10-bundle/results/2026-12-31_mvcnet_gridclock_lab10-full-w1": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-runs/2026-12-31_mvcnet_gridclock_lab10-bundle/results/2026-12-31_mvcnet_gridclock_lab10-full-w1.analysis-v1": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-runs/2026-12-31_mvcnet_gridclock_lab10-bundle/source_manifest.json": false,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-runs/2026-12-31_mvcnet_gridclock_lab10-bundle/transaction_contract.yaml": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-results/2026-12-31_mvcnet_cuegrid_lab10-full-w1": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-results/2026-12-31_mvcnet_cuegrid_lab10-full-w1.analysis-v1": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-results/2026-12-31_mvcnet_gridclock_lab10-full-w1": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-results/2026-12-31_mvcnet_gridclock_lab10-full-w1.analysis-v1": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-runs/2026-12-31_mvcnet_cuegrid_lab10-bundle": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-runs/2026-12-31_mvcnet_cuegrid_lab10-bundle/.launch-2026-12-31_mvcnet_cuegrid_lab10-full-w1": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-runs/2026-12-31_mvcnet_cuegrid_lab10-bundle/results": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-runs/2026-12-31_mvcnet_cuegrid_lab10-bundle/results/2026-12-31_mvcnet_cuegrid_lab10-full-w1": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-runs/2026-12-31_mvcnet_cuegrid_lab10-bundle/results/2026-12-31_mvcnet_cuegrid_lab10-full-w1.analysis-v1": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-runs/2026-12-31_mvcnet_cuegrid_lab10-bundle/source_manifest.json": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-runs/2026-12-31_mvcnet_cuegrid_lab10-bundle/transaction_contract.yaml": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-runs/2026-12-31_mvcnet_gridclock_lab10-bundle": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-runs/2026-12-31_mvcnet_gridclock_lab10-bundle/.launch-2026-12-31_mvcnet_gridclock_lab10-full-w1": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-runs/2026-12-31_mvcnet_gridclock_lab10-bundle/results": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-runs/2026-12-31_mvcnet_gridclock_lab10-bundle/results/2026-12-31_mvcnet_gridclock_lab10-full-w1": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-runs/2026-12-31_mvcnet_gridclock_lab10-bundle/results/2026-12-31_mvcnet_gridclock_lab10-full-w1.analysis-v1": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-runs/2026-12-31_mvcnet_gridclock_lab10-bundle/source_manifest.json": false,
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-runs/2026-12-31_mvcnet_gridclock_lab10-bundle/transaction_contract.yaml": false
            },
            "processes": [],
            "roots": {
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226": [],
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-results": null,
              "/home/bdi2l_ski/mydisk/DataSpace/lzx/mieeg_v5_20261226/ai4s-runs": [],
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg": [],
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-results": [],
              "/home/bdi2l_ski/mydisk/lzx/project/mieeg/ai4s-runs": []
            },
            "unreadable": 0,
            "utc": "2027-01-01T03:07:45.785944+00:00"
          }
        ],
        "source": "2026-12-31_mvcnet_cuegrid_lab10-full-w1"
      },
      "new_authorization_ends": 1798814758,
      "new_authorization_from": 1798728358,
      "old_precontroller_preparation_s": 1187.62623,
      "original_execution_authorization": {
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
        "authorization_ref": "ai4s/programs/mvcnet/research/integration_20261230/AUTHORIZATION.md",
        "campaign_id": "mvcnet-cuegrid-v51-20261231",
        "executor_id": "lab10",
        "recorded_at": "2026-12-31T10:52:16.782654+00:00",
        "research_scope": {
          "allow_new_module": false,
          "allowed_module_ids": [
            "mvcnet.v51.cue4.grid"
          ],
          "allowed_stages": [
            "full"
          ],
          "data_scope_id": "mvcnet-cue4-co-exposed-001-004-v5",
          "question_id": "mvcnet-cue4-co-grid"
        },
        "source_sha256": "df3224a5251de8d3812eaa34c51b349d4647e61cdbf5a0c5f328fadf79fab76a"
      },
      "original_package_guard": 1798720521,
      "original_pause": true,
      "original_preparation_at": "2026-12-31T18:32:21+08:00",
      "original_registration": {
        "bundle_id": "2026-12-31_mvcnet_cuegrid_lab10-bundle",
        "compact_mvcnet_v5_history": true,
        "dispatch_status": "PENDING_UPLOAD",
        "estimated_training_hours": 0.95,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 148,
        "recorded_at": "2026-12-31T10:56:38.050590+00:00",
        "round_id": "mvcnet-md5-cuegrid-v1",
        "run_prefix": "2026-12-31_mvcnet_cuegrid_lab10"
      },
      "original_run_control": {
        "continuation_policy_version": "evidence_to_design_v1",
        "continue_after_positive": false,
        "max_rounds": 1,
        "monitor": "blocking",
        "night_budget_hours": 2.05,
        "queue_time_policy": "exclude_resource_wait",
        "round_index": 0,
        "started_at": "2026-12-31T10:52:08.626230+00:00"
      },
      "original_status": "DISPATCH_PENDING",
      "partial_artifacts_eligible": false,
      "prior_budget": {
        "authority_sha256": "df3224a5251de8d3812eaa34c51b349d4647e61cdbf5a0c5f328fadf79fab76a",
        "delegation_seconds": 86400,
        "estimated_at": "2026-12-31T18:42:03.185626+08:00",
        "expires_at": "2026-12-31T20:38:00+08:00",
        "hard_deadline_includes_all_waits": true,
        "max_budget_hours": 2.05,
        "previous_campaign_id": "mvcnet-cuevote-v51-20261231",
        "prior_wall_clock": "f66e2f4dfc575ad271163826d19fbb1ae5f4b7f0e76f57299e8aa433d6c44154",
        "question_guard_by": "2026-12-31T12:35:21+00:00",
        "question_preparation_at": "2026-12-31T18:32:21+08:00",
        "reason": "R165 closed at 18:32:20.220997 +08. Same 24 h delegation, no reset for any clock gap or wait. Include prior closeout overlap from 18:32:21 to 20:35:21 Beijing. Final admission before 20:00:21. Global hard end Dec 31 20:38.",
        "remainder_seconds": 6956.814373970032,
        "started_at": "2026-12-30T20:38:00+08:00",
        "startup_sha256": "4cfbe0e54c697dfcb3da37cbcffcb4acdbeb7ce6342ef4826fcf7150ba504bb6"
      },
      "recorded_at": "2027-01-01T03:07:36.242205+00:00",
      "redeployment_report": "ai4s/programs/mvcnet/research/lean_factor_20261231/recovery/STOP_ebca11794dc56c9ebad939c87fc4fb33.json",
      "renewed_wall_seconds": 86400,
      "replacement_contract_sha256": "45cea1b2cabc7d20b6323a088f34f2a84c1c02cc137bf2385594d45cb5ed0b06",
      "replacement_manifest_sha256": "20eb5f1f8923476c04edf97cc34ec19821ddbe548166af8b0021228e98ca62da",
      "report_sha256": "88a78e29d13810bf89a4752d8f541a17cfca2b2204b9bafde390c484ca142b7c",
      "round_id": "mvcnet-md5-cuegrid-v1",
      "scientific_fits": 0,
      "scientific_intake": false,
      "source_authorization_ends": 1798720680,
      "source_contract_sha256": "e75902ae305fae5b9724f0627811b96cfbf014c5637320ae0cbf67a272d2dd47",
      "source_manifest_sha256": "37bbb5d7a64af8e490ddd8d6c575b4fa83d4094ec005bdfdd5426521101581f2",
      "source_state_sha256": "66a48f0a0626c0107c4cec082ff3f23b0e558e35ec95ac7c52a4b975298dd3ef",
      "source_stop_kind": "registered_local_not_uploaded_dispatch_window_expired",
      "supplemental_authorization": "ai4s/programs/mvcnet/research/lean_factor_20261231/AUTHORIZATION.md",
      "supplemental_authorization_sha256": "2376e7186ffe75c692707583eee7af941d8d080e95ed5279d9cc4957be48473c",
      "task_attempts": 0,
      "technical_guard": 1798814458,
      "transaction_initialized": false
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
    },
    {
      "authorized_at": "2026-12-26T16:52:39.364633+00:00",
      "reason": "Replace per-process fan-out with a shared driver query, record phase failures and keep positive-peak gate. All source qualifications fresh, zero prior science.",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-md5-axisgain-v1-repair1.yaml",
      "repair_round_id": "mvcnet-md5-axisgain-v1-repair1",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-axisgain-v1_decision.yaml",
      "source_round_id": "mvcnet-md5-axisgain-v1",
      "source_run_id": "2026-12-26_mvcnet_axisgain_lab10-full-w1"
    },
    {
      "authorized_at": "2026-12-30T23:31:57.932046+00:00",
      "reason": "Closed GPU workers measured. Recheck verified source profiles and cost on CPU only within the same 13h accounting window. No repetition, no scientific carry-in.",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-md5-cuerival-v1-cost1.yaml",
      "repair_round_id": "mvcnet-md5-cuerival-v1-cost1",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cuerival-v1_decision.yaml",
      "source_round_id": "mvcnet-md5-cuerival-v1",
      "source_run_id": "2026-12-31_mvcnet_cuerival_lab10-full-w1"
    },
    {
      "authorized_at": "2027-01-01T16:14:14.890594+00:00",
      "reason": "Recheck closed source-only driver and timing profiles on CPU. No new GPU qualification, repetition, scientific task or weight carry-in. An independently sufficient cumulative budget is required before dispatch.",
      "repair_contract": "ai4s/programs/mvcnet/research/mvcnet-md5-cuescale-v1-cost1.yaml",
      "repair_round_id": "mvcnet-md5-cuescale-v1-cost1",
      "source_decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cuescale-v1_decision.yaml",
      "source_round_id": "mvcnet-md5-cuescale-v1",
      "source_run_id": "2027-01-01_mvcnet_cuescale_lab10-full-w1"
    }
  ],
  "last_decision": {
    "decision": "INVALID",
    "reason": "engineering transaction failure recorded from metadata-only forensic intake",
    "role": "invalid_non_scientific_record",
    "round_id": "mvcnet-md5-cuescale-v1"
  },
  "last_remote_verified_analysis": {
    "analysis_report": "ai4s/programs/mvcnet/research/augmentation_readout/repair_resume69_oom_20261018/analysis_20261024/REPORT.md",
    "claim_release": "none",
    "decision": "NO_SIGNAL",
    "decision_record": "ai4s/programs/mvcnet/research/augmentation_readout/repair_resume69_oom_20261018/analysis_20261024/DECISION.json",
    "evidence_id": "AI4S-MVCNET-mvcnet-augmentation-readout-screen-lab10-r1-resume69-repair2",
    "registered_at": "2026-10-23T18:51:33.808954+00:00",
    "replayed_checks": 72
  },
  "last_remote_verified_intake": {
    "artifact_manifest_sha256": "22ed7b9b61f5514c2178e88cef65b6d137f4604ad4de62c34ab829294fb7e9f3",
    "local_full_intake": false,
    "received_results": "ai4s/programs/mvcnet/research/augmentation_readout/repair_resume69_oom_20261018/analysis_20261024/downloaded_results",
    "remote_run_root": "[REDACTED_MACHINE]",
    "run_id": "2026-10-18_mvcnet_augmentation_readout_lab10_r1_resume69_repair2-full-w1",
    "verification_record": "ai4s/programs/mvcnet/research/augmentation_readout/repair_resume69_oom_20261018/analysis_20261024/REMOTE_FULL_VERIFICATION.json",
    "verified": true,
    "verified_at": "2026-10-23T18:51:33.808954+00:00"
  },
  "last_round_evidence": {
    "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cuescale-v1_decision.yaml",
    "evidence_id": "AI4S-MVCNET-mvcnet-md5-cuescale-v1",
    "role": "invalid_non_scientific_record"
  },
  "last_run_reconciliation": "ai4s/programs/mvcnet/research/acm-r1/factorial/CONTROLLER_RECONCILIATION_20261116.json",
  "last_verified_intake": {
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
  "last_verified_preflight": {
    "bundle_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2_diag_gpu2-bundle",
    "contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime29_repair2/DIAGNOSTIC_GPU2_CONTRACT.json",
    "evidence_role": "engineering_preflight_only_no_performance_claim",
    "executor_id": "lab10",
    "intake": {
      "analysis_receipt_sha256": "f7f16867cac0ab5c09cc11b5018ca9eec96fb8503cb88eafee0556eeda2fdb81",
      "artifact_manifest_sha256": "78e10cd6133f41e3bab8b477844cfc260de9d5758a541ba1f9e656b8e2b4921a",
      "contract_sha256": "50604a5f59b2de0d96fc5e05e479d80f4c387139e5e278034e655a7fa89a5d65",
      "full_payload_local": false,
      "intake_path": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime29_repair2/diagnostic_gpu2_intake",
      "intake_scope": "analysis_v1",
      "run_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2_diag_gpu2-full-w1",
      "run_status": "complete",
      "transaction_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2_diag_gpu2-tx",
      "transfer_bytes": 67708,
      "verified": true
    },
    "interpretation_boundary": "Runtime-capacity evidence only; it is not a B0 comparison, candidate result, or paper claim.",
    "operation_id": "mvcnet:engineering_preflight:2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2_diag_gpu2-full-w1",
    "preflight": {
      "artifact": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime29_repair2/diagnostic_gpu2_intake/diagnostic_result.json",
      "artifact_sha256": "a5e02652b85702fc786a2a12979b62fb2828b01f51d4c441b9002367591d8a88",
      "first_nonfinite": null,
      "peak_memory_observed_mib": 7107,
      "peak_memory_status": "source_only_diagnostic_observed",
      "profile_kind": "one_coordinate_first_epoch_nonfinite_diagnostic",
      "target_samples_scored": 0,
      "task_evidence_sha256": "86e26dfb0d722ffac6468630a2ae9970637c781e5a22ac2f1ed90632027ccef4",
      "updates": 58,
      "validation_samples_scored": 0
    },
    "run_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2_diag_gpu2-full-w1"
  },
  "operation_history": [
    {
      "bundle_id": "2026-08-31_ai4s_mvcnet_r03_lab10_b0_preflight_bundle_r14_basedir_retry",
      "contract": "ai4s/archive/programs/mvcnet/research/mvcnet-r03-vcn-p1-lab10-seed78-independent-confirmation-v1.1.yaml",
      "executor_id": "lab10",
      "expected_artifact": "b0_preflight.json",
      "intake": {
        "intake_path": "results/logs/remote/2026-08-31_ai4s_mvcnet_r03_lab10_b0_preflight-r14-basedir-retry",
        "run_id": "2026-08-31_ai4s_mvcnet_r03_lab10_b0_preflight-r14-basedir-retry",
        "run_status": "complete",
        "verified": true,
        "verified_at": "2026-08-31T14:47:26.736270+00:00"
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-08-31_ai4s_mvcnet_r03_lab10_b0_preflight-r14-basedir-retry",
      "preflight": {
        "artifact": "results/logs/remote/2026-08-31_ai4s_mvcnet_r03_lab10_b0_preflight-r14-basedir-retry/b0_preflight.json",
        "environment_fingerprint": "617ff7880890f57f005ed5dbf1cbc67350538a5fe87e87baabcb37abef04d830",
        "peak_memory_observed_mib": 7727,
        "peak_memory_status": "pid_delta_observed_during_full_100_epoch_B0"
      },
      "registered_at": "2026-08-31T14:49:30.572733+00:00",
      "remote_completion": "adopted_after_controller_gap_no_intake_asserted",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": true,
      "resume_status": "READY_NEXT_ROUND",
      "run_id": "2026-08-31_ai4s_mvcnet_r03_lab10_b0_preflight-r14-basedir-retry",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-08-31T14:49:42.964638+00:00"
    },
    {
      "bundle_id": "2026-08-31_ai4s_mvcnet_r03_lab10_p1_preflight_bundle_r1_fixed1024",
      "contract": "ai4s/archive/programs/mvcnet/research/mvcnet-r03-vcn-p1-lab10-p1-preflight-v1.2.yaml",
      "executor_id": "lab10",
      "expected_artifact": "p1_preflight.json",
      "intake": {
        "intake_path": "results/logs/remote/2026-08-31_ai4s_mvcnet_r03_lab10_p1_preflight-r1-fixed1024",
        "run_id": "2026-08-31_ai4s_mvcnet_r03_lab10_p1_preflight-r1-fixed1024",
        "run_status": "complete",
        "verified": true,
        "verified_at": "2026-08-31T16:03:48.663779+00:00"
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-08-31_ai4s_mvcnet_r03_lab10_p1_preflight-r1-fixed1024",
      "preflight": {
        "arm": "P1",
        "artifact": "results/logs/remote/2026-08-31_ai4s_mvcnet_r03_lab10_p1_preflight-r1-fixed1024/p1_preflight.json",
        "environment_fingerprint": "617ff7880890f57f005ed5dbf1cbc67350538a5fe87e87baabcb37abef04d830",
        "peak_memory_observed_mib": 7723,
        "peak_memory_status": "pid_delta_observed_during_full_100_epoch_P1"
      },
      "registered_at": "2026-08-31T15:27:29.783436+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": true,
      "resume_status": "READY_NEXT_ROUND",
      "run_id": "2026-08-31_ai4s_mvcnet_r03_lab10_p1_preflight-r1-fixed1024",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-08-31T16:04:03.567877+00:00"
    },
    {
      "bundle_id": "2026-09-03_ai4s_mvcnet_scva_p0_preflight_bundle_lab10_r1",
      "contract": "ai4s/archive/programs/mvcnet/research/mvcnet-scva-cvc-p0-preflight-lab10-v0.1.yaml",
      "executor_id": "lab10",
      "expected_artifact": "p0_preflight.json",
      "intake": {
        "intake_path": "results/logs/remote/2026-09-03_ai4s_mvcnet_scva_p0_preflight_lab10_r1",
        "run_id": "2026-09-03_ai4s_mvcnet_scva_p0_preflight_lab10_r1",
        "run_status": "complete",
        "verified": true,
        "verified_at": "2026-09-02T19:58:57.056274+00:00"
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-09-03_ai4s_mvcnet_scva_p0_preflight_lab10_r1",
      "preflight": {
        "arm": "P0",
        "artifact": "results/logs/remote/2026-09-03_ai4s_mvcnet_scva_p0_preflight_lab10_r1/p0_preflight.json",
        "environment_fingerprint": "617ff7880890f57f005ed5dbf1cbc67350538a5fe87e87baabcb37abef04d830",
        "peak_memory_observed_mib": 7723,
        "peak_memory_status": "pid_delta_observed_during_full_100_epoch_P0"
      },
      "registered_at": "2026-09-02T18:51:23.815425+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-09-03_ai4s_mvcnet_scva_p0_preflight_lab10_r1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-09-02T19:59:01.683294+00:00"
    },
    {
      "bundle_id": "2026-09-03_ai4s_mvcnet_vogd_v0_1_preflight_bundle_lab10_r1",
      "closed_at": "2026-09-05T10:41:17.496197+00:00",
      "closure_reason": "user authorized closing old VOGD active_operation for Transaction v2 admission",
      "contract": "ai4s/archive/programs/mvcnet/research/mvcnet-vogd-v0.1-lab10-preflight.yaml",
      "executor_id": "lab10",
      "expected_artifact": "vogd_preflight.json",
      "intake_verified": false,
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-09-03_ai4s_mvcnet_vogd_v0_1_preflight_lab10_r1-pilot-w1",
      "registered_at": "2026-09-03T14:33:48.373561+00:00",
      "remote_process_status": "NOT_OBSERVED_BY_THIS_CLOSURE",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY_NEXT_ROUND",
      "run_id": "2026-09-03_ai4s_mvcnet_vogd_v0_1_preflight_lab10_r1-pilot-w1",
      "scientific_interpretation": "NONE; no success, negative boundary or claim inferred",
      "status": "CLOSED_BY_USER"
    },
    {
      "bundle_id": "2026-11-20_mvcnet_block_exchange_001_lab10_qualification_r2-bundle",
      "contract": "ai4s/programs/mvcnet/research/cross_subject_block_exchange_20261120/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "intake": {
        "analysis_receipt_sha256": "4be1ba2a866b39ddbe3674bcaa6c5938b0273b70cc78eed63d066b8d79339594",
        "artifact_manifest_sha256": "6aaa3015eedfbee3ad5dd649851f4c3a104d889f5176a8cccd57826b308e64f5",
        "contract_sha256": "617926b42b2e2eb55cf03e2efeb58abe847619aade39ac1bdfcc4019c9eeca8b",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/cross_subject_block_exchange_20261120/qualification_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-20_mvcnet_block_exchange_001_lab10_qualification_r2-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-20_mvcnet_block_exchange_001_lab10_qualification_r2-tx",
        "transfer_bytes": 56300,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-20_mvcnet_block_exchange_001_lab10_qualification_r2-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/cross_subject_block_exchange_20261120/qualification_intake/qualification_result.json",
        "artifact_sha256": "69b275613d3926d8f1239828ee3388b9fa27de68f0c04286f969a925377ea737",
        "peak_memory_observed_mib": 7619,
        "peak_memory_status": "three_arm_source_only_five_epoch_observed",
        "peak_mib_by_arm": {
          "S0": 7619,
          "W0": 7619,
          "X0": 7619
        },
        "profile_kind": "three_arm_source_only_five_epoch"
      },
      "registered_at": "2026-11-20T15:54:03.323043+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-20_mvcnet_block_exchange_001_lab10_qualification_r2-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-11-20T16:39:32.978469+00:00"
    },
    {
      "bundle_id": "2026-11-22_mvcnet_envelope_rotation_001_lab10_qualification-bundle",
      "contract": "ai4s/programs/mvcnet/research/envelope_preserving_rotation_20261122/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "intake": {
        "analysis_receipt_sha256": "71c17e2123a3ff5fae173348c0588ea682f6e12c64d37eb94b996d28ef90eead",
        "artifact_manifest_sha256": "262dc26b0e7fb3c9152214137b85a72ecc9a46360506edf514e81be615ea2363",
        "contract_sha256": "c8293baa7e81a12d1cb86ac8edd36d57b08e1322dcf698eb25c980caba657992",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/envelope_preserving_rotation_20261122/qualification_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-22_mvcnet_envelope_rotation_001_lab10_qualification-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-22_mvcnet_envelope_rotation_001_lab10_qualification-tx",
        "transfer_bytes": 56255,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-22_mvcnet_envelope_rotation_001_lab10_qualification-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/envelope_preserving_rotation_20261122/qualification_intake/qualification_result.json",
        "artifact_sha256": "2d74d1e822fcab82385f1990f4b8d121ab9b0bd03c916208c029227f6cebde96",
        "peak_memory_observed_mib": 7631,
        "peak_memory_status": "three_arm_source_only_five_epoch_observed",
        "peak_mib_by_arm": {
          "C0": 7631,
          "I0": 7631,
          "S0": 7619
        },
        "profile_kind": "three_arm_source_only_five_epoch"
      },
      "registered_at": "2026-11-21T17:25:25.769844+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-22_mvcnet_envelope_rotation_001_lab10_qualification-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-11-21T17:29:20.654058+00:00"
    },
    {
      "bundle_id": "2026-11-22_mvcnet_rate125_001_lab10_qualification-bundle",
      "contract": "ai4s/programs/mvcnet/research/physical_time_pooling_125hz_20261122/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "intake": {
        "analysis_receipt_sha256": "0265c27c9607a71db5313c10cc449ccff03060b6bd30dcf8804f78c8726c555a",
        "artifact_manifest_sha256": "c425eb72f5c3720f8a94f28256b1989220f5f3f3f02462e5cb9ac98aafb03d65",
        "contract_sha256": "3fa61783780822ff67495f39d082f06d20db908ad8d322ee4d6476383e7c3e4b",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/physical_time_pooling_125hz_20261122/qualification_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-22_mvcnet_rate125_001_lab10_qualification-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-22_mvcnet_rate125_001_lab10_qualification-tx",
        "transfer_bytes": 55922,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-22_mvcnet_rate125_001_lab10_qualification-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/physical_time_pooling_125hz_20261122/qualification_intake/qualification_result.json",
        "artifact_sha256": "85040499532ab7e1537e395d3e56a419f3164e94b3b2ada4bd9ca339fe2beee6",
        "peak_memory_observed_mib": 7619,
        "peak_memory_status": "three_arm_source_only_five_epoch_observed",
        "peak_mib_by_arm": {
          "A125": 6151,
          "S0": 7619,
          "T125": 6111
        },
        "profile_kind": "three_arm_source_only_five_epoch"
      },
      "registered_at": "2026-11-22T09:24:38.602634+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-22_mvcnet_rate125_001_lab10_qualification-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-11-22T09:27:27.300840+00:00"
    },
    {
      "bundle_id": "2026-11-22_mvcnet_auxrate_001_lab10_qualification-bundle",
      "contract": "ai4s/programs/mvcnet/research/asymmetric_auxiliary_rate_20261122/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "intake": {
        "analysis_receipt_sha256": "843596ae743e33d7fd2b73cee3bc8ec3e75d62515053cb92efb55bdc4ae8e2e9",
        "artifact_manifest_sha256": "65279220228850b8852ff07b703c491e3b00dfe4ad009f70b85c003e00b3cfcf",
        "contract_sha256": "d3ed266514baaa75fda1ea401cc763c8f13ae875a7a3c475b81dee21021afc81",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/asymmetric_auxiliary_rate_20261122/qualification_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-22_mvcnet_auxrate_001_lab10_qualification-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-22_mvcnet_auxrate_001_lab10_qualification-tx",
        "transfer_bytes": 55902,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-22_mvcnet_auxrate_001_lab10_qualification-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/asymmetric_auxiliary_rate_20261122/qualification_intake/qualification_result.json",
        "artifact_sha256": "6b18a57729d56764be6d85941cc34dc5fb369e0845864620e7b4f3720d44895a",
        "peak_memory_observed_mib": 7619,
        "peak_memory_status": "three_arm_source_only_five_epoch_observed",
        "peak_mib_by_arm": {
          "F125": 6315,
          "L500": 6315,
          "S0": 7619
        },
        "profile_kind": "three_arm_source_only_five_epoch"
      },
      "registered_at": "2026-11-22T15:04:04.681461+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-22_mvcnet_auxrate_001_lab10_qualification-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-11-22T15:13:58.228615+00:00"
    },
    {
      "bundle_id": "2026-11-22_mvcnet_auxspace_001_lab10_qualification-bundle",
      "contract": "ai4s/programs/mvcnet/research/spatial_auxiliary_basis_20261122/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "intake": {
        "analysis_receipt_sha256": "ce88b718c2257a2fd873048f55228c0c643ab4e09062073267af05d32a42612e",
        "artifact_manifest_sha256": "17341fdb08051901103bbc8980d7c21f2a3755d87d23b834a93496872592e080",
        "contract_sha256": "a3d6e73eda27fc10d9cf2321aa31499ec6e7c351c56483cdefef3e757a80071d",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/spatial_auxiliary_basis_20261122/qualification_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-22_mvcnet_auxspace_001_lab10_qualification-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-22_mvcnet_auxspace_001_lab10_qualification-tx",
        "transfer_bytes": 55842,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-22_mvcnet_auxspace_001_lab10_qualification-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/spatial_auxiliary_basis_20261122/qualification_intake/qualification_result.json",
        "artifact_sha256": "59801441ba35e956d7fbb6c90f8beb399d8b8f1f49bbdb236e0097a16416899c",
        "peak_memory_observed_mib": 7619,
        "peak_memory_status": "three_arm_source_only_five_epoch_observed",
        "peak_mib_by_arm": {
          "J8": 6287,
          "P8": 6287,
          "S0": 7619
        },
        "profile_kind": "three_arm_source_only_five_epoch"
      },
      "registered_at": "2026-11-22T15:23:02.905983+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-22_mvcnet_auxspace_001_lab10_qualification-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-11-22T15:26:11.168509+00:00"
    },
    {
      "bundle_id": "2026-11-23_mvcnet_reflectcvc_001_lab10_qualification-bundle",
      "contract": "ai4s/programs/mvcnet/research/cvc_reflection_axis_20261123/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "intake": {
        "analysis_receipt_sha256": "7f86999f1486a6aad2a28ff5a620f879ef4ea5b1bb5b01090e09406f2d4cadf2",
        "artifact_manifest_sha256": "5d1bcbf3bd0a0956c7cb49ea0d9c0509795a19fb93b999528ccad66e1cf2e751",
        "contract_sha256": "d65f929f0bb36d51225846d878c6e14cd99ea8751ac6eea03991dec4b6006fdc",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/cvc_reflection_axis_20261123/qualification_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-23_mvcnet_reflectcvc_001_lab10_qualification-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-23_mvcnet_reflectcvc_001_lab10_qualification-tx",
        "transfer_bytes": 56007,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-23_mvcnet_reflectcvc_001_lab10_qualification-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/cvc_reflection_axis_20261123/qualification_intake/qualification_result.json",
        "artifact_sha256": "6687de6410e50b48358f0ac14af2100e4b1d23e50f522ea9e38e6ee15e13d977",
        "peak_memory_observed_mib": 7619,
        "peak_memory_status": "three_arm_source_only_five_epoch_observed",
        "peak_mib_by_arm": {
          "H0": 7619,
          "K0": 7619,
          "S0": 7619
        },
        "profile_kind": "three_arm_source_only_five_epoch"
      },
      "registered_at": "2026-11-23T02:41:38.671283+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-23_mvcnet_reflectcvc_001_lab10_qualification-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-11-23T02:52:19.638528+00:00"
    },
    {
      "bundle_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_qualification-bundle",
      "contract": "ai4s/programs/mvcnet/research/cvc_shared_dropout_20261123/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "intake": {
        "analysis_receipt_sha256": "17ff181fda91b4c21da381cf7c91b2992c6918dab1bb744aeea0184a37e2d42c",
        "artifact_manifest_sha256": "954c42e83fa37da2a85ab0ead642c06c1546ad1e048758542cb5d47dbc6f3e54",
        "contract_sha256": "bf546927f022abe901122fc048c4144c09d352b31596db323e0111dcd7e18e30",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/cvc_shared_dropout_20261123/qualification_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_qualification-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_qualification-tx",
        "transfer_bytes": 55993,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-23_mvcnet_cvcdropout_001_lab10_qualification-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/cvc_shared_dropout_20261123/qualification_intake/qualification_result.json",
        "artifact_sha256": "b027923e38a2b5d6ae376c4f326616a47f05a598d6ab1715a2e0a1439ac08c59",
        "peak_memory_observed_mib": 7621,
        "peak_memory_status": "three_arm_source_only_five_epoch_observed",
        "peak_mib_by_arm": {
          "D0": 7621,
          "I0": 7621,
          "S0": 7619
        },
        "profile_kind": "three_arm_source_only_five_epoch"
      },
      "registered_at": "2026-11-23T13:17:16.714019+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_qualification-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-11-23T13:33:12.026271+00:00"
    },
    {
      "bundle_id": "2026-11-26_mvcnet_centralrow_001_lab10_qualification-bundle",
      "contract": "ai4s/programs/mvcnet/research/central_row_augmentation_20261126/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "intake": {
        "analysis_receipt_sha256": "5d337c367dd3c06f3161336a987b5d96819907ff4e3f3bafd961877947d7966b",
        "artifact_manifest_sha256": "a9315022707d9bc6c89a4618fe2ce4efa9933632c53e844ef5f6ce3930e208f6",
        "contract_sha256": "bb3030c4db5cde48250dc344868e64ee7755d695e14626f606d5c6e2353d3fc1",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/central_row_augmentation_20261126/qualification_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-26_mvcnet_centralrow_001_lab10_qualification-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-26_mvcnet_centralrow_001_lab10_qualification-tx",
        "transfer_bytes": 55983,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-26_mvcnet_centralrow_001_lab10_qualification-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/central_row_augmentation_20261126/qualification_intake/qualification_result.json",
        "artifact_sha256": "6fdc9b4f0be86366426f7686baca15b5ac02d2758f0c95def0ac0db44e4a7497",
        "peak_memory_observed_mib": 7627,
        "peak_memory_status": "three_arm_source_only_five_epoch_observed",
        "peak_mib_by_arm": {
          "G0": 7627,
          "J0": 7627,
          "S0": 7619
        },
        "profile_kind": "three_arm_source_only_five_epoch"
      },
      "registered_at": "2026-11-26T08:43:06.488066+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-26_mvcnet_centralrow_001_lab10_qualification-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-11-26T09:03:09.867068+00:00"
    },
    {
      "bundle_id": "2026-11-27_mvcnet_pool_antialias_001_lab10_qualification-bundle",
      "contract": "ai4s/programs/mvcnet/research/ifnet_pool_antialias_20261127/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "intake": {
        "analysis_receipt_sha256": "636294bce617d9c69b7763a14825dc17e342f76c9bf041890b78d46b6b258700",
        "artifact_manifest_sha256": "aba09233f09b234fa61a830934c1c5963fe7a58005a6a82a3c80b520c1925596",
        "contract_sha256": "141ba0f6554b10e16218680c0e377863f416cda64108449e171be188d095f6b1",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/ifnet_pool_antialias_20261127/qualification_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-27_mvcnet_pool_antialias_001_lab10_qualification-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-27_mvcnet_pool_antialias_001_lab10_qualification-tx",
        "transfer_bytes": 56254,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-27_mvcnet_pool_antialias_001_lab10_qualification-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/ifnet_pool_antialias_20261127/qualification_intake/qualification_result.json",
        "artifact_sha256": "9169132289397272e7446ffe4f2290f5cc26ef27bd85ad1ef2b9eeff51928035",
        "peak_memory_observed_mib": 7695,
        "peak_memory_status": "three_arm_source_only_five_epoch_observed",
        "peak_mib_by_arm": {
          "G0": 7695,
          "J0": 7619,
          "S0": 7619
        },
        "profile_kind": "three_arm_source_only_five_epoch"
      },
      "registered_at": "2026-11-27T07:05:05.699073+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-27_mvcnet_pool_antialias_001_lab10_qualification-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-11-27T07:07:54.636657+00:00"
    },
    {
      "bundle_id": "2026-11-27_mvcnet_view_ce_balance_001_lab10_qualification-bundle",
      "contract": "ai4s/programs/mvcnet/research/ifnet_view_ce_balance_20261127/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "intake": {
        "analysis_receipt_sha256": "6e34a11b5c0899fb4c5763e52e8f6630dd83321618c001114864d200e7006d60",
        "artifact_manifest_sha256": "9fae176b45ba82f56abfb47bd11d28f06cd413a9ae4c5c314653be4dd7f0beb3",
        "contract_sha256": "4e0e6b376c6c22e0fca6fe77e137b190bcedc0daa9efca3dc7e7023ca92ba8ce",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/ifnet_view_ce_balance_20261127/qualification_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-27_mvcnet_view_ce_balance_001_lab10_qualification-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-27_mvcnet_view_ce_balance_001_lab10_qualification-tx",
        "transfer_bytes": 56336,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-27_mvcnet_view_ce_balance_001_lab10_qualification-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/ifnet_view_ce_balance_20261127/qualification_intake/qualification_result.json",
        "artifact_sha256": "0ab47830d0400f193a53b708e6b618c13079d9c229b20e3918a7d21cceb1b3af",
        "peak_memory_observed_mib": 7619,
        "peak_memory_status": "three_arm_source_only_five_epoch_observed",
        "peak_mib_by_arm": {
          "G0": 7619,
          "J0": 7619,
          "S0": 7619
        },
        "profile_kind": "three_arm_source_only_five_epoch"
      },
      "registered_at": "2026-11-27T14:27:11.373935+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-27_mvcnet_view_ce_balance_001_lab10_qualification-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-11-27T14:43:15.786025+00:00"
    },
    {
      "bundle_id": "2026-11-28_mvcnet_view_ce_balance_xdataset_lab10_qualification-bundle",
      "completed_at": "2026-11-27T18:15:39.478972+00:00",
      "contract": "ai4s/programs/mvcnet/research/ifnet_view_ce_balance_xdataset_20261128/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "failure_class": "MISSING_HISTORICAL_CR_CALLBACK_AND_INCOMPLETE_DRIVER_TELEMETRY",
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-28_mvcnet_view_ce_balance_xdataset_lab10_qualification-full-w1",
      "registered_at": "2026-11-27T18:05:45.588104+00:00",
      "remote_capture": "ai4s/programs/mvcnet/research/ifnet_view_ce_balance_xdataset_20261128/QUALIFICATION_FAILED_PARTIAL_004.json",
      "remote_capture_sha256": "985f9da4f5baf84e840597bbfaee212a87268f448de18a3b08c5c034829c7e01",
      "repair_run_id": "2026-11-28_mvcnet_view_ce_balance_xdataset_lab10_qualification_r1-full-w1",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-28_mvcnet_view_ce_balance_xdataset_lab10_qualification-full-w1",
      "status": "FAILED",
      "verified_intake": false
    },
    {
      "bundle_id": "2026-11-28_mvcnet_view_ce_balance_xdataset_lab10_qualification_r1-bundle",
      "contract": "ai4s/programs/mvcnet/research/ifnet_view_ce_balance_xdataset_20261128/QUALIFICATION_REPAIR_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "intake": {
        "analysis_receipt_sha256": "d3acede5ab98e3763d170de93b4387009b98c9b02469a1d42ee86718e32de1ed",
        "artifact_manifest_sha256": "f7efed9915f209d3b07eb7933c14203a300d3deeddcbc4424dac1c2fcd47ba2d",
        "contract_sha256": "71ba4cb12a63df4a7546803bca5fc3a98ce35ba3d0705006d2360e10e53e7bb1",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/ifnet_view_ce_balance_xdataset_20261128/qualification_repair_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-28_mvcnet_view_ce_balance_xdataset_lab10_qualification_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-28_mvcnet_view_ce_balance_xdataset_lab10_qualification_r1-tx",
        "transfer_bytes": 163525,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-28_mvcnet_view_ce_balance_xdataset_lab10_qualification_r1-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/ifnet_view_ce_balance_xdataset_20261128/qualification_repair_intake/qualification_result.json",
        "artifact_sha256": "6885393366fcdc9a3a9e6c36dcbc10eb7ad93bd910db6a95540c97ea1315c366",
        "peak_memory_observed_mib": 6415,
        "peak_memory_status": "nine_job_source_only_five_epoch_observed",
        "peak_mib_by_arm": {
          "BNCI2014002/G0": 6415,
          "BNCI2014002/J0": 6415,
          "BNCI2014002/S0": 6415,
          "BNCI2014004/G0": 6131,
          "BNCI2014004/J0": 6131,
          "BNCI2014004/S0": 6131,
          "Zhou2016/G0": 6399,
          "Zhou2016/J0": 6399,
          "Zhou2016/S0": 6399
        },
        "profile_kind": "nine_job_source_only_five_epoch"
      },
      "registered_at": "2026-11-27T18:16:55.563304+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-28_mvcnet_view_ce_balance_xdataset_lab10_qualification_r1-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-11-27T18:22:08.074195+00:00"
    },
    {
      "bundle_id": "2026-11-28_mvcnet_reference_rank1_001_lab10_qualification-bundle",
      "completed_at": "2026-11-28T05:54:55.645030+00:00",
      "contract": "ai4s/programs/mvcnet/research/ifnet_reference_rank1_20261128/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "failure_class": "USER_SUPERSEDED_CAPACITY_POLICY_ZERO_ATTEMPTS",
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-28_mvcnet_reference_rank1_001_lab10_qualification-full-w1",
      "registered_at": "2026-11-28T03:55:43.551451+00:00",
      "remote_capture_sha256": "15458f3bafae4d9fba091d6ffb20e8521e5efc8bf1aa791118719969d52a232f",
      "replacement_run_id": "2026-11-28_mvcnet_reference_rank1_001_lab10_qualification_mem-full-w1",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-28_mvcnet_reference_rank1_001_lab10_qualification-full-w1",
      "status": "FAILED",
      "verified_intake": false
    },
    {
      "bundle_id": "2026-11-28_mvcnet_reference_rank1_001_lab10_qualification_mem-bundle",
      "contract": "ai4s/programs/mvcnet/research/ifnet_reference_rank1_20261128/QUALIFICATION_MEMORY_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "intake": {
        "analysis_receipt_sha256": "47206a9d7361ba6f5fba6cf2a3894d2a06fc8a6e402b588ff10b323a69dfb79d",
        "artifact_manifest_sha256": "46f128395190149641b1289b92742fc7d825323bde7009b00df3b1965a8cfbf7",
        "contract_sha256": "29d062697b194301ec0b9271234feab36f35b7070607cfa4be59563a3d0b994d",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/ifnet_reference_rank1_20261128/qualification_memory_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-28_mvcnet_reference_rank1_001_lab10_qualification_mem-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-28_mvcnet_reference_rank1_001_lab10_qualification_mem-tx",
        "transfer_bytes": 56907,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-28_mvcnet_reference_rank1_001_lab10_qualification_mem-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/ifnet_reference_rank1_20261128/qualification_memory_intake/qualification_result.json",
        "artifact_sha256": "839760a806f00be4caa9d7bdb96f65bab68734ca27cd942bcf24d92d9547f591",
        "peak_memory_observed_mib": 7647,
        "peak_memory_status": "three_arm_source_only_five_epoch_observed",
        "peak_mib_by_arm": {
          "G0": 7647,
          "J0": 7647,
          "S0": 7619
        },
        "profile_kind": "three_arm_source_only_five_epoch"
      },
      "registered_at": "2026-11-28T05:54:59.569550+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-28_mvcnet_reference_rank1_001_lab10_qualification_mem-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-11-28T05:58:34.024402+00:00"
    },
    {
      "bundle_id": "2026-11-28_mvcnet_damvnet_001_lab10_qualification-bundle",
      "closed_at": "2026-11-28T13:06:35.628666+00:00",
      "consumed_attempts_per_task": 1,
      "contract": "ai4s/programs/mvcnet/research/damvnet_001_20261128/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "forensic_manifest": "ai4s/programs/mvcnet/research/damvnet_001_20261128/qualification_failure/SHA256SUMS",
      "forensic_manifest_sha256": "eb46e140eef704dd9de13982b65fc5d88656dd9f720a86e9624cf5a11d0463f6",
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-28_mvcnet_damvnet_001_lab10_qualification-full-w1",
      "outer_evaluations": 0,
      "registered_at": "2026-11-28T12:56:43.018619+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-28_mvcnet_damvnet_001_lab10_qualification-full-w1",
      "science_decision": null,
      "scientific_fits": 0,
      "status": "FAILED_ENGINEERING",
      "technical_result": "P0_OOM_AND_F0_TELEMETRY_FAILURE",
      "timing": {
        "contract_sha256": "53d725d83e2bfdad52e26dd067536848047f742d6efcc0a3414d016d2df777f2",
        "execution_seconds": 190.43292617797852,
        "queue_seconds": 8.783488273620605,
        "queue_time_policy": "exclude_resource_wait",
        "run_id": "2026-11-28_mvcnet_damvnet_001_lab10_qualification-full-w1",
        "transaction_id": "2026-11-28_mvcnet_damvnet_001_lab10_qualification-tx",
        "waiting_for_resources": false,
        "wall_seconds": 199.21641445159912
      }
    },
    {
      "bundle_id": "2026-11-28_mvcnet_damvnet_001_lab10_qualification_r1-bundle",
      "closed_at": "2026-11-28T13:38:37.360399+00:00",
      "consumed_attempts_per_task": 1,
      "contract": "ai4s/programs/mvcnet/research/damvnet_001_20261128/qualification_repair1/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "forensic_manifest": "ai4s/programs/mvcnet/research/damvnet_001_20261128/qualification_repair1/failure/SHA256SUMS",
      "forensic_manifest_sha256": "6e48e2bfcb21b0aec73c9cf3184685db21bd6616a17043c4f51d6b861d579ffd",
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-28_mvcnet_damvnet_001_lab10_qualification_r1-full-w1",
      "outer_evaluations": 0,
      "registered_at": "2026-11-28T13:25:27.467936+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-28_mvcnet_damvnet_001_lab10_qualification_r1-full-w1",
      "science_decision": null,
      "scientific_fits": 0,
      "status": "FAILED_ENGINEERING",
      "technical_result": "P0_F0_SAMPLER_IMPORT_ERROR",
      "timing": {
        "contract_sha256": "c566ceb1896a4aa5ba378ffb6b5222930761e7e0860255ed2b1e1f24d3c6fb42",
        "execution_seconds": 11.52593183517456,
        "queue_seconds": 567.9003531932831,
        "queue_time_policy": "exclude_resource_wait",
        "run_id": "2026-11-28_mvcnet_damvnet_001_lab10_qualification_r1-full-w1",
        "transaction_id": "2026-11-28_mvcnet_damvnet_001_lab10_qualification_r1-tx",
        "waiting_for_resources": false,
        "wall_seconds": 579.4262850284576
      }
    },
    {
      "bundle_id": "2026-11-28_mvcnet_damvnet_001_lab10_qualification_r2-bundle",
      "contract": "ai4s/programs/mvcnet/research/damvnet_001_20261128/qualification_repair2/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "b0_preflight.json",
      "intake": {
        "analysis_receipt_sha256": "6d56de59388594a20659bfb461c38d57d243bcad50f0132d2c84203a52de25f3",
        "artifact_manifest_sha256": "7e37afeee12b4ec699b33ff09e3e5cd7d635f09935af280685eefd9bd286db9a",
        "contract_sha256": "ab62aee5fc3794f709026ab9c42844c5af4b785210371a102a3e9eaffa69169f",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/damvnet_001_20261128/qualification_repair2/qualification_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-28_mvcnet_damvnet_001_lab10_qualification_r2-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-28_mvcnet_damvnet_001_lab10_qualification_r2-tx",
        "transfer_bytes": 39157,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-28_mvcnet_damvnet_001_lab10_qualification_r2-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/damvnet_001_20261128/qualification_repair2/qualification_intake/qualification_result.json",
        "artifact_sha256": "4de06ef8376a30044ac73896bb098698c94469b453a68b353bde2adf6c8694e3",
        "peak_memory_observed_mib": 7619,
        "peak_memory_status": "two_arm_source_only_five_epoch_observed",
        "peak_mib_by_arm": {
          "F0": 7619,
          "P0": 7619
        },
        "profile_kind": "two_arm_source_only_five_epoch"
      },
      "registered_at": "2026-11-28T13:45:20.011246+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-28_mvcnet_damvnet_001_lab10_qualification_r2-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-11-28T13:50:20.881395+00:00"
    },
    {
      "bundle_id": "2026-11-30_mvcnet_source_pseudotarget_lab10_qualification_r1-bundle",
      "contract": "ai4s/programs/mvcnet/research/source_pseudotarget_001_004_20261130/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "intake": {
        "analysis_receipt_sha256": "65600d2c5862a3d4b468b666ae61972f2147ae49e1fcd0d8d2d9e3e662314dc7",
        "artifact_manifest_sha256": "57bd221a0b2a685c62db1f7a26502f3ae358081dfa660d6d91ad8fa53dc9077f",
        "contract_sha256": "6a4a27e87786a50b03f94b6fa98f71d939bc4e872e39a7fbfc3ef3fa485b2d5a",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/source_pseudotarget_001_004_20261130/qualification_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-30_mvcnet_source_pseudotarget_lab10_qualification_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-30_mvcnet_source_pseudotarget_lab10_qualification_r1-tx",
        "transfer_bytes": 26082,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-30_mvcnet_source_pseudotarget_lab10_qualification_r1-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/source_pseudotarget_001_004_20261130/qualification_intake/qualification_result.json",
        "artifact_sha256": "738fd69ba22b96b78f998dc135515c69e21941c1b1543aa4d831519a10d6ce0c",
        "environment_fingerprint": null,
        "full_process_peak_memory_mib_by_dataset": {
          "001": 2707,
          "004": 1817
        },
        "peak_memory_observed_mib": 2707,
        "peak_memory_status": "full_process_synthetic_b16_one_adam_step_observed",
        "profile_kind": "synthetic_short_step_gpu",
        "scope_boundary": "Synthetic one-step GPU wiring/resource preflight only; not a 100-epoch profile, scientific result, or performance claim.",
        "task_evidence_sha256": {
          "qualification-001": "49a1f9b6a409517fe568b6e6dba22f3647309828f0d9f0b1570b12a6d1253b95",
          "qualification-004": "29a46e55caf78242ea123cdeb5bdbd352bbde43beb8697234a575b4c0ddcc623"
        }
      },
      "registered_at": "2026-11-29T16:48:30.435149+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-30_mvcnet_source_pseudotarget_lab10_qualification_r1-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-11-29T16:56:05.763936+00:00"
    },
    {
      "archived_at": "2026-11-30T10:20:37.921872+00:00",
      "bundle_id": "2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_qualification-repair1-bundle",
      "contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime05/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "failure_receipt": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime05/qualification_failure_capture/FAILURE_RECEIPT.json",
      "failure_receipt_sha256": "0e3115d4a48c11c384dcb453cb4d7ac7f123d7494641a0bac0520038c2495fd1",
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_qualification-full-w1",
      "registered_at": "2026-11-30T09:51:56.829193+00:00",
      "remote_status": "FAILED",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_qualification-full-w1",
      "scientific_effect_evaluated": false,
      "status": "FAILED_ENGINEERING_QUALIFICATION"
    },
    {
      "bundle_id": "2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_qualification_r1-bundle",
      "contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime05_retry1/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "b0_preflight.json",
      "intake": {
        "analysis_receipt_sha256": "f13174d8e69d04209ee45814c73b8c6c3d864b04bed098a37d45cb1036ecfafd",
        "artifact_manifest_sha256": "1661e445f6369bfd2a6aca8ebe4b62d48dc6e9743b3574d1ba0627c630d0fb4d",
        "contract_sha256": "c2d757f41a9ea2c379c008dd60107f25b7019d4e2182c61c2b914c7b7ca09312",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime05_retry1/qualification_r1_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_qualification_r1-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_qualification_r1-tx",
        "transfer_bytes": 38432,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_qualification_r1-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime05_retry1/qualification_r1_intake/qualification_result.json",
        "artifact_sha256": "cbdcf2c255aa0bbff9a488fc39829fc2b0c3c0dca246dc516031a1c1ce72025d",
        "peak_memory_observed_mib": 9022,
        "peak_memory_status": "three_arm_source_only_five_epoch_observed",
        "peak_mib_by_arm": {
          "G0": 9022,
          "M": 9022,
          "P": 9022
        },
        "profile_kind": "three_arm_source_only_five_epoch"
      },
      "registered_at": "2026-11-30T10:29:58.855907+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-11-30_mvcnet_session_covariance_augmentation_001_lab10_qualification_r1-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-11-30T12:27:51.306270+00:00"
    },
    {
      "bundle_id": "2026-12-01_mvcnet_paired_temporal_binding_001_lab10_qualification-bundle-r3",
      "contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17/QUALIFICATION_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "failure_receipt": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17/qualification_failure_capture/FAILURE_RECEIPT.json",
      "failure_receipt_sha256": "28d567f5ca91beb1bfe1eccf13904a4cc6c67ff2acb2434326c1d0b73dbc19c5",
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-12-01_mvcnet_paired_temporal_binding_001_lab10_qualification-full-w1",
      "recorded_at": "2026-12-01T13:21:32.921438+00:00",
      "registered_at": "2026-12-01T13:11:06.871587+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "root_cause": "immutable bundle lacks checksum-bound host worker at ai4s/programs/mvcnet/research/ifnet_view_ce_balance_20261127/worker.py; exit before source or CUDA training",
      "run_id": "2026-12-01_mvcnet_paired_temporal_binding_001_lab10_qualification-full-w1",
      "scientific_fit_count": 0,
      "status": "FAILED_ENGINEERING_QUALIFICATION",
      "target_samples_scored": 0,
      "terminal_engineering_status": "FAILED"
    },
    {
      "bundle_id": "2026-12-01_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery1-bundle-r3",
      "contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery1/QUALIFICATION_RECOVERY1_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "failure_receipt": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery2/PARENT_CLOSEOUT.json",
      "failure_receipt_sha256": "a33f93b228f72d148d3113e04b415c5507341dcc1420358d554e2b78f7d27e78",
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-12-01_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery1-full-w1",
      "recorded_at": "2026-12-01T14:33:59.198228+00:00",
      "registered_at": "2026-12-01T13:39:32.662848+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-12-01_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery1-full-w1",
      "scientific_fit_count": 0,
      "status": "FAILED_ENGINEERING_QUALIFICATION",
      "terminal_engineering_status": "FAILED"
    },
    {
      "bundle_id": "2026-12-01_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery2-bundle-r1",
      "contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery2/QUALIFICATION_RECOVERY2_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "failed_qualification_arms": [
        "C"
      ],
      "failure_receipt": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery3/PARENT_CLOSEOUT.json",
      "failure_receipt_sha256": "8d36a51844c5bd41b3380315bdecc03db3a57f0b36e99066414f9e7b191f1255",
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-12-01_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery2-full-w1",
      "recorded_at": "2026-12-01T16:05:31.795856+00:00",
      "registered_at": "2026-12-01T14:45:36.224902+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "reused_qualification_arms": [
        "G0",
        "P"
      ],
      "run_id": "2026-12-01_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery2-full-w1",
      "scheduler_counts": {
        "completed": 2,
        "failed": 1,
        "pending": 0,
        "reservation_sync_failures": [],
        "resource_probe_failures": [],
        "running": 0,
        "total": 3
      },
      "scientific_fit_count": 0,
      "status": "FAILED_ENGINEERING_QUALIFICATION",
      "target_samples_scored": 0,
      "terminal_engineering_status": "FAILED",
      "verified": false
    },
    {
      "bundle_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery3-bundle-r1",
      "contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery3/QUALIFICATION_RECOVERY3_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "failure_reason": "RuntimeError: Unable to find a valid cuDNN algorithm to run convolution",
      "failure_receipt": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery3/TERMINAL_RECEIPT.json",
      "failure_receipt_sha256": "2125d1c5e3023f612799a796efac754de49a7f8891b1219d4f46f40905428c28",
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-12-02_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery3-full-w1",
      "recorded_at": "2026-12-01T16:11:20.798966+00:00",
      "registered_at": "2026-12-01T16:08:40.866623+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery3-full-w1",
      "scheduler_counts": {
        "completed": 0,
        "failed": 1,
        "pending": 0,
        "running": 0,
        "total": 1
      },
      "scientific_fit_count": 0,
      "status": "FAILED_ENGINEERING_QUALIFICATION",
      "target_samples_scored": 0,
      "terminal_engineering_status": "FAILED",
      "verified": false
    },
    {
      "bundle_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery4-bundle-r1",
      "contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery4/QUALIFICATION_RECOVERY4_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "intake": {
        "analysis_receipt_sha256": "3ed016f02c2d84dbd32002cf1f344b5ce6da4fb79b83133d7eb95234ed566254",
        "artifact_manifest_sha256": "62f75763bc5f9a40918ba7eef8f41878edc8c078737628edc2d434dc1793358c",
        "contract_sha256": "9c459b79e94e97b8f87504a9c24e8846ad938516b31d9915b42af192d6ae551d",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery4/qualification_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery4-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery4-tx",
        "transfer_bytes": 68149,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-12-02_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery4-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery4/qualification_intake/qualification_result.json",
        "artifact_sha256": "30ebccd0b9fc599a8e7bc780b940871ce3471431951d972681e2765b003452f8",
        "environment_family": "lab10-mieeg-cuda",
        "environment_fingerprint": "ee0dae875737797185a212a786bf3bad5e09cfb95c21759f59963c6522fccbbf",
        "peak_memory_observed_mib": 7747,
        "peak_memory_status": "three_arm_source_only_five_epoch_observed",
        "peak_mib_by_arm": {
          "C": 7057,
          "G0": 7619,
          "P": 7747
        },
        "profile_kind": "three_arm_source_only_five_epoch"
      },
      "registered_at": "2026-12-01T16:18:13.820513+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery4-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-12-01T16:59:35.722355+00:00"
    },
    {
      "bundle_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery5-bundle-r1",
      "contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery5/QUALIFICATION_RECOVERY5_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "qualification_result.json",
      "intake": {
        "analysis_receipt_sha256": "bb73b0a2f60a3d650c5a5391f1467c2846aa7293bca393eee1654736188b8d40",
        "artifact_manifest_sha256": "cabe724a45bf0f84af198740cda90b9ac31c1451d4dcef122030fa94fe8e77b0",
        "contract_sha256": "ed08ba2fc24301f86c194ba32ae9cab8cf87333fb5d5aaa094e7912489c1e3ed",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery5/qualification_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery5-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery5-tx",
        "transfer_bytes": 76096,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-12-02_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery5-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime17_recovery5/qualification_intake/qualification_result.json",
        "artifact_sha256": "7cd2fbfb1557f9161f23a525674f2095edafd6b4c38e138d561f253854b188e3",
        "environment_family": "lab10-mieeg-cuda",
        "environment_fingerprint": "ee0dae875737797185a212a786bf3bad5e09cfb95c21759f59963c6522fccbbf",
        "peak_memory_observed_mib": 7747,
        "peak_memory_status": "three_arm_source_only_five_epoch_observed",
        "peak_mib_by_arm": {
          "C": 3687,
          "G0": 7619,
          "P": 7747
        },
        "profile_kind": "three_arm_source_only_five_epoch"
      },
      "registered_at": "2026-12-02T08:45:57.066215+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": false,
      "resume_status": "READY",
      "run_id": "2026-12-02_mvcnet_paired_temporal_binding_001_lab10_qualification_recovery5-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-12-02T08:53:46.747891+00:00"
    },
    {
      "bundle_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2_diag-bundle",
      "contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime29_repair2/DIAGNOSTIC_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "diagnostic_result.json",
      "intake": {
        "analysis_receipt_sha256": "c25b75a957a6fe279aade5faa70185f432ed896f2dec06e87287e7fe952eb3c5",
        "artifact_manifest_sha256": "2206ce09c36791d31c3c1851a02da8775b9c8e5d0c208c12f5d2ae150a3ffd9b",
        "contract_sha256": "0e319e91c4ea9082b80804d5446bac46eebd178051b3a31244048b38bd5973c2",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime29_repair2/diagnostic_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2_diag-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2_diag-tx",
        "transfer_bytes": 64963,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2_diag-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime29_repair2/diagnostic_intake/diagnostic_result.json",
        "artifact_sha256": "019fbe3e1ccd447f3056db6b5f767d7528b277059fa0c466e6162aaf68d0e539",
        "first_nonfinite": null,
        "peak_memory_observed_mib": 7107,
        "peak_memory_status": "source_only_diagnostic_observed",
        "profile_kind": "one_coordinate_first_epoch_nonfinite_diagnostic",
        "target_samples_scored": 0,
        "task_evidence_sha256": "23a2a1491560f44a2213cf0b03d83a67a04d43dba2272e6dfa385b736d92b8af",
        "updates": 58,
        "validation_samples_scored": 0
      },
      "registered_at": "2026-12-04T06:06:57.003737+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": true,
      "resume_status": "INVALID",
      "run_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2_diag-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-12-04T06:14:48.065494+00:00"
    },
    {
      "bundle_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2_diag_gpu2-bundle",
      "contract": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime29_repair2/DIAGNOSTIC_GPU2_CONTRACT.json",
      "executor_id": "lab10",
      "expected_artifact": "diagnostic_result.json",
      "intake": {
        "analysis_receipt_sha256": "f7f16867cac0ab5c09cc11b5018ca9eec96fb8503cb88eafee0556eeda2fdb81",
        "artifact_manifest_sha256": "78e10cd6133f41e3bab8b477844cfc260de9d5758a541ba1f9e656b8e2b4921a",
        "contract_sha256": "50604a5f59b2de0d96fc5e05e479d80f4c387139e5e278034e655a7fa89a5d65",
        "full_payload_local": false,
        "intake_path": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime29_repair2/diagnostic_gpu2_intake",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2_diag_gpu2-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2_diag_gpu2-tx",
        "transfer_bytes": 67708,
        "verified": true
      },
      "kind": "engineering_preflight",
      "operation_id": "mvcnet:engineering_preflight:2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2_diag_gpu2-full-w1",
      "preflight": {
        "artifact": "ai4s/programs/mvcnet/research/serial_selection_v42_20261130/runtime29_repair2/diagnostic_gpu2_intake/diagnostic_result.json",
        "artifact_sha256": "a5e02652b85702fc786a2a12979b62fb2828b01f51d4c441b9002367591d8a88",
        "first_nonfinite": null,
        "peak_memory_observed_mib": 7107,
        "peak_memory_status": "source_only_diagnostic_observed",
        "profile_kind": "one_coordinate_first_epoch_nonfinite_diagnostic",
        "target_samples_scored": 0,
        "task_evidence_sha256": "86e26dfb0d722ffac6468630a2ae9970637c781e5a22ac2f1ed90632027ccef4",
        "updates": 58,
        "validation_samples_scored": 0
      },
      "registered_at": "2026-12-04T06:14:51.589147+00:00",
      "result_role": "engineering_preflight_only_no_performance_claim",
      "resume_paused": true,
      "resume_status": "INVALID",
      "run_id": "2026-12-04_mvcnet_paired_trial_difference_001_lab10_repair2_diag_gpu2-full-w1",
      "status": "VERIFIED_INTAKE",
      "verified_at": "2026-12-04T06:18:34.722483+00:00"
    }
  ],
  "paused": false,
  "pending_execution_budget": {
    "accounting_started_at": "2026-11-04T13:54:00+00:00",
    "auto_budget_extension_authorized": false,
    "automatic_training_retries": 0,
    "budget_reset": false,
    "closeout_reserve_hours": 6,
    "duration_hours": 42,
    "engineering_repairs": 1,
    "operations": [
      "upload",
      "launch",
      "probe",
      "fetch",
      "intake"
    ],
    "queue_credit_seconds": 0,
    "repair_authorization_ref": "ai4s/programs/mvcnet/research/acm-r1/execution/checkrepair2/packfix1/AUTHORIZATION.json",
    "repair_authorization_sha256": "1f366eb28c3b316cd442dc33d06d78661abe2e18157a20278b9fd34d73475f6a",
    "repair_contract_sha256": "012358fb085a8f819ac864e361677901f025123a73695726355b437fccca06e7",
    "source_run_id": "2026-11-04_mvcnet_acm_r1_lab10_r1_repair1-full-w1",
    "stage2_authorized": false,
    "stopped_time_credit": false,
    "transaction_hours": 4
  },
  "prelaunch_supersessions": [
    {
      "bundle_id": "2026-09-15_mvcnet_ccf_lab10_bundle_r2",
      "dispatch_status": "PENDING_UPLOAD",
      "dispatch_units": 147,
      "estimated_training_hours": 9.188,
      "execution_mode": "user_managed",
      "executor_id": "lab10",
      "planned_units": 149,
      "recorded_at": "2026-09-15T17:26:41.540391+00:00",
      "recovery_of": "2026-09-15_mvcnet_ccf_lab10_r1-full-w1",
      "round_id": "mvcnet-contrastive-factorial-diagnostic-lab10-r2",
      "run_prefix": "2026-09-15_mvcnet_ccf_lab10_r2",
      "transaction_operations": [
        {
          "operation": "upload",
          "recorded_at": "2026-09-15T17:27:14.655612+00:00",
          "result": {
            "action": "UPLOADED",
            "monitor_powershell": "[REDACTED_MACHINE]",
            "run_id": "2026-09-15_mvcnet_ccf_lab10_r2-full-w1"
          }
        }
      ]
    }
  ],
  "program_id": "mvcnet",
  "provenance_corrections": [
    {
      "previous": {
        "intake_path": "results/logs/remote/2026-09-03_ai4s_mvcnet_scva_s0p0_lab10_r2-full-w1",
        "run_id": "2026-09-03_ai4s_mvcnet_scva_s0p0_lab10_r2-full-w1",
        "run_status": "complete",
        "verified": true,
        "verified_at": "2026-09-03T11:34:40.725862+00:00"
      },
      "reason": "manual TAPR verified intake did not refresh last_verified_intake; correct pointer without changing decisions or budget",
      "replacement": {
        "artifact_manifest_sha256": "c7fab3f9dc8f664e0a3d7f7b2ceee0798932a28d1f08ffc62cc5a7bd27d5d065",
        "contract_sha256": "87d7eecf49066a5d37be3fb2ec895c86c549941977d8599c05679fd825233253",
        "intake_path": "results/logs/remote/2026-09-07_mvcnet_tapr_lab10_r5-full-w1",
        "pointer_corrected_at": "2026-09-07T06:12:49.977039+00:00",
        "run_id": "2026-09-07_mvcnet_tapr_lab10_r5-full-w1",
        "run_status": "complete",
        "transaction_id": "mvcnet-tapr-tx-20260907-r5",
        "verification_record": "ai4s/programs/mvcnet/research/tapr_r4_r5_analysis/r5_verified_intake.json",
        "verified": true
      }
    }
  ],
  "retired_continuations": [
    {
      "campaign_id": "mvcnet-scva-autonomous-3r-20260903",
      "continuation_id": "mvcnet:mvcnet-scva-autonomous-3r-20260903:slot-3",
      "created_at": "2026-09-03T11:34:17.066475+00:00",
      "parent_decision": "NO_SIGNAL",
      "parent_decision_record": "ai4s/archive/programs/mvcnet/research/mvcnet-scva-cvc-s0p0-screen-lab10-v0.2_decision.yaml",
      "parent_evidence_id": "AI4S-MVCNET-mvcnet-scva-cvc-s0p0-screen-lab10-v0.2",
      "parent_round_id": "mvcnet-scva-cvc-s0p0-screen-lab10-v0.2",
      "parent_verified_intake": "2026-09-03_ai4s_mvcnet_scva_s0p0_lab10_r2-full-w1",
      "program_id": "mvcnet",
      "reason": "legacy campaign retired at v2 admission",
      "retired_at": "2026-09-05T10:41:17.496197+00:00",
      "round_slot": 3,
      "status": "PENDING_CONTRACT"
    }
  ],
  "run_control": {
    "continuation_policy_version": "evidence_to_design_v1",
    "continue_after_positive": false,
    "max_rounds": 1,
    "monitor": "blocking",
    "night_budget_hours": 36.0,
    "queue_time_policy": "exclude_resource_wait",
    "round_index": 0,
    "started_at": "2027-01-01T14:55:25.096300+00:00"
  },
  "schema_version": "mieeg-ai4s-state-v1",
  "source_recovery_history": [
    {
      "budget_admission": {
        "allowed": true,
        "blockers": [],
        "estimate_basis": "frozen_transaction_timeout",
        "estimate_note": "frozen execution timeout, separate from the qualification-derived process-hour estimate",
        "excluded": {
          "queue_hours": 0.0,
          "verified_stopped_hours": 0.0
        },
        "excluded_hours": 0.0,
        "expected_training_hours": 7.918,
        "reason": "fits remaining budget",
        "remaining_hours": 11.152,
        "shortfall_hours": 0.0,
        "spent_hours": 3.848,
        "total_hours": 15.0
      },
      "fresh_fit_task_ids": [
        "fit-K0-001-seed0-outer4",
        "fit-K0-001-seed0-outer5",
        "fit-K0-001-seed0-outer6",
        "fit-K0-001-seed0-outer7",
        "fit-K0-001-seed0-outer8",
        "fit-K0-001-seed4-outer0",
        "fit-K0-001-seed4-outer1",
        "fit-K0-001-seed4-outer2",
        "fit-K0-001-seed4-outer3",
        "fit-K0-001-seed4-outer4",
        "fit-K0-001-seed4-outer5",
        "fit-K0-001-seed4-outer6",
        "fit-K0-001-seed4-outer7",
        "fit-K0-001-seed4-outer8",
        "fit-S0-001-seed0-outer1",
        "fit-S0-001-seed0-outer2",
        "fit-S0-001-seed0-outer3",
        "fit-S0-001-seed0-outer4",
        "fit-S0-001-seed0-outer5",
        "fit-S0-001-seed0-outer6",
        "fit-S0-001-seed0-outer7",
        "fit-S0-001-seed0-outer8",
        "fit-S0-001-seed4-outer0",
        "fit-S0-001-seed4-outer1",
        "fit-S0-001-seed4-outer2",
        "fit-S0-001-seed4-outer3",
        "fit-S0-001-seed4-outer4",
        "fit-S0-001-seed4-outer5",
        "fit-S0-001-seed4-outer6",
        "fit-S0-001-seed4-outer7",
        "fit-S0-001-seed4-outer8"
      ],
      "registered_at": "2026-11-23T06:30:10.765478+00:00",
      "replacement_contract_sha256": "5203100406b966ec7c6c0b4d4eeaa8f7b306ca6d7ec0d8594230aaa82ffd9ae5",
      "replacement_run_id": "2026-11-23_mvcnet_reflectcvc_001_lab10_repair1-full-w1",
      "reused_task_ids": [
        "fit-H0-001-seed0-outer0",
        "fit-H0-001-seed0-outer1",
        "fit-H0-001-seed0-outer2",
        "fit-H0-001-seed0-outer3",
        "fit-H0-001-seed0-outer4",
        "fit-H0-001-seed0-outer5",
        "fit-H0-001-seed0-outer6",
        "fit-H0-001-seed0-outer7",
        "fit-H0-001-seed0-outer8",
        "fit-H0-001-seed4-outer0",
        "fit-H0-001-seed4-outer1",
        "fit-H0-001-seed4-outer2",
        "fit-H0-001-seed4-outer3",
        "fit-H0-001-seed4-outer4",
        "fit-H0-001-seed4-outer5",
        "fit-H0-001-seed4-outer6",
        "fit-H0-001-seed4-outer7",
        "fit-H0-001-seed4-outer8",
        "fit-K0-001-seed0-outer0",
        "fit-K0-001-seed0-outer1",
        "fit-K0-001-seed0-outer2",
        "fit-K0-001-seed0-outer3",
        "fit-S0-001-seed0-outer0"
      ],
      "scientific_status": "incomplete_no_claim",
      "source_contract_sha256": "be191c0a80f5299d49b73a6099dd695ff66ecb300603c60209f30f2ab6fa0df2",
      "source_proof": {
        "path": "ai4s/programs/mvcnet/research/cvc_reflection_axis_20261123/repair1/SOURCE_CAPTURE.json",
        "sha256": "c5e9a01a73bcf8d79103c49d32bd86715c8e4f8d90d7370288b13fbeb4643067"
      },
      "source_run_id": "2026-11-23_mvcnet_reflectcvc_001_lab10-full-w1",
      "source_status": "FAILED",
      "source_timing": {
        "contract_sha256": "be191c0a80f5299d49b73a6099dd695ff66ecb300603c60209f30f2ab6fa0df2",
        "execution_seconds": 9615.973244667053,
        "queue_seconds": 1.7761497497558594,
        "queue_time_policy": "exclude_resource_wait",
        "run_id": "2026-11-23_mvcnet_reflectcvc_001_lab10-full-w1",
        "transaction_id": "2026-11-23_mvcnet_reflectcvc_001_lab10-tx",
        "waiting_for_resources": false,
        "wall_seconds": 9617.749394416809
      }
    },
    {
      "budget_admission": {
        "allowed": true,
        "blockers": [],
        "estimate_basis": "frozen_transaction_timeout",
        "estimate_note": "frozen execution timeout, separate from the qualification-derived process-hour estimate",
        "excluded": {
          "queue_hours": 0.001,
          "verified_stopped_hours": 0.0
        },
        "excluded_hours": 0.001,
        "expected_training_hours": 8.0,
        "reason": "fits remaining budget",
        "remaining_hours": 11.957,
        "shortfall_hours": 0.0,
        "spent_hours": 12.043,
        "total_hours": 24.0
      },
      "fresh_fit_task_ids": [
        "fit-D0-001-seed0-outer7",
        "fit-D0-001-seed0-outer8",
        "fit-D0-001-seed4-outer0",
        "fit-D0-001-seed4-outer1",
        "fit-D0-001-seed4-outer2",
        "fit-D0-001-seed4-outer3",
        "fit-D0-001-seed4-outer4",
        "fit-D0-001-seed4-outer5",
        "fit-D0-001-seed4-outer6",
        "fit-D0-001-seed4-outer7",
        "fit-D0-001-seed4-outer8",
        "fit-S0-001-seed0-outer3",
        "fit-S0-001-seed0-outer4",
        "fit-S0-001-seed0-outer5",
        "fit-S0-001-seed0-outer6",
        "fit-S0-001-seed0-outer7",
        "fit-S0-001-seed0-outer8",
        "fit-S0-001-seed4-outer0",
        "fit-S0-001-seed4-outer1",
        "fit-S0-001-seed4-outer2",
        "fit-S0-001-seed4-outer3",
        "fit-S0-001-seed4-outer4",
        "fit-S0-001-seed4-outer5",
        "fit-S0-001-seed4-outer6",
        "fit-S0-001-seed4-outer7",
        "fit-S0-001-seed4-outer8"
      ],
      "registered_at": "2026-11-24T01:15:03.583553+00:00",
      "replacement_contract_sha256": "ee228aa1ed837eb1f83e88a39624283c3ec041dfba3a236297b0f95ac8da239d",
      "replacement_run_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_repair1-full-w1",
      "reused_task_ids": [
        "fit-D0-001-seed0-outer0",
        "fit-D0-001-seed0-outer1",
        "fit-D0-001-seed0-outer2",
        "fit-D0-001-seed0-outer3",
        "fit-D0-001-seed0-outer4",
        "fit-D0-001-seed0-outer5",
        "fit-D0-001-seed0-outer6",
        "fit-I0-001-seed0-outer0",
        "fit-I0-001-seed0-outer1",
        "fit-I0-001-seed0-outer2",
        "fit-I0-001-seed0-outer3",
        "fit-I0-001-seed0-outer4",
        "fit-I0-001-seed0-outer5",
        "fit-I0-001-seed0-outer6",
        "fit-I0-001-seed0-outer7",
        "fit-I0-001-seed0-outer8",
        "fit-I0-001-seed4-outer0",
        "fit-I0-001-seed4-outer1",
        "fit-I0-001-seed4-outer2",
        "fit-I0-001-seed4-outer3",
        "fit-I0-001-seed4-outer4",
        "fit-I0-001-seed4-outer5",
        "fit-I0-001-seed4-outer6",
        "fit-I0-001-seed4-outer7",
        "fit-I0-001-seed4-outer8",
        "fit-S0-001-seed0-outer0",
        "fit-S0-001-seed0-outer1",
        "fit-S0-001-seed0-outer2"
      ],
      "scientific_status": "incomplete_no_claim",
      "source_contract_sha256": "12578c24b50b29c67bd65ac860da7b591ec64c6c4bf32133b92e7dc81acc6066",
      "source_proof": {
        "path": "ai4s/programs/mvcnet/research/cvc_shared_dropout_20261123/repair1/SOURCE_CAPTURE.json",
        "sha256": "1611b5b22a958e53ffb448fe6a46f779baaf25f53ef8c971bfe9649f71d459b7"
      },
      "source_run_id": "2026-11-23_mvcnet_cvcdropout_001_lab10-full-w1",
      "source_status": "FAILED",
      "source_timing": {
        "contract_sha256": "12578c24b50b29c67bd65ac860da7b591ec64c6c4bf32133b92e7dc81acc6066",
        "execution_seconds": 13019.206773042679,
        "queue_seconds": 1.8278789520263672,
        "queue_time_policy": "exclude_resource_wait",
        "run_id": "2026-11-23_mvcnet_cvcdropout_001_lab10-full-w1",
        "transaction_id": "2026-11-23_mvcnet_cvcdropout_001_lab10-tx",
        "waiting_for_resources": false,
        "wall_seconds": 13021.034651994705
      }
    },
    {
      "budget_admission": {
        "allowed": true,
        "blockers": [],
        "estimate_basis": "frozen_transaction_timeout",
        "estimate_note": "frozen execution timeout, separate from the qualification-derived process-hour estimate",
        "excluded": {
          "queue_hours": 4.545,
          "verified_stopped_hours": 0.0
        },
        "excluded_hours": 4.545,
        "expected_training_hours": 7.0,
        "reason": "fits remaining budget",
        "remaining_hours": 11.263,
        "shortfall_hours": 0.0,
        "spent_hours": 18.737,
        "total_hours": 30.0
      },
      "fresh_fit_task_ids": [
        "fit-D0-001-seed4-outer5",
        "fit-D0-001-seed4-outer6",
        "fit-D0-001-seed4-outer7",
        "fit-D0-001-seed4-outer8",
        "fit-S0-001-seed4-outer6",
        "fit-S0-001-seed4-outer7",
        "fit-S0-001-seed4-outer8"
      ],
      "registered_at": "2026-11-24T12:29:21.058598+00:00",
      "replacement_contract_sha256": "753d12cc8df38aa780fa551c0495d9059e59802da9ebf3ca5983a38a9cb9bdde",
      "replacement_run_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_repair2-full-w1",
      "reused_task_ids": [
        "fit-D0-001-seed0-outer0",
        "fit-D0-001-seed0-outer1",
        "fit-D0-001-seed0-outer2",
        "fit-D0-001-seed0-outer3",
        "fit-D0-001-seed0-outer4",
        "fit-D0-001-seed0-outer5",
        "fit-D0-001-seed0-outer6",
        "fit-D0-001-seed0-outer7",
        "fit-D0-001-seed0-outer8",
        "fit-D0-001-seed4-outer0",
        "fit-D0-001-seed4-outer1",
        "fit-D0-001-seed4-outer2",
        "fit-D0-001-seed4-outer3",
        "fit-D0-001-seed4-outer4",
        "fit-I0-001-seed0-outer0",
        "fit-I0-001-seed0-outer1",
        "fit-I0-001-seed0-outer2",
        "fit-I0-001-seed0-outer3",
        "fit-I0-001-seed0-outer4",
        "fit-I0-001-seed0-outer5",
        "fit-I0-001-seed0-outer6",
        "fit-I0-001-seed0-outer7",
        "fit-I0-001-seed0-outer8",
        "fit-I0-001-seed4-outer0",
        "fit-I0-001-seed4-outer1",
        "fit-I0-001-seed4-outer2",
        "fit-I0-001-seed4-outer3",
        "fit-I0-001-seed4-outer4",
        "fit-I0-001-seed4-outer5",
        "fit-I0-001-seed4-outer6",
        "fit-I0-001-seed4-outer7",
        "fit-I0-001-seed4-outer8",
        "fit-S0-001-seed0-outer0",
        "fit-S0-001-seed0-outer1",
        "fit-S0-001-seed0-outer2",
        "fit-S0-001-seed0-outer3",
        "fit-S0-001-seed0-outer4",
        "fit-S0-001-seed0-outer5",
        "fit-S0-001-seed0-outer6",
        "fit-S0-001-seed0-outer7",
        "fit-S0-001-seed0-outer8",
        "fit-S0-001-seed4-outer0",
        "fit-S0-001-seed4-outer1",
        "fit-S0-001-seed4-outer2",
        "fit-S0-001-seed4-outer3",
        "fit-S0-001-seed4-outer4",
        "fit-S0-001-seed4-outer5"
      ],
      "scientific_status": "incomplete_no_claim",
      "source_contract_sha256": "ee228aa1ed837eb1f83e88a39624283c3ec041dfba3a236297b0f95ac8da239d",
      "source_proof": {
        "path": "ai4s/programs/mvcnet/research/cvc_shared_dropout_20261123/repair2/SOURCE_CAPTURE.json",
        "sha256": "4cd2f7fd32b2cd83a7912e225322d6ef139603868217fca6dfa3041f9d590949"
      },
      "source_run_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_repair1-full-w1",
      "source_status": "FAILED",
      "source_timing": {
        "contract_sha256": "ee228aa1ed837eb1f83e88a39624283c3ec041dfba3a236297b0f95ac8da239d",
        "execution_seconds": 10152.82060432434,
        "queue_seconds": 16361.61447429657,
        "queue_time_policy": "exclude_resource_wait",
        "run_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_repair1-full-w1",
        "transaction_id": "2026-11-23_mvcnet_cvcdropout_001_lab10_repair1-tx",
        "waiting_for_resources": false,
        "wall_seconds": 26514.43507862091
      }
    },
    {
      "budget_admission": {
        "allowed": true,
        "blockers": [],
        "estimate_basis": "runtime_anchor",
        "estimate_note": "registered runtime anchor planning estimate, not measured runtime",
        "excluded": {
          "queue_hours": 0.024,
          "verified_stopped_hours": 0.0
        },
        "excluded_hours": 0.024,
        "expected_training_hours": 4.125,
        "reason": "fits remaining budget",
        "remaining_hours": 44.825,
        "shortfall_hours": 0.0,
        "spent_hours": 3.175,
        "total_hours": 48.0
      },
      "budget_check": {
        "cap_seconds": 172800,
        "closeout_reserve_seconds": 3600,
        "prior_verified_queue_seconds": 583.1742627620697,
        "remaining_seconds": 161365.3798558712,
        "transaction_timeout_seconds": 157494
      },
      "deferred_fit_count": 0,
      "fresh_fit_count": 30,
      "registered_at": "2026-11-28T16:05:16.812560+00:00",
      "replacement_contract_sha256": "c026b2b36cfa0db24c65a327f11727bf5c409af3d7dc35a797a7c6005f8b7e36",
      "replacement_run_id": "2026-11-28_mvcnet_damvnet_001_lab10_repair1-full-w1",
      "reused_fit_count": 6,
      "scientific_status": "incomplete_no_claim",
      "source_contract_sha256": "5322b3c4a9a71deb3aae27fe3494d7e1c072065e55b9fb848936121b41de0102",
      "source_failure_record": {
        "failure_input_sha256": "a03c96e877aef732f3bb250c79834cddca12918cabbd3aa30774b0418e6a25f4",
        "path": "ai4s/programs/mvcnet/research/mvcnet-damvnet-001-development-v1_decision.yaml",
        "sha256": "699a392095bdf592aaaafef440f96f9135ae13964be9c883f9206c6280a2821e"
      },
      "source_ledger": {
        "path": "ai4s/programs/mvcnet/research/damvnet_001_20261128/runtime/recovery1/source_failure/transaction_status.json",
        "sha256": "4a4d7d7a855a8160363f798a062b0f936f396835d475968e1d2eeb1e007f37d7"
      },
      "source_proof": {
        "path": "ai4s/programs/mvcnet/research/damvnet_001_20261128/runtime/recovery1/SOURCE_CAPTURE.json",
        "sha256": "4ad423517b80d01cc0792d509353a0de3817ecefb037080585ea9299171833dd"
      },
      "source_run_id": "2026-11-28_mvcnet_damvnet_001_lab10-full-w1",
      "source_status": "FAILED",
      "source_timing": {
        "contract_sha256": "5322b3c4a9a71deb3aae27fe3494d7e1c072065e55b9fb848936121b41de0102",
        "execution_seconds": 7340.50480389595,
        "queue_seconds": 86.04651975631714,
        "queue_time_policy": "exclude_resource_wait",
        "run_id": "2026-11-28_mvcnet_damvnet_001_lab10-full-w1",
        "transaction_id": "2026-11-28_mvcnet_damvnet_001_lab10-tx",
        "waiting_for_resources": false,
        "wall_seconds": 7426.5513236522675
      }
    }
  ],
  "status": "WAITING_REMOTE",
  "updated_at": "2027-01-01T16:42:11.546052+00:00",
  "v3_follow_up": {
    "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-cueparts-v1_decision.yaml",
    "evidence_id": "AI4S-MVCNET-mvcnet-md5-cueparts-v1",
    "next_design": null,
    "reason": "round_limit"
  },
  "vbr_r1_repair1_recovery": {
    "authorization_ref": "ai4s/programs/mvcnet/research/vbr-r1/execution/REPAIR1_AUTHORIZATION.json",
    "authorization_sha256": "48ede83524b13817920f342fbdcfa159cce0ddbe1ff9e719c338a40b4c62bfac",
    "campaign_budget_reset": false,
    "closeout_reserve_hours": 6,
    "contract_file_sha256": "d276bcbd0ed19b3fbbe77bc6ca782e23a5396b9287301525b26fe338c8aebff7",
    "contract_sha256": "2a0238f72648bf88011df9e711165081a03b310bbbaf04da8cd91b683feaa337",
    "dispatch_started": false,
    "new_fits_started": 0,
    "replacement_round_id": "mvcnet-vbr-r1-screen-lab10-r1-repair1",
    "source_failure_receipt_sha256": "d33b7257cd38b38ae0b56da519ffbcfd0b942229a3f2b2bbdc46f359346a407b",
    "source_failure_record_sha256": "91f8368394c93fa44072910cb7aca526293a39376d104eea37e83268e7b5978e",
    "source_invalid_retained": true,
    "source_round_id": "mvcnet-vbr-r1-screen-lab10-r1",
    "source_run_id": "2026-10-24_mvcnet_vbr_r1_lab10_r1-full-w1",
    "status": "READY_FOR_RECORD_RUN_NOT_REGISTERED_NOT_DISPATCHED",
    "transaction_cap_hours": 180,
    "transaction_id": "mvcnet-vbr-r1-tx-20261024-r1-repair1"
  },
  "vbr_r1_repair2_packfix1_recovery": {
    "authorization_ref": "ai4s/programs/mvcnet/research/vbr-r1/execution/REPAIR2_PACKFIX1_AUTHORIZATION.json",
    "authorization_sha256": "752672ce5101703222a3f0114a50d6906d2b98a20dd74f0357951bf4783cb2af",
    "campaign_budget_reset": false,
    "closeout_reserve_hours": 6,
    "completed_qualification_manifest_sha256": "cf44e6ba526da9067656180f7d873760c0f454403e4feb96ac7133d7dbfae9a6",
    "contract_sha256": "43e22c0e6dae8958a4ea73d828cf2cd066bdaaae712d4933bef6efdd5c0e8b8a",
    "dispatch_started": false,
    "fresh_qualification_task_ids": [
      "qualification-P0-seed69-outer0-replica1"
    ],
    "replacement_round_id": "mvcnet-vbr-r1-screen-lab10-r1-repair2-packfix1",
    "reused_technical_task_ids": [
      "qualification-B0-seed69-outer0",
      "qualification-B0-seed69-outer0-replica1",
      "qualification-N0-seed69-outer0",
      "qualification-N0-seed69-outer0-replica1",
      "qualification-P0-seed69-outer0",
      "qualification-S0-seed69-outer0",
      "qualification-S0-seed69-outer0-replica1"
    ],
    "science_fits_started": 0,
    "source_failure_record_sha256": "0e35b965f9d2d2b678ac8d54796ea6a60d81f31b522a6f95010e162cfe42c4b1",
    "source_invalid_retained": true,
    "source_round_id": "mvcnet-vbr-r1-screen-lab10-r1-repair1",
    "source_run_id": "2026-10-24_mvcnet_vbr_r1_lab10_r1_repair1-full-w1",
    "status": "READY_FOR_RECORD_RUN_NOT_DISPATCHED",
    "transaction_cap_hours": 170,
    "transaction_id": "mvcnet-vbr-r1-tx-20261025-r1-repair2-packfix1"
  },
  "vbr_r1_repair3_packfix2_recovery": {
    "authorization_ref": "ai4s/programs/mvcnet/research/vbr-r1/execution/repair3/AUTHORIZATION_PACKFIX2.json",
    "authorization_sha256": "d723cb60e21d810dabc9155b20909640f372ae518ffd1ad11adb0e812b389b1e",
    "campaign_budget_reset": false,
    "closeout_reserve_hours": 6,
    "contract_sha256": "57dfc4bd89fc84bad17a024df6ec1a313e7ac468e401443884209e56fb33ffdf",
    "cumulative_budget_hours": 275,
    "dispatch_started": false,
    "qualification_task_ids": [
      "qualification-B0-seed69-outer0",
      "qualification-B0-seed69-outer0-replica1",
      "qualification-S0-seed69-outer0",
      "qualification-S0-seed69-outer0-replica1",
      "qualification-N0-seed69-outer0",
      "qualification-N0-seed69-outer0-replica1",
      "qualification-P0-seed69-outer0",
      "qualification-P0-seed69-outer0-replica1"
    ],
    "qualification_verification_sha256": "6a7ffd4b42868dd5fe4f25f0a031b8e834cb66ded052a696559bb30bb7d54df4",
    "replacement_round_id": "mvcnet-vbr-r1-screen-lab10-r1-repair3",
    "science_cap_hours": 238,
    "science_fits_started": 0,
    "source_failure_record_sha256": "18ff60487d354d1d03fc036937cc71917b91c25e4416491cbd7e551da41209ba",
    "source_invalid_retained": true,
    "source_round_id": "mvcnet-vbr-r1-screen-lab10-r1-repair2-packfix1",
    "source_run_id": "2026-10-25_mvcnet_vbr_r1_lab10_r1_repair2_packfix1-full-w1",
    "status": "READY_FOR_RECORD_RUN_NOT_DISPATCHED",
    "transaction_cap_hours": 237.25,
    "transaction_id": "mvcnet-vbr-r1-tx-20261028-r1-repair3-packfix2"
  },
  "withdrawn_rounds": [
    {
      "bundle_id": "2026-08-31_ai4s_mvcnet_r02_seed78_b0p1_bundle_r1",
      "decision": "WITHDRAWN_BY_USER_NO_SCIENTIFIC_INTERPRETATION",
      "executor_id": "ccmu_lab",
      "intake_status": "intentionally_not_fetched_or_intaked",
      "reason": "user_ended_current_round_and_selected_lab10_for_next_round",
      "recorded_at": "2026-08-31",
      "remote_check_run_id": "2026-08-31_ai4s_mvcnet_r02_seed78_b0p1-check",
      "remote_check_status": "complete",
      "round_id": "mvcnet-r02-vcn-p1-independent-seed-confirmation-v0.1",
      "run_prefix": "2026-08-31_ai4s_mvcnet_r02_seed78_b0p1"
    }
  ],
  "xsn_r1_closeout": {
    "decision": "NO_SIGNAL",
    "evidence_id": "AI4S-MVCNET-mvcnet-xsn-r1-screen-lab10-r1-budget480",
    "final_cost": {
      "path": "ai4s/programs/mvcnet/research/xsn-r1/execution/budget480/analysis_20261104/FINAL_COST.json",
      "sha256": "8ee531f98eccc7f46d5d7edea9bb7a861163e726057a6e01d294fb4b29cf2cf0"
    },
    "new_training_authorized": false,
    "precise_closure": {
      "path": "ai4s/programs/mvcnet/research/xsn-r1/execution/budget480/analysis_20261104/PRECISE_CLOSURE.json",
      "sha256": "12220f30e8a993c7c3748c9bb8940235628e26f2473ba316c5b604a0f4355c6d"
    },
    "report": {
      "path": "ai4s/programs/mvcnet/research/xsn-r1/execution/budget480/analysis_20261104/REPORT.md",
      "sha256": "c3a9f81f7f6bd436483fc48904b249669dc3d6fa78ef79ac5953b88132898a7a"
    }
  }
}

```
