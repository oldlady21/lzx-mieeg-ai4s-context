# State 阅读分段 64

完整脱敏文件：`ai4s/programs/mvcnet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`093ed5a398310d9e5becd942186041c51e388fb87d426b0459019f9b9c783d1f`。UTF-8 字节范围：[31500000, 32000000) / 32954666。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
3
                  ]
                },
                "Var": {
                  "accuracy_pp": 71.13839285714286,
                  "kappa": 0.42276785714285714,
                  "macro_f1": 0.6872746707159754,
                  "nll": 0.7204888302794034,
                  "parameters": 6274,
                  "recall": [
                    0.6874999999999998,
                    0.7352678571428573
                  ]
                }
              },
              "support": false
            },
            "BNCI2014004": {
              "candidate_reference": {
                "by_person_pp": [
                  0.2777777777777778,
                  -0.2941176470588235,
                  0.20833333333333326,
                  5.337837837837838,
                  1.6891891891891893,
                  0.763888888888889,
                  1.4583333333333333,
                  -0.39473684210526316,
                  0.6944444444444444
                ],
                "by_seed_pp": [
                  1.7587724463369456,
                  0.4058831793609916
                ],
                "fixed_trial_seed": 1060,
                "harmed": 0,
                "left": "DirVar",
                "lost_trial_seed": 917,
                "mean_pp": 1.0823278128489688,
                "person_seed_pp": [
                  [
                    -0.4166666666666667,
                    0.9722222222222222
                  ],
                  [
                    1.1764705882352942,
                    -1.7647058823529411
                  ],
                  [
                    2.7777777777777777,
                    -2.361111111111111
                  ],
                  [
                    7.837837837837838,
                    2.8378378378378377
                  ],
                  [
                    2.5675675675675675,
                    0.8108108108108109
                  ],
                  [
                    -0.6944444444444444,
                    2.2222222222222223
                  ],
                  [
                    0.9722222222222222,
                    1.9444444444444444
                  ],
                  [
                    1.0526315789473684,
                    -1.8421052631578947
                  ],
                  [
                    0.5555555555555556,
                    0.8333333333333334
                  ]
                ],
                "right": "Signed",
                "risk_pass": true,
                "severe": 0,
                "wins": 7
              },
              "controls": {
                "Var": {
                  "candidate_control": {
                    "by_person_pp": [
                      2.013888888888889,
                      6.25,
                      3.6805555555555554,
                      -1.4189189189189189,
                      0.20270270270270271,
                      1.7361111111111112,
                      3.0555555555555554,
                      5.855263157894736,
                      0.34722222222222215
                    ],
                    "by_seed_pp": [
                      3.0371096070270474,
                      1.790086009642253
                    ],
                    "fixed_trial_seed": 1209,
                    "harmed": 0,
                    "left": "DirVar",
                    "lost_trial_seed": 897,
                    "mean_pp": 2.41359780833465,
                    "person_seed_pp": [
                      [
                        0.6944444444444444,
                        3.3333333333333335
                      ],
                      [
                        7.794117647058823,
                        4.705882352941177
                      ],
                      [
                        4.305555555555555,
                        3.0555555555555554
                      ],
                      [
                        -0.40540540540540543,
                        -2.4324324324324325
                      ],
                      [
                        -0.13513513513513514,
                        0.5405405405405406
                      ],
                      [
                        3.888888888888889,
                        -0.4166666666666667
                      ],
                      [
                        3.611111111111111,
                        2.5
                      ],
                      [
                        6.052631578947368,
                        5.657894736842105
                      ],
                      [
                        1.5277777777777777,
                        -0.8333333333333334
                      ]
                    ],
                    "right": "Var",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 8
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -1.7361111111111112,
                      -6.544117647058823,
                      -3.4722222222222223,
                      6.756756756756757,
                      1.4864864864864864,
                      -0.9722222222222221,
                      -1.5972222222222223,
                      -6.25,
                      0.34722222222222227
                    ],
                    "by_seed_pp": [
                      -1.2783371606901017,
                      -1.3842028302812617
                    ],
                    "fixed_trial_seed": 1342,
                    "harmed": 2,
                    "left": "Var",
                    "lost_trial_seed": 1511,
                    "mean_pp": -1.331269995485682,
                    "person_seed_pp": [
                      [
                        -1.1111111111111112,
                        -2.361111111111111
                      ],
                      [
                        -6.617647058823529,
                        -6.470588235294118
                      ],
                      [
                        -1.5277777777777777,
                        -5.416666666666667
                      ],
                      [
                        8.243243243243244,
                        5.27027027027027
                      ],
                      [
                        2.7027027027027026,
                        0.2702702702702703
                      ],
                      [
                        -4.583333333333333,
                        2.638888888888889
                      ],
                      [
                        -2.638888888888889,
                        -0.5555555555555556
                      ],
                      [
                        -5.0,
                        -7.5
                      ],
                      [
                        -0.9722222222222222,
                        1.6666666666666667
                      ]
                    ],
                    "right": "Signed",
                    "risk_pass": false,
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
                  "DirVar": {
                    "selected": {
                      "gradient_l2": 13.63084864616394,
                      "train_acc": 0.7554655249832766,
                      "train_loss": 2.000200930119075,
                      "val_acc": 0.7608653299392063,
                      "val_ce_original": 0.5131529916302967
                    },
                    "selected_epoch_median": 79.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 20.961378950542876,
                        "train_acc": 0.7043493762379784,
                        "train_loss": 2.2751773768438364,
                        "val_acc": 0.7213207877327404,
                        "val_ce_original": 0.553075628995392
                      },
                      "11-20": {
                        "gradient_l2": 16.099653270509506,
                        "train_acc": 0.7389438218214083,
                        "train_loss": 2.09810107770785,
                        "val_acc": 0.7389254464447506,
                        "val_ce_original": 0.5292546685346927
                      },
                      "21-30": {
                        "gradient_l2": 15.185845642619663,
                        "train_acc": 0.7462584916847297,
                        "train_loss": 2.0584025238421835,
                        "val_acc": 0.7383631838687124,
                        "val_ce_original": 0.5276913938079274
                      },
                      "81-90": {
                        "gradient_l2": 12.72232490380605,
                        "train_acc": 0.7585545708635235,
                        "train_loss": 1.9829885207698739,
                        "val_acc": 0.7437270385471461,
                        "val_ce_original": 0.5233773021253771
                      },
                      "91-100": {
                        "gradient_l2": 13.124447178840636,
                        "train_acc": 0.7594311310939397,
                        "train_loss": 1.9752509955532878,
                        "val_acc": 0.7413328220578671,
                        "val_ce_original": 0.5250783948609006
                      }
                    }
                  },
                  "Signed": {
                    "selected": {
                      "gradient_l2": 11.638865152994791,
                      "train_acc": 0.755201497663262,
                      "train_loss": 2.0358147414534424,
                      "val_acc": 0.7509508850118066,
                      "val_ce_original": 0.5414133489693506
                    },
                    "selected_epoch_median": 84.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 17.083036544587877,
                        "train_acc": 0.693767794964137,
                        "train_loss": 2.335323506292052,
                        "val_acc": 0.6903116634513444,
                        "val_ce_original": 0.5933928491723196
                      },
                      "11-20": {
                        "gradient_l2": 14.570890029271444,
                        "train_acc": 0.7307664307260233,
                        "train_loss": 2.1655445504433994,
                        "val_acc": 0.7181234706832575,
                        "val_ce_original": 0.5638413914951936
                      },
                      "21-30": {
                        "gradient_l2": 13.76214705573188,
                        "train_acc": 0.7407182487116426,
                        "train_loss": 2.1183259284508407,
                        "val_acc": 0.7241487438553654,
                        "val_ce_original": 0.5594728085139187
                      },
                      "81-90": {
                        "gradient_l2": 11.741094795862834,
                        "train_acc": 0.7588253183033221,
                        "train_loss": 2.0235213016935223,
                        "val_acc": 0.7377434383608358,
                        "val_ce_original": 0.548362266909164
                      },
                      "91-100": {
                        "gradient_l2": 11.404976969295078,
                        "train_acc": 0.7599950946716346,
                        "train_loss": 2.013999933533089,
                        "val_acc": 0.7390253622377414,
                        "val_ce_original": 0.5470559865410564
                      }
                    }
                  },
                  "Var": {
                    "selected": {
                      "gradient_l2": 12.532626522911919,
                      "train_acc": 0.7361679998792561,
                      "train_loss": 2.1085665436055523,
                      "val_acc": 0.7511892261336187,
                      "val_ce_original": 0.5299068741969972
                    },
                    "selected_epoch_median": 67.0,
                    "spikes": {
                      "fit-Var-BNCI2014004-seed1-outer6": {
                        "train_loss": [],
                        "val_ce_original": [
                          87
                        ]
                      },
                      "fit-Var-BNCI2014004-seed1-outer8": {
                        "train_loss": [],
                        "val_ce_original": [
                          29
                        ]
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 20.30736507839627,
                        "train_acc": 0.695778872011925,
                        "train_loss": 2.3147904545482034,
                        "val_acc": 0.7151795928613799,
                        "val_ce_original": 0.5626031257836676
                      },
                      "11-20": {
                        "gradient_l2": 15.395459090338814,
                        "train_acc": 0.7226922057541605,
                        "train_loss": 2.1884151199799486,
                        "val_acc": 0.7300446892594753,
                        "val_ce_original": 0.54439609862133
                      },
                      "21-30": {
                        "gradient_l2": 14.828673760096232,
                        "train_acc": 0.7286956342699528,
                        "train_loss": 2.1574621667463316,
                        "val_acc": 0.7284720611036126,
                        "val_ce_original": 0.5538660113303363
                      },
                      "81-90": {
                        "gradient_l2": 12.28827047083113,
                        "train_acc": 0.7407890230006225,
                        "train_loss": 2.0909885855085117,
                        "val_acc": 0.7037966984054783,
                        "val_ce_original": 0.6013640866280231
                      },
                      "91-100": {
                        "gradient_l2": 12.859783336851331,
                        "train_acc": 0.7410218470117228,
                        "train_loss": 2.0855359889078002,
                        "val_acc": 0.7031412197231833,
                        "val_ce_original": 0.6108625383247621
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": 13.598774885145483,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "DirVar": {
                  "accuracy_pp": 72.1967297534893,
                  "kappa": 0.44393459506978594,
                  "macro_f1": 0.7190969338519646,
                  "nll": 0.5565688886595272,
                  "parameters": 5642,
                  "recall": [
                    0.6901870136390261,
                    0.7537475814307599
                  ]
                },
                "Signed": {
                  "accuracy_pp": 71.11440194064033,
                  "kappa": 0.4222880388128066,
                  "macro_f1": 0.7076942772225355,
                  "nll": 0.6193917245814133,
                  "parameters": 6530,
                  "recall": [
                    0.7043935576443316,
                    0.717894481168475
                  ]
                },
                "Var": {
                  "accuracy_pp": 69.78313194515465,
                  "kappa": 0.395662638903093,
                  "macro_f1": 0.6912908341238444,
                  "nll": 0.5850213419458047,
                  "parameters": 5506,
                  "recall": [
                    0.6591346506465185,
                    0.7365279882565745
                  ]
                }
              },
              "support": true
            },
            "Zhou2016": {
              "candidate_reference": {
                "by_person_pp": [
                  9.663865546218489,
                  5.0,
                  19.0,
                  11.666666666666666
                ],
                "by_seed_pp": [
                  13.611344537815127,
                  9.053921568627452
                ],
                "fixed_trial_seed": 184,
                "harmed": 0,
                "left": "DirVar",
                "lost_trial_seed": 92,
                "mean_pp": 11.332633053221288,
                "person_seed_pp": [
                  [
                    13.445378151260504,
                    5.882352941176471
                  ],
                  [
                    5.0,
                    5.0
                  ],
                  [
                    16.0,
                    22.0
                  ],
                  [
                    20.0,
                    3.3333333333333335
                  ]
                ],
                "right": "Signed",
                "risk_pass": true,
                "severe": 0,
                "wins": 4
              },
              "controls": {
                "Var": {
                  "candidate_control": {
                    "by_person_pp": [
                      -2.100840336134454,
                      -1.0,
                      2.0,
                      0.0
                    ],
                    "by_seed_pp": [
                      0.2378618113912232,
                      -0.78828197945845
                    ],
                    "fixed_trial_seed": 32,
                    "harmed": 0,
                    "left": "DirVar",
                    "lost_trial_seed": 35,
                    "mean_pp": -0.27521008403361347,
                    "person_seed_pp": [
                      [
                        0.8403361344537815,
                        -5.042016806722689
                      ],
                      [
                        2.0,
                        -4.0
                      ],
                      [
                        -3.0,
                        7.0
                      ],
                      [
                        1.1111111111111112,
                        -1.1111111111111112
                      ]
                    ],
                    "right": "Var",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 1
                  },
                  "control_reference": {
                    "by_person_pp": [
                      11.764705882352942,
                      6.0,
                      17.0,
                      11.666666666666668
                    ],
                    "by_seed_pp": [
                      13.373482726423902,
                      9.842203548085902
                    ],
                    "fixed_trial_seed": 196,
                    "harmed": 0,
                    "left": "Var",
                    "lost_trial_seed": 101,
                    "mean_pp": 11.607843137254903,
                    "person_seed_pp": [
                      [
                        12.605042016806722,
                        10.92436974789916
                      ],
                      [
                        3.0,
                        9.0
                      ],
                      [
                        19.0,
                        15.0
                      ],
                      [
                        18.88888888888889,
                        4.444444444444445
                      ]
                    ],
                    "right": "Signed",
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
                  "DirVar": {
                    "selected": {
                      "gradient_l2": 9.267110466957092,
                      "train_acc": 0.9939251922324144,
                      "train_loss": 0.15659942920319736,
                      "val_acc": 0.9188725319799778,
                      "val_ce_original": 0.2504806015640497
                    },
                    "selected_epoch_median": 56.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 22.73069033622742,
                        "train_acc": 0.8155986698392885,
                        "train_loss": 1.6288815362378954,
                        "val_acc": 0.5381999965239155,
                        "val_ce_original": 2.5277052342891695
                      },
                      "11-20": {
                        "gradient_l2": 16.52887077331543,
                        "train_acc": 0.96327486805835,
                        "train_loss": 0.5631621683947742,
                        "val_acc": 0.7888895647942158,
                        "val_ce_original": 0.5193436712026596
                      },
                      "21-30": {
                        "gradient_l2": 13.989625883102416,
                        "train_acc": 0.9832580323243356,
                        "train_loss": 0.31083375921007245,
                        "val_acc": 0.87180830262792,
                        "val_ce_original": 0.2922712590545416
                      },
                      "81-90": {
                        "gradient_l2": 8.527392280101775,
                        "train_acc": 0.9962897356171283,
                        "train_loss": 0.07934887553565205,
                        "val_acc": 0.8745213866101224,
                        "val_ce_original": 0.29432898461818696
                      },
                      "91-100": {
                        "gradient_l2": 9.650238910317421,
                        "train_acc": 0.9952876351922872,
                        "train_loss": 0.08825042483804282,
                        "val_acc": 0.8609342411707452,
                        "val_ce_original": 0.3086757363751531
                      }
                    }
                  },
                  "Signed": {
                    "selected": {
                      "gradient_l2": 19.225767254829407,
                      "train_acc": 0.9817746100604139,
                      "train_loss": 0.32308016950264573,
                      "val_acc": 0.7720514112903225,
                      "val_ce_original": 0.7120498716831207
                    },
                    "selected_epoch_median": 82.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 16.9431095123291,
                        "train_acc": 0.721537920050751,
                        "train_loss": 2.145801120623946,
                        "val_acc": 0.5712484357619578,
                        "val_ce_original": 0.6852902211248875
                      },
                      "11-20": {
                        "gradient_l2": 19.707030737400054,
                        "train_acc": 0.8814971621937899,
                        "train_loss": 1.3246374493464828,
                        "val_acc": 0.6339339717741935,
                        "val_ce_original": 0.6468144983053208
                      },
                      "21-30": {
                        "gradient_l2": 21.758402609825133,
                        "train_acc": 0.9344403839994745,
                        "train_loss": 0.8953086424618959,
                        "val_acc": 0.668187526070634,
                        "val_ce_original": 0.6524816874414683
                      },
                      "81-90": {
                        "gradient_l2": 13.581782460212708,
                        "train_acc": 0.9884410218086956,
                        "train_loss": 0.24047083060722801,
                        "val_acc": 0.727336363320356,
                        "val_ce_original": 0.7641362361609936
                      },
                      "91-100": {
                        "gradient_l2": 12.97309347987175,
                        "train_acc": 0.9872155264800322,
                        "train_loss": 0.2229897735174745,
                        "val_acc": 0.726362842394327,
                        "val_ce_original": 0.7633148387074471
                      }
                    }
                  },
                  "Var": {
                    "selected": {
                      "gradient_l2": 8.722388684749603,
                      "train_acc": 0.9909195419407468,
                      "train_loss": 0.18161567253991961,
                      "val_acc": 0.93279642310901,
                      "val_ce_original": 0.23478256352245808
                    },
                    "selected_epoch_median": 48.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 22.457522463798526,
                        "train_acc": 0.8106983583256002,
                        "train_loss": 1.6484105801209807,
                        "val_acc": 0.5381002763487208,
                        "val_ce_original": 2.571085815131664
                      },
                      "11-20": {
                        "gradient_l2": 16.304882097244263,
                        "train_acc": 0.961357525943506,
                        "train_loss": 0.5817049817647784,
                        "val_acc": 0.7815193965517241,
                        "val_ce_original": 0.5456852270290256
                      },
                      "21-30": {
                        "gradient_l2": 13.800453007221222,
                        "train_acc": 0.9829903201159006,
                        "train_loss": 0.3247267134487629,
                        "val_acc": 0.873923282814238,
                        "val_ce_original": 0.27853996977210044
                      },
                      "81-90": {
                        "gradient_l2": 8.959977269172668,
                        "train_acc": 0.995620050477262,
                        "train_loss": 0.08475677499081939,
                        "val_acc": 0.8807405363598443,
                        "val_ce_original": 0.29732123408466576
                      },
                      "91-100": {
                        "gradient_l2": 9.991459995508194,
                        "train_acc": 0.9954881866714297,
                        "train_loss": 0.09306246711639687,
                        "val_acc": 0.8755787680756396,
                        "val_ce_original": 0.3020373944193125
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": 12.275366325684269,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "DirVar": {
                  "accuracy_pp": 76.8797852474323,
                  "kappa": 0.5376178666377995,
                  "macro_f1": 0.7584191794290818,
                  "nll": 0.6470852182586326,
                  "parameters": 6346,
                  "recall": [
                    0.6518055555555555,
                    0.8858521657250471
                  ]
                },
                "Signed": {
                  "accuracy_pp": 65.54715219421102,
                  "kappa": 0.3106172757968715,
                  "macro_f1": 0.6484008609414602,
                  "nll": 1.1213841354491907,
                  "parameters": 7234,
                  "recall": [
                    0.6640277777777778,
                    0.6464265536723164
                  ]
                },
                "Var": {
                  "accuracy_pp": 77.15499533146593,
                  "kappa": 0.5431687556922451,
                  "macro_f1": 0.7620118777977987,
                  "nll": 0.621420239174275,
                  "parameters": 6210,
                  "recall": [
                    0.6391666666666667,
                    0.9041195856873824
                  ]
                }
              },
              "support": false
            }
          },
          "disposition": "INSPECT_PREDICTION_ALERT",
          "equal_dataset_delta_pp": 1.8942494757768236,
          "fit_count": 216,
          "fit_seal_sha256": "6f1dbaf55d4cbb1e5c46dbfe80c682be271ea241f97ecd661e867d85a1566957",
          "hosts_sha256": "12dbf1eacebd6b348e753c8a8180c1a802207791cf34abeeb4fcf7272fa7d90e",
          "intake_proof": {
            "analysis_receipt_sha256": "1023c58f150657f03bbcafcf320f03efd19a0caeaa3a7ba44c4d44ef355c2002",
            "artifact_manifest_sha256": "a7b2f374627834f5d7459dd451c6277223c8e7665dc495b1397982578397fc3c",
            "contract_sha256": "de52134b4e2cee0e037895ae86439a7d9ddc64dfc3d4c5ed73a71d0d65f12890",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-26_mvcnet_dirvar_lab10-full-w1",
            "transaction_id": "2026-12-26_mvcnet_dirvar_lab10-tx",
            "transfer_bytes": 54003417,
            "verified": true
          },
          "outcome": "REVIEW",
          "round_id": "mvcnet-md5-dirvar-v1",
          "run_id": "2026-12-26_mvcnet_dirvar_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "DirVar",
              "outer": 6,
              "primary_acc_ties": 99,
              "primary_ce_tiebreaks": 5,
              "primary_epoch": 26,
              "seed": 0,
              "source_only_shadow_epoch": 5,
              "task_id": "fit-DirVar-BNCI2014001-seed0-outer6"
            },
            {
              "arm": "DirVar",
              "outer": 13,
              "primary_acc_ties": 2,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 79,
              "seed": 0,
              "source_only_shadow_epoch": 57,
              "task_id": "fit-DirVar-BNCI2014002-seed0-outer13"
            },
            {
              "arm": "Var",
              "outer": 2,
              "primary_acc_ties": 4,
              "primary_ce_tiebreaks": 4,
              "primary_epoch": 81,
              "seed": 0,
              "source_only_shadow_epoch": 58,
              "task_id": "fit-Var-BNCI2014004-seed0-outer2"
            },
            {
              "arm": "Signed",
              "outer": 3,
              "primary_acc_ties": 3,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 43,
              "seed": 0,
              "source_only_shadow_epoch": 99,
              "task_id": "fit-Signed-BNCI2014004-seed0-outer3"
            }
          ],
          "supporting_datasets": 1,
          "transaction_id": "2026-12-26_mvcnet_dirvar_lab10-tx"
        },
        "next_training_authorized": false,
        "prediction_review_status": "REVIEW",
        "reason": "INSPECT_PREDICTION_ALERT",
        "review_artifacts_sha256": {
          "FROZEN_ANALYSIS.json": "3b0344e8b18ea7dc794a61f697bf5e4c0b9f2797870f407fab2eb878e563a481",
          "REVIEW.json": "38fe5473763d93958209a339bb7a9457c1d94f45bade1976d1439f856a8ed053",
          "REVIEW_PLAN.md": "d4bade7fcc88b95beeba064b2666c57d12c5fdd73b14c614d63365d30b84a40a",
          "diagnostics/INTEGER_AUDIT.json": "28faffea230a6ff429d3a38754ec2440c0d2cdd170ca70da8efe91c685ce2242",
          "diagnostics/VERIFY.json": "642f1d6570af24e5db6893f226d9cc1e8bcba749491619038c93eaa1eb428190",
          "recovery/VERIFIED_HISTORY.json": "22a02a598f95182281cefbcab82cd8d844151d81b41aaa47e37de1dbde630344",
          "review.py": "d70beabbf15c9c41c9043608e01c503936b0ee5e2694f71b53c36f55c9210793"
        },
        "review_record": "ai4s/programs/mvcnet/research/v5_20261226/r1/REVIEW.json",
        "round_id": "mvcnet-md5-dirvar-v1",
        "run_action": "STOP",
        "scientific_release": "REVIEW"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-dirvar-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-dirvar-v1",
      "round_id": "mvcnet-md5-dirvar-v1",
      "run": {
        "bundle_id": "2026-12-26_mvcnet_dirvar_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 14.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 444,
        "recorded_at": "2026-12-25T22:14:56.276068+00:00",
        "round_id": "mvcnet-md5-dirvar-v1",
        "run_prefix": "2026-12-26_mvcnet_dirvar_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-25T22:18:04.312138+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-26_mvcnet_dirvar_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-25T22:18:50.959032+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-26_mvcnet_dirvar_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-25T22:19:54.835760+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-26_mvcnet_dirvar_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "de52134b4e2cee0e037895ae86439a7d9ddc64dfc3d4c5ed73a71d0d65f12890",
                "execution_seconds": 52.22751069068909,
                "queue_seconds": 6.500554084777832,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-26_mvcnet_dirvar_lab10-full-w1",
                "transaction_id": "2026-12-26_mvcnet_dirvar_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 58.72806477546692
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-25T22:52:04.585885+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-26_mvcnet_dirvar_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "de52134b4e2cee0e037895ae86439a7d9ddc64dfc3d4c5ed73a71d0d65f12890",
                "execution_seconds": 1975.3375067710876,
                "queue_seconds": 13.178357362747192,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-26_mvcnet_dirvar_lab10-full-w1",
                "transaction_id": "2026-12-26_mvcnet_dirvar_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1988.5158641338348
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-25T23:00:40.223790+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-26_mvcnet_dirvar_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "de52134b4e2cee0e037895ae86439a7d9ddc64dfc3d4c5ed73a71d0d65f12890",
                "execution_seconds": 2490.9726366996765,
                "queue_seconds": 13.178357362747192,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-26_mvcnet_dirvar_lab10-full-w1",
                "transaction_id": "2026-12-26_mvcnet_dirvar_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2504.1509940624237
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-25T23:22:05.360931+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-26_mvcnet_dirvar_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "de52134b4e2cee0e037895ae86439a7d9ddc64dfc3d4c5ed73a71d0d65f12890",
                "execution_seconds": 3776.1682980060577,
                "queue_seconds": 13.178357362747192,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-26_mvcnet_dirvar_lab10-full-w1",
                "transaction_id": "2026-12-26_mvcnet_dirvar_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3789.346655368805
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-25T23:39:59.039097+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-26_mvcnet_dirvar_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "de52134b4e2cee0e037895ae86439a7d9ddc64dfc3d4c5ed73a71d0d65f12890",
                "execution_seconds": 4849.868577241898,
                "queue_seconds": 13.178357362747192,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-26_mvcnet_dirvar_lab10-full-w1",
                "transaction_id": "2026-12-26_mvcnet_dirvar_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4863.046934604645
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-25T23:59:39.575260+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-26_mvcnet_dirvar_lab10-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "de52134b4e2cee0e037895ae86439a7d9ddc64dfc3d4c5ed73a71d0d65f12890",
                "execution_seconds": 5977.434347867966,
                "queue_seconds": 13.178357362747192,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-26_mvcnet_dirvar_lab10-full-w1",
                "transaction_id": "2026-12-26_mvcnet_dirvar_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 5990.612705230713
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-26T04:38:26.450606+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-26_mvcnet_dirvar_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "de52134b4e2cee0e037895ae86439a7d9ddc64dfc3d4c5ed73a71d0d65f12890",
                "execution_seconds": 22731.385169506073,
                "queue_seconds": 38.16503190994263,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-26_mvcnet_dirvar_lab10-full-w1",
                "transaction_id": "2026-12-26_mvcnet_dirvar_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 22769.550201416016
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-26T04:51:09.629028+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "science",
              "run_id": "2026-12-26_mvcnet_dirvar_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "de52134b4e2cee0e037895ae86439a7d9ddc64dfc3d4c5ed73a71d0d65f12890",
                "execution_seconds": 23043.41636657715,
                "queue_seconds": 489.305739402771,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-26_mvcnet_dirvar_lab10-full-w1",
                "transaction_id": "2026-12-26_mvcnet_dirvar_lab10-tx",
                "waiting_for_resources": true,
                "wall_seconds": 23532.72210597992
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-26T05:08:39.827978+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "science",
              "run_id": "2026-12-26_mvcnet_dirvar_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "de52134b4e2cee0e037895ae86439a7d9ddc64dfc3d4c5ed73a71d0d65f12890",
                "execution_seconds": 24050.130538225174,
                "queue_seconds": 532.8398337364197,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-26_mvcnet_dirvar_lab10-full-w1",
                "transaction_id": "2026-12-26_mvcnet_dirvar_lab10-tx",
                "waiting_for_resources": true,
                "wall_seconds": 24582.970371961594
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-26T05:21:31.509903+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-26_mvcnet_dirvar_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "de52134b4e2cee0e037895ae86439a7d9ddc64dfc3d4c5ed73a71d0d65f12890",
                "execution_seconds": 24819.425536632538,
                "queue_seconds": 535.2577209472656,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-26_mvcnet_dirvar_lab10-full-w1",
                "transaction_id": "2026-12-26_mvcnet_dirvar_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 25354.683257579803
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-26T05:39:01.617683+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-26_mvcnet_dirvar_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "de52134b4e2cee0e037895ae86439a7d9ddc64dfc3d4c5ed73a71d0d65f12890",
                "execution_seconds": 25869.57566332817,
                "queue_seconds": 535.2577209472656,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-26_mvcnet_dirvar_lab10-full-w1",
                "transaction_id": "2026-12-26_mvcnet_dirvar_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 26404.833384275436
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-26T05:48:33.264110+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-26_mvcnet_dirvar_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "de52134b4e2cee0e037895ae86439a7d9ddc64dfc3d4c5ed73a71d0d65f12890",
                "execution_seconds": 26441.217513799667,
                "queue_seconds": 535.2577209472656,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-26_mvcnet_dirvar_lab10-full-w1",
                "transaction_id": "2026-12-26_mvcnet_dirvar_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 26976.475234746933
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-26T05:55:21.923211+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-26_mvcnet_dirvar_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "de52134b4e2cee0e037895ae86439a7d9ddc64dfc3d4c5ed73a71d0d65f12890",
                "execution_seconds": 26735.549136400223,
                "queue_seconds": 535.2577209472656,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-26_mvcnet_dirvar_lab10-full-w1",
                "transaction_id": "2026-12-26_mvcnet_dirvar_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 27270.80685734749
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-26T06:09:27.709004+00:00",
            "result": {
              "analysis_receipt_sha256": "1023c58f150657f03bbcafcf320f03efd19a0caeaa3a7ba44c4d44ef355c2002",
              "artifact_manifest_sha256": "a7b2f374627834f5d7459dd451c6277223c8e7665dc495b1397982578397fc3c",
              "contract_sha256": "de52134b4e2cee0e037895ae86439a7d9ddc64dfc3d4c5ed73a71d0d65f12890",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-26_mvcnet_dirvar_lab10-full-w1",
              "transaction_id": "2026-12-26_mvcnet_dirvar_lab10-tx",
              "transfer_bytes": 54003417,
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
        "mvcnet_multidataset_v5_analysis": {
          "check_count": 216,
          "contract_sha256": "082ebdb2c69ff0ee4f028c155c894a23dd08d6a7efe6055752177c3b847249de",
          "datasets": {
            "BNCI2014001": {
              "candidate_reference": {
                "by_person_pp": [
                  2.517361111111111,
                  -3.9930555555555554,
                  -1.215277777777778,
                  0.7812500000000001,
                  -9.98263888888889,
                  -5.555555555555556,
                  -0.17361111111111116,
                  1.7361111111111112,
                  1.388888888888889
                ],
                "by_seed_pp": [
                  -2.9320987654321,
                  -0.28935185185185186
                ],
                "fixed_trial_seed": 889,
                "harmed": 2,
                "left": "Basis",
                "lost_trial_seed": 1056,
                "mean_pp": -1.6107253086419755,
                "person_seed_pp": [
                  [
                    1.0416666666666667,
                    3.9930555555555554
                  ],
                  [
                    -3.298611111111111,
                    -4.6875
                  ],
                  [
                    -2.0833333333333335,
                    -0.3472222222222222
                  ],
                  [
                    -0.6944444444444444,
                    2.2569444444444446
                  ],
                  [
                    -10.76388888888889,
                    -9.20138888888889
                  ],
                  [
                    -9.027777777777779,
                    -2.0833333333333335
                  ],
                  [
                    -1.0416666666666667,
                    0.6944444444444444
                  ],
                  [
                    2.4305555555555554,
                    1.0416666666666667
                  ],
                  [
                    -2.951388888888889,
                    5.729166666666667
                  ]
                ],
                "right": "Signed",
                "risk_pass": false,
                "severe": 0,
                "wins": 4
              },
              "controls": {
                "Free": {
                  "candidate_control": {
                    "by_person_pp": [
                      0.3472222222222222,
                      -3.90625,
                      -0.1736111111111111,
                      -2.2569444444444446,
                      5.46875,
                      -3.559027777777778,
                      0.78125,
                      2.34375,
                      0.2604166666666667
                    ],
                    "by_seed_pp": [
                      -0.25077160493827166,
                      0.0964506172839507
                    ],
                    "fixed_trial_seed": 928,
                    "harmed": 0,
                    "left": "Basis",
                    "lost_trial_seed": 936,
                    "mean_pp": -0.07716049382716064,
                    "person_seed_pp": [
                      [
                        -0.8680555555555556,
                        1.5625
                      ],
                      [
                        -4.513888888888889,
                        -3.298611111111111
                      ],
                      [
                        -0.6944444444444444,
                        0.3472222222222222
                      ],
                      [
                        -1.0416666666666667,
                        -3.4722222222222223
                      ],
                      [
                        2.6041666666666665,
                        8.333333333333334
                      ],
                      [
                        0.1736111111111111,
                        -7.291666666666667
                      ],
                      [
                        -1.2152777777777777,
                        2.7777777777777777
                      ],
                      [
                        3.6458333333333335,
                        1.0416666666666667
                      ],
                      [
                        -0.3472222222222222,
                        0.8680555555555556
                      ]
                    ],
                    "right": "Free",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 5
                  },
                  "control_reference": {
                    "by_person_pp": [
                      2.170138888888889,
                      -0.08680555555555558,
                      -1.0416666666666665,
                      3.0381944444444446,
                      -15.45138888888889,
                      -1.9965277777777781,
                      -0.9548611111111112,
                      -0.6076388888888888,
                      1.128472222222222
                    ],
                    "by_seed_pp": [
                      -2.6813271604938276,
                      -0.3858024691358024
                    ],
                    "fixed_trial_seed": 900,
                    "harmed": 1,
                    "left": "Free",
                    "lost_trial_seed": 1059,
                    "mean_pp": -1.533564814814815,
                    "person_seed_pp": [
                      [
                        1.9097222222222223,
                        2.4305555555555554
                      ],
                      [
                        1.2152777777777777,
                        -1.3888888888888888
                      ],
                      [
                        -1.3888888888888888,
                        -0.6944444444444444
                      ],
                      [
                        0.3472222222222222,
                        5.729166666666667
                      ],
                      [
                        -13.368055555555555,
                        -17.53472222222222
                      ],
                      [
                        -9.20138888888889,
                        5.208333333333333
                      ],
                      [
                        0.1736111111111111,
                        -2.0833333333333335
                      ],
                      [
                        -1.2152777777777777,
                        0.0
                      ],
                      [
                        -2.6041666666666665,
                        4.861111111111111
                      ]
                    ],
                    "right": "Signed",
                    "risk_pass": false,
                    "severe": 1,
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
                  "Basis": {
                    "selected": {
                      "gradient_l2": 30.35344696044922,
                      "train_acc": 0.7820501207729467,
                      "train_loss": 2.2655039000328476,
                      "val_acc": 0.771551724137931,
                      "val_ce_original": 0.6246287552294907
                    },
                    "selected_epoch_median": 87.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 37.00727297465007,
                        "train_acc": 0.59706672705314,
                        "train_loss": 3.8883166518133723,
                        "val_acc": 0.6216475095785441,
                        "val_ce_original": 0.9376716048739575
                      },
                      "11-20": {
                        "gradient_l2": 39.1752645916409,
                        "train_acc": 0.704657306763285,
                        "train_loss": 3.012334125971429,
                        "val_acc": 0.699107998084291,
                        "val_ce_original": 0.7711207175254821
                      },
                      "21-30": {
                        "gradient_l2": 36.88533763885498,
                        "train_acc": 0.7329045893719807,
                        "train_loss": 2.749416624689011,
                        "val_acc": 0.7188098659003831,
                        "val_ce_original": 0.7238251181774671
                      },
                      "81-90": {
                        "gradient_l2": 30.280482641855876,
                        "train_acc": 0.7837847222222223,
                        "train_loss": 2.2522073838217502,
                        "val_acc": 0.7474856321839081,
                        "val_ce_original": 0.6606251608994271
                      },
                      "91-100": {
                        "gradient_l2": 32.683081446753604,
                        "train_acc": 0.7852279589371981,
                        "train_loss": 2.225720420091545,
                        "val_acc": 0.7497964559386973,
                        "val_ce_original": 0.660231254801706
                      }
                    }
                  },
                  "Free": {
                    "selected": {
                      "gradient_l2": 37.17536163330078,
                      "train_acc": 0.8056763285024154,
                      "train_loss": 2.0461463359009717,
                      "val_acc": 0.7646072796934866,
                      "val_ce_original": 0.6557762172487047
                    },
                    "selected_epoch_median": 80.5,
                    "spikes": {
                      "fit-Free-BNCI2014001-seed0-outer2": {
                        "train_loss": [],
                        "val_ce_original": [
                          80,
                          84
                        ]
                      },
                      "fit-Free-BNCI2014001-seed0-outer3": {
                        "train_loss": [],
                        "val_ce_original": [
                          98
                        ]
                      },
                      "fit-Free-BNCI2014001-seed0-outer6": {
                        "train_loss": [],
                        "val_ce_original": [
                          95
                        ]
                      },
                      "fit-Free-BNCI2014001-seed1-outer2": {
                        "train_loss": [],
                        "val_ce_original": [
                          69,
                          74
                        ]
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 43.72767922083537,
                        "train_acc": 0.6023112922705315,
                        "train_loss": 3.8508941020773753,
                        "val_acc": 0.6192109674329502,
                        "val_ce_original": 0.9376571869960537
                      },
                      "11-20": {
                        "gradient_l2": 43.58641612794664,
                        "train_acc": 0.7202083333333333,
                        "train_loss": 2.8802719307128495,
                        "val_acc": 0.702610153256705,
                        "val_ce_original": 0.7674507789368983
                      },
                      "21-30": {
                        "gradient_l2": 40.75295836130778,
                        "train_acc": 0.7501992753623188,
                        "train_loss": 2.5800646833076333,
                        "val_acc": 0.7194264846743295,
                        "val_ce_original": 0.7277960094478395
                      },
                      "81-90": {
                        "gradient_l2": 33.182387807634136,
                        "train_acc": 0.8107004830917874,
                        "train_loss": 1.9863416155065157,
                        "val_acc": 0.6830519636015326,
                        "val_ce_original": 1.0101437969009082
                      },
                      "91-100": {
                        "gradient_l2": 36.55847524007161,
                        "train_acc": 0.8135160024154588,
                        "train_loss": 1.9541106692104964,
                        "val_acc": 0.6723419540229885,
                        "val_ce_original": 1.0813561092096347
                      }
                    }
                  },
                  "Signed": {
                    "selected": {
                      "gradient_l2": 27.50495211283366,
                      "train_acc": 0.7798460144927537,
                      "train_loss": 2.2918519570681326,
                      "val_acc": 0.7663433908045977,
                      "val_ce_original": 0.6636652894594051
                    },
                    "selected_epoch_median": 92.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 29.41380500793457,
                        "train_acc": 0.5623686594202898,
                        "train_loss": 4.140104838120983,
                        "val_acc": 0.5882243773946362,
                        "val_ce_original": 1.0066816304348134
                      },
                      "11-20": {
                        "gradient_l2": 31.691683928171795,
                        "train_acc": 0.6860069444444444,
                        "train_loss": 3.203282068115998,
                        "val_acc": 0.6831297892720306,
                        "val_ce_original": 0.8112816972644241
                      },
                      "21-30": {
                        "gradient_l2": 30.080694770812993,
                        "train_acc": 0.7188360507246376,
                        "train_loss": 2.894696575346121,
                        "val_acc": 0.7099197796934865,
                        "val_ce_original": 0.7549929705041427
                      },
                      "81-90": {
                        "gradient_l2": 25.299873468610976,
                        "train_acc": 0.7808076690821256,
                        "train_loss": 2.304440895465142,
                        "val_acc": 0.7513948754789271,
                        "val_ce_original": 0.6750241765655853
                      },
                      "91-100": {
                        "gradient_l2": 26.496076954735646,
                        "train_acc": 0.7851298309178744,
                        "train_loss": 2.263478273781323,
                        "val_acc": 0.7538553639846743,
                        "val_ce_original": 0.6702187221083376
                      }
                    }
                  }
                }
              },
              "direction": false,
              "parameter_saving_pct": 10.453246222948142,
              "reversal": true,
              "risk_pass": false,
              "summary": {
                "Basis": {
                  "accuracy_pp": 60.42631172839506,
                  "kappa": 0.4723508230452676,
                  "macro_f1": 0.5867908002324178,
                  "nll": 1.1732243544118524,
                  "parameters": 8772,
                  "recall": [
                    0.6018518518518519,
                    0.6130401234567902,
                    0.5775462962962963,
                    0.6246141975308643
                  ]
                },
                "Free": {
                  "accuracy_pp": 60.50347222222222,
                  "kappa": 0.47337962962962965,
                  "macro_f1": 0.5904890977343353,
                  "nll": 1.2289926922074912,
                  "parameters": 11844,
                  "recall": [
                    0.6219135802469136,
                    0.6018518518518519,
                    0.6064814814814815,
                    0.589891975308642
                  ]
                },
                "Signed": {
                  "accuracy_pp": 62.03703703703703,
                  "kappa": 0.4938271604938272,
                  "macro_f1": 0.6077115753619642,
                  "nll": 1.1071676686616119,
                  "parameters": 9796,
                  "recall": [
                    0.5983796296296297,
                    0.6350308641975307,
                    0.6273148148148149,
                    0.6207561728395062
                  ]
                }
              },
              "support": false
            },
            "BNCI2014002": {
              "candidate_reference": {
                "by_person_pp": [
                  4.0625,
                  0.625,
                  2.8125,
                  0.625,
                  1.5625,
                  3.4375,
                  -0.3125,
                  0.0,
                  -0.3125,
                  0.0,
                  6.5625,
                  4.6875,
                  -2.8125,
                  4.375
                ],
                "by_seed_pp": [
                  2.232142857142857,
                  1.3839285714285714
                ],
                "fixed_trial_seed": 417,
                "harmed": 0,
                "left": "Basis",
                "lost_trial_seed": 336,
                "mean_pp": 1.8080357142857142,
                "person_seed_pp": [
                  [
                    3.75,
                    4.375
                  ],
                  [
                    6.875,
                    -5.625
                  ],
                  [
                    -0.625,
                    6.25
                  ],
                  [
                    -0.625,
                    1.875
                  ],
                  [
                    4.375,
                    -1.25
                  ],
                  [
                    5.0,
                    1.875
                  ],
                  [
                    6.875,
                    -7.5
                  ],
                  [
                    -1.25,
                    1.25
                  ],
                  [
                    0.0,
                    -0.625
                  ],
                  [
                    1.25,
                    -1.25
                  ],
                  [
                    3.125,
                    10.0
                  ],
                  [
                    -0.625,
                    10.0
                  ],
                  [
                    0.625,
                    -6.25
                  ],
                  [
                    2.5,
                    6.25
                  ]
                ],
                "right": "Signed",
                "risk_pass": true,
                "severe": 0,
                "wins": 9
              },
              "controls": {
                "Free": {
                  "candidate_control": {
                    "by_person_pp": [
                      -2.5,
                      2.1875,
                      -2.1875,
                      -2.1875,
                      -2.1875,
                      1.25,
                      -2.1875,
                      -1.5625,
                      -0.625,
                      0.3125,
                      2.1875,
                      4.6875,
                      0.0,
                      3.75
                    ],
                    "by_seed_pp": [
                      0.26785714285714285,
                      -0.13392857142857142
                    ],
                    "fixed_trial_seed": 303,
                    "harmed": 0,
                    "left": "Basis",
                    "lost_trial_seed": 300,
                    "mean_pp": 0.06696428571428571,
                    "person_seed_pp": [
                      [
                        -3.75,
                        -1.25
                      ],
                      [
                        0.0,
                        4.375
                      ],
                      [
                        -5.0,
                        0.625
                      ],
                      [
                        -6.875,
                        2.5
                      ],
                      [
                        6.25,
                        -10.625
                      ],
                      [
                        -0.625,
                        3.125
                      ],
                      [
                        1.25,
                        -5.625
                      ],
                      [
                        -3.75,
                        0.625
                      ],
                      [
                        0.0,
                        -1.25
                      ],
                      [
                        2.5,
                        -1.875
                      ],
                      [
                        7.5,
                        -3.125
                      ],
                      [
                        5.0,
                        4.375
                      ],
                      [
                        0.0,
                        0.0
                      ],
                      [
                        1.25,
                        6.25
                      ]
                    ],
                    "right": "Free",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 6
                  },
                  "control_reference": {
                    "by_person_pp": [
                      6.5625,
                      -1.5625,
                      5.0,
                      2.8125,
                      3.75,
                      2.1875,
                      1.875,
                      1.5625,
                      0.3125,
                      -0.3125,
                      4.375,
                      0.0,
                      -2.8125,
                      0.625
                    ],
                    "by_seed_pp": [
                      1.9642857142857142,
                      1.5178571428571428
                    ],
                    "fixed_trial_seed": 373,
                    "harmed": 0,
                    "left": "Free",
                    "lost_trial_seed": 295,
                    "mean_pp": 1.7410714285714286,
                    "person_seed_pp": [
                      [
                        7.5,
                        5.625
                      ],
                      [
                        6.875,
                        -10.0
                      ],
                      [
                        4.375,
                        5.625
                      ],
                      [
                        6.25,
                        -0.625
                      ],
                      [
                        -1.875,
                        9.375
                      ],
                      [
                        5.625,
                        -1.25
                      ],
                      [
                        5.625,
                        -1.875
                      ],
                      [
                        2.5,
                        0.625
                      ],
                      [
                        0.0,
                        0.625
                      ],
                      [
                        -1.25,
                        0.625
                      ],
                      [
                        -4.375,
                        13.125
                      ],
                      [
                        -5.625,
                        5.625
                      ],
                      [
                        0.625,
                        -6.25
                      ],
                      [
                        1.25,
                        0.0
                      ]
                    ],
                    "right": "Signed",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 10
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Basis": {
                    "selected": {
                      "gradient_l2": 17.657903126307897,
                      "train_acc": 0.8643114697802199,
                      "train_loss": 1.2361745965349804,
                      "val_acc": 0.8030563186813188,
                      "val_ce_original": 0.4996157504085984
                    },
                    "selected_epoch_median": 76.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 23.38153599670955,
                        "train_acc": 0.7499549278846153,
                        "train_loss": 2.025303406243796,
                        "val_acc": 0.6780048076923075,
                        "val_ce_original": 1.0186740779831094
                      },
                      "11-20": {
                        "gradient_l2": 22.21996213708605,
                        "train_acc": 0.8123755151098901,
                        "train_loss": 1.6381214829755357,
                        "val_acc": 0.7402815934065935,
                        "val_ce_original": 0.5682632305108163
                      },
                      "21-30": {
                        "gradient_l2": 21.885827439171926,
                        "train_acc": 0.8299429086538462,
                        "train_loss": 1.5118455804229438,
                        "val_acc": 0.7543526785714285,
                        "val_ce_original": 0.5426906408247898
                      },
                      "81-90": {
                        "gradient_l2": 18.671463663237436,
                        "train_acc": 0.8713985233516484,
                        "train_loss": 1.1929507789867266,
                        "val_acc": 0.7731885302197803,
                        "val_ce_original": 0.5409918621068402
                      },
                      "91-100": {
                        "gradient_l2": 17.694532741819106,
                        "train_acc": 0.8772986778846155,
                        "train_loss": 1.1500227131972929,
                        "val_acc": 0.7757211538461538,
                        "val_ce_original": 0.5440422655862509
                      }
                    }
                  },
                  "Free": {
                    "selected": {
                      "gradient_l2": 21.917783396584646,
                      "train_acc": 0.865277300824176,
                      "train_loss": 1.2661121955939703,
                      "val_acc": 0.7893200549450549,
                      "val_ce_original": 0.5373932258511076
                    },
                    "selected_epoch_median": 54.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.081693274634226,
                        "train_acc": 0.7450892857142856,
                        "train_loss": 2.0599626306894714,
                        "val_acc": 0.6756953983516484,
                        "val_ce_original": 1.0400172814042592
                      },
                      "11-20": {
                        "gradient_l2": 25.468260765075687,
                        "train_acc": 0.8121394230769231,
                        "train_loss": 1.6511027443048718,
                        "val_acc": 0.7362122252747251,
                        "val_ce_original": 0.5982643141430252
                      },
                      "21-30": {
                        "gradient_l2": 24.296230884960718,
                        "train_acc": 0.8327953296703298,
                        "train_loss": 1.4966352446066153,
                        "val_acc": 0.7492445054945056,
                        "val_ce_original": 0.576706653133947
                      },
                      "81-90": {
                        "gradient_l2": 21.094327572413853,
                        "train_acc": 0.879749742445055,
                        "train_loss": 1.1307191112048023,
                        "val_acc": 0.754275412087912,
                        "val_ce_original": 0.6315793446284168
                      },
                      "91-100": {
                        "gradient_l2": 19.962592700549532,
                        "train_acc": 0.8856606284340659,
                        "train_loss": 1.087160934667502,
                        "val_acc": 0.7550738324175823,
                        "val_ce_original": 0.6476340351512236
                      }
                    }
                  },
                  "Signed": {
                    "selected": {
                      "gradient_l2": 12.946667671203613,
                      "train_acc": 0.8132082760989012,
                      "train_loss": 1.6067904631842624,
                      "val_acc": 0.7725789835164837,
                      "val_ce_original": 0.5149732925453965
                    },
                    "selected_epoch_median": 73.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 14.87959621293204,
                        "train_acc": 0.6627876030219779,
                        "train_loss": 2.4133073870297315,
                        "val_acc": 0.6478794642857143,
                        "val_ce_original": 0.6263502687671962
                      },
                      "11-20": {
                        "gradient_l2": 14.177832324164253,
                        "train_acc": 0.7473257211538461,
                        "train_loss": 2.01939659685224,
                        "val_acc": 0.7126030219780218,
                        "val_ce_original": 0.5705588766202634
                      },
                      "21-30": {
                        "gradient_l2": 14.738197364125933,
                        "train_acc": 0.772697029532967,
                        "train_loss": 1.8759832831856968,
                        "val_acc": 0.7264852335164835,
                        "val_ce_original": 0.5533573654537298
                      },
                      "81-90": {
                        "gradient_l2": 13.548892484392438,
                        "train_acc": 0.8184602506868133,
                        "train_loss": 1.5753313513656895,
                        "val_acc": 0.7400326236263736,
                        "val_ce_original": 0.538235377619157
                      },
                      "91-100": {
                        "gradient_l2": 14.850475924355646,
                        "train_acc": 0.8245042067307693,
                        "train_loss": 1.5349510529784711,
                        "val_acc": 0.7388993818681319,
                        "val_ce_original": 0.5410012969405067
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": 7.015620718004933,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "Basis": {
                  "accuracy_pp": 71.25,
                  "kappa": 0.4250000000000001,
                  "macro_f1": 0.6909892978942904,
                  "nll": 0.8102341780934574,
                  "parameters": 6786,
                  "recall": [
                    0.7049107142857143,
                    0.7200892857142858
                  ]
                },
                "Free": {
                  "accuracy_pp": 71.18303571428571,
                  "kappa": 0.42366071428571433,
                  "macro_f1": 0.692458523862845,
                  "nll": 0.8348221457852313,
                  "parameters": 8322,
                  "recall": [
                    0.7,
                    0.7236607142857141
                  ]
                },
                "Signed": {
                  "accuracy_pp": 69.44196428571429,
                  "kappa": 0.38883928571428567,
                  "macro_f1": 0.6679782979006434,
                  "nll": 3.582493809589345,
                  "parameters": 7298,
                  "recall": [
                    0.6973214285714286,
                    0.6915178571428573
                  ]
                }
              },
              "support": false
            },
            "BNCI2014004": {
              "candidate_reference": {
                "by_person_pp": [
                  2.2222222222222223,
                  -0.29411764705882354,
                  1.25,
                  2.9054054054054053,
                  0.4729729729729729,
                  2.013888888888889,
                  1.6666666666666667,
                  0.6578947368421053,
                  1.4583333333333335
                ],
                "by_seed_pp": [
                  1.8614538170781723,
                  0.8837165338713326
                ],
                "fixed_trial_seed": 1005,
                "harmed": 0,
                "left": "Basis",
                "lost_trial_seed": 825,
                "mean_pp": 1.3725851754747525,
                "person_seed_pp": [
                  [
                    3.3333333333333335,
                    1.1111111111111112
                  ],
                  [
                    0.5882352941176471,
                    -1.1764705882352942
                  ],
                  [
                    1.25,
                    1.25
                  ],
                  [
                    5.135135135135135,
                    0.6756756756756757
                  ],
                  [
                    1.3513513513513513,
                    -0.40540540540540543
                  ],
                  [
                    2.5,
                    1.5277777777777777
                  ],
                  [
                    1.25,
                    2.0833333333333335
                  ],
                  [
                    0.7894736842105263,
                    0.5263157894736842
                  ],
                  [
                    0.5555555555555556,
                    2.361111111111111
                  ]
                ],
                "right": "Signed",
                "risk_pass": true,
                "severe": 0,
                "wins": 8
              },
              "controls": {
                "Free": {
                  "candidate_control": {
                    "by_person_pp": [
                      -0.9722222222222222,
                      0.9558823529411765,
                      0.5555555555555556,
                      0.472972972972973,
                      -1.3513513513513513,
                      0.4166666666666667,
                      0.625,
                      -2.0394736842105265,
                      0.2777777777777778
                    ],
                    "by_seed_pp": [
                      -0.648854478833839,
                      0.41347849397385006
                    ],
                    "fixed_trial_seed": 754,
                    "harmed": 0,
                    "left": "Basis",
                    "lost_trial_seed": 772,
                    "mean_pp": -0.11768799242999453,
                    "person_seed_pp": [
                      [
                        -0.4166666666666667,
                        -1.5277777777777777
                      ],
                      [
                        -1.3235294117647058,
                        3.235294117647059
                      ],
                      [
                        -0.9722222222222222,
                        2.0833333333333335
                      ],
                      [
                        -0.13513513513513514,
                        1.0810810810810811
                      ],
                      [
                        -1.7567567567567568,
                        -0.9459459459459459
                      ],
                      [
                        0.5555555555555556,
                        0.2777777777777778
                      ],
                      [
                        2.0833333333333335,
                        -0.8333333333333334
                      ],
                      [
                        -2.763157894736842,
                        -1.3157894736842106
                      ],
                      [
                        -1.1111111111111112,
                        1.6666666666666667
                      ]
                    ],
                    "right": "Free",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 6
                  },
                  "control_reference": {
                    "by_person_pp": [
                      3.1944444444444446,
                      -1.25,
                      0.6944444444444444,
                      2.4324324324324325,
                      1.8243243243243241,
                      1.5972222222222223,
                      1.0416666666666665,
                      2.697368421052632,
                      1.1805555555555556
                    ],
                    "by_seed_pp": [
                      2.5103082959120115,
                      0.47023803989748253
                    ],
                    "fixed_trial_seed": 1040,
                    "harmed": 0,
                    "left": "Free",
                    "lost_trial_seed": 842,
                    "mean_pp": 1.490273167904747,
                    "person_seed_pp": [
                      [
                        3.75,
                        2.638888888888889
                      ],
                      [
                        1.911764705882353,
                        -4.411764705882353
                      ],
                      [
                        2.2222222222222223,
                        -0.8333333333333334
                      ],
                      [
                        5.27027027027027,
                        -0.40540540540540543
                      ],
                      [
                        3.108108108108108,
                        0.5405405405405406
                      ],
                      [
                        1.9444444444444444,
                        1.25
                      ],
                      [
                        -0.8333333333333334,
                        2.9166666666666665
                      ],
                      [
                        3.5526315789473686,
                        1.8421052631578947
                      ],
                      [
                        1.6666666666666667,
                        0.6944444444444444
                      ]
                    ],
                    "right": "Signed",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 8
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Basis": {
                    "selected": {
                      "gradient_l2": 14.708466211954752,
                      "train_acc": 0.7633011869342268,
                      "train_loss": 1.9547696845993743,
                      "val_acc": 0.7621614060622454,
                      "val_ce_original": 0.5088318996591332
                    },
                    "selected_epoch_median": 75.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 22.570719099044805,
                        "train_acc": 0.7260498597171189,
                        "train_loss": 2.1646702208704762,
                        "val_acc": 0.7238105241484588,
                        "val_ce_original": 0.5489683347477627
                      },
                      "11-20": {
                        "gradient_l2": 18.048804065916276,
                        "train_acc": 0.7504547545970837,
                        "train_loss": 2.0329534446367323,
                        "val_acc": 0.7394047498665952,
                        "val_ce_original": 0.527425537980207
                      },
                      "21-30": {
                        "gradient_l2": 17.15590504805247,
                        "train_acc": 0.7557228957579004,
                        "train_loss": 2.001338052788695,
                        "val_acc": 0.7428904214159594,
                        "val_ce_original": 0.5243396259060032
                      },
                      "81-90": {
                        "gradient_l2": 13.908218359947206,
                        "train_acc": 0.7664265914794526,
                        "train_loss": 1.9367850687875832,
                        "val_acc": 0.7453433618722344,
                        "val_ce_original": 0.5234218689079909
                      },
                      "91-100": {
                        "gradient_l2": 13.89696434603797,
                        "train_acc": 0.7669493989654418,
                        "train_loss": 1.9327261011059034,
                        "val_acc": 0.7436656638998294,
                        "val_ce_original": 0.5283231023222189
                      }
                    }
                  },
                  "Free": {
                    "selected": {
                      "gradient_l2": 22.24001185099284,
                      "train_acc": 0.7623794231352637,
                      "train_loss": 1.9811915224306216,
                      "val_acc": 0.7647496118466957,
                      "val_ce_original": 0.5119425941106173
                    },
                    "selected_epoch_median": 77.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 28.431459569931025,
                        "train_acc": 0.7164629277746851,
                        "train_loss": 2.2511850918386913,
                        "val_acc": 0.7185259884932058,
                        "val_ce_original": 0.5624530119060153
                      },
                      "11-20": {
                        "gradient_l2": 23.314162286122638,
                        "train_acc": 0.7434936456960132,
                        "train_loss": 2.1092932307249432,
                        "val_acc": 0.7360794831664097,
                        "val_ce_original": 0.5389808736499484
                      },
                      "21-30": {
                        "gradient_l2": 22.82640488942464,
                        "train_acc": 0.7491800530161099,
                        "train_loss": 2.075817010507338,
                        "val_acc": 0.7398888855445609,
                        "val_ce_original": 0.537508266938147
                      },
                      "81-90": {
                        "gradient_l2": 18.311604181925457,
                        "train_acc": 0.7651096915072158,
                        "train_loss": 1.9618088763874388,
                        "val_acc": 0.7405939030836463,
                        "val_ce_original": 0.5401072771654568
                      },
                      "91-100": {
                        "gradient_l2": 17.69264080259535,
                        "train_acc": 0.7662919290419266,
                        "train_loss": 1.9549171959831695,
                        "val_acc": 0.7423139335384906,
                        "val_ce_original": 0.5350955625868914
                      }
                    }
                  },
                  "Signed": {
                    "selected": {
                      "gradient_l2": 11.638865152994791,
                      "train_acc": 0.755201497663262,
                      "train_loss": 2.0358147414534424,
                      "val_acc": 0.7509508850118066,
                      "val_ce_original": 0.5414133489693506
                    },
                    "selected_epoch_median": 84.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 17.083036544587877,
                        "train_acc": 0.693767794964137,
                        "train_loss": 2.335323506292052,
                        "val_acc": 0.6903116634513444,
                        "val_ce_original": 0.5933928491723196
                      },
                      "11-20": {
                        "gradient_l2": 14.570890029271444,
                        "train_acc": 0.7307664307260233,
                        "train_loss": 2.1655445504433994,
                        "val_acc": 0.7181234706832575,
                        "val_ce_original": 0.5638413914951936
                      },
                      "21-30": {
                        "gradient_l2": 13.76214705573188,
                        "train_acc": 0.7407182487116426,
                        "train_loss": 2.1183259284508407,
                        "val_acc": 0.7241487438553654,
                        "val_ce_original": 0.5594728085139187
                      },
                      "81-90": {
                        "gradient_l2": 11.741094795862834,
                        "train_acc": 0.7588253183033221,
                        "train_loss": 2.0235213016935223,
                        "val_acc": 0.7377434383608358,
                        "val_ce_original": 0.548362266909164
                      },
                      "91-100": {
                        "gradient_l2": 11.404976969295078,
                        "train_acc": 0.7599950946716346,
                        "train_loss": 2.013999933533089,
                        "val_acc": 0.7390253622377414,
                        "val_ce_original": 0.5470559865410564
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": 7.840735068912711,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "Basis": {
                  "accuracy_pp": 72.48698711611509,
                  "kappa": 0.4497397423223016,
                  "macro_f1": 0.7218846468712239,
                  "nll": 0.5504415628334414,
                  "parameters": 6018,
                  "recall": [
                    0.6795158290385328,
                    0.7702239132837687
                  ]
                },
                "Free": {
                  "accuracy_pp": 72.60467510854508,
                  "kappa": 0.45209350217090155,
                  "macro_f1": 0.7237761747761082,
                  "nll": 0.5555119941310498,
                  "parameters": 7554,
                  "recall": [
                    0.6994040996620975,
                    0.7526894025088039
                  ]
                },
                "Signed": {
                  "accuracy_pp": 71.11440194064033,
                  "kappa": 0.4222880388128066,
                  "macro_f1": 0.7076942772225355,
                  "nll": 0.6193917245814133,
                  "parameters": 6530,
                  "recall": [
                    0.7043935576443316,
                    0.717894481168475
                  ]
                }
              },
              "support": false
            },
            "Zhou2016": {
              "candidate_reference": {
                "by_person_pp": [
                  8.823529411764707,
                  11.0,
                  15.0,
                  14.444444444444445
                ],
                "by_seed_pp": [
                  14.468954248366014,
                  10.165032679738562
                ],
                "fixed_trial_seed": 172,
                "harmed": 0,
                "left": "Basis",
                "lost_trial_seed": 73,
                "mean_pp": 12.316993464052288,
                "person_seed_pp": [
                  [
                    11.764705882352942,
                    5.882352941176471
                  ],
                  [
                    6.0,
                    16.0
                  ],
                  [
                    19.0,
                    11.0
                  ],
                  [
                    21.11111111111111,
                    7.777777777777778
                  ]
                ],
                "right": "Signed",
                "risk_pass": true,
                "severe": 0,
                "wins": 4
              },
              "controls": {
                "Free": {
                  "candidate_control": {
                    "by_person_pp": [
                      1.6806722689075633,
                      -3.5,
                      2.0,
                      -3.333333333333333
                    ],
                    "by_seed_pp": [
                      1.2483660130718954,
                      -2.8246965452847803
                    ],
                    "fixed_trial_seed": 45,
                    "harmed": 0,
                    "left": "Basis",
                    "lost_trial_seed": 50,
                    "mean_pp": -0.7881652661064424,
                    "person_seed_pp": [
                      [
                        5.882352941176471,
                        -2.5210084033613445
                      ],
                      [
                        -6.0,
                        -1.0
                      ],
                      [
                        4.0,
                        0.0
                      ],
                      [
                        1.1111111111111112,
                        -7.777777777777778
                      ]
                    ],
                    "right": "Free",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 2
                  },
                  "control_reference": {
                    "by_person_pp": [
                      7.142857142857143,
                      14.5,
                      13.0,
                      17.77777777777778
                    ],
                    "by_seed_pp": [
                      13.220588235294118,
                      12.989729225023343
                    ],
                    "fixed_trial_seed": 156,
                    "harmed": 0,
                    "left": "Free",
                    "lost_trial_seed": 52,
                    "mean_pp": 13.10515873015873,
                    "person_seed_pp": [
                      [
                        5.882352941176471,
                        8.403361344537815
                      ],
                      [
                        12.0,
                        17.0
                      ],
                      [
                        15.0,
                        11.0
                      ],
                      [
                        20.0,
                        15.555555555555555
                      ]
                    ],
                    "right": "Signed",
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
                  "Basis": {
                    "selected": {
                      "gradient_l2": 9.333813458681107,
                      "train_acc": 0.9948560207274311,
                      "train_loss": 0.14314004476182163,
                      "val_acc": 0.9080836345939933,
                      "val_ce_original": 0.26443212758749723
                    },
                    "selected_epoch_median": 45.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 23.53821474313736,
                        "train_acc": 0.8399279179771867,
                        "train_loss": 1.4694540658965707,
                        "val_acc": 0.5171118951612903,
                        "val_ce_original": 3.7181715801358224
                      },
                      "11-20": {
                        "gradient_l2": 14.45093201994896,
                        "train_acc": 0.9763289562649017,
                        "train_loss": 0.42450496684759853,
                        "val_acc": 0.7393116918103448,
                        "val_ce_original": 0.713354766741395
                      },
                      "21-30": {
                        "gradient_l2": 11.370688480138778,
                        "train_acc": 0.9910882431640812,
                        "train_loss": 0.2188134526833892,
                        "val_acc": 0.8608019327030033,
                        "val_ce_original": 0.3013136677443981
                      },
                      "81-90": {
                        "gradient_l2": 7.490573823451996,
                        "train_acc": 0.9978104118933627,
                        "train_loss": 0.061104447298566816,
                        "val_acc": 0.8660212736373748,
                        "val_ce_original": 0.3268694982863963
                      },
                      "91-100": {
                        "gradient_l2": 7.2252128139138225,
                        "train_acc": 0.9972551260836597,
                        "train_loss": 0.06001227576634847,
                        "val_acc": 0.8641309354143494,
                        "val_ce_original": 0.33209939654916526
                      }
                    }
                  },
                  "Free": {
                    "selected": {
                      "gradient_l2": 7.205441921949387,
                      "train_acc": 0.9955237614730381,
                      "train_loss": 0.10852101689670235,
                      "val_acc": 0.8921436144327031,
                      "val_ce_original": 0.3052091933786869
                    },
                    "selected_epoch_median": 72.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 24.681505274772647,
                        "train_acc": 0.8523293381292207,
                        "train_loss": 1.3679721157997848,
                        "val_acc": 0.5157195060483871,
                        "val_ce_original": 4.198280794918538
                      },
                      "11-20": {
                        "gradient_l2": 13.032169294357299,
                        "train_acc": 0.9844802504975185,
                        "train_loss": 0.3307168821338564,
                        "val_acc": 0.7045584503615128,
                        "val_ce_original": 0.916115053370595
                      },
                      "21-30": {
                        "gradient_l2": 9.144155701994897,
                        "train_acc": 0.9944392035049396,
                        "train_loss": 0.1599791103042662,
                        "val_acc": 0.844556017102336,
                        "val_ce_original": 0.36213539727032185
                      },
                      "81-90": {
                        "gradient_l2": 5.9693266138434415,
                        "train_acc": 0.998517326238048,
                        "train_loss": 0.04387163939245511,
                        "val_acc": 0.853048960650723,
                        "val_ce_original": 0.39761781133711344
                      },
                      "91-100": {
                        "gradient_l2": 6.56298358887434,
                        "train_acc": 0.9988733582571657,
                        "train_loss": 0.04449557768530212,
                        "val_acc": 0.8475600059093438,
                        "val_ce_original": 0.41595829613506796
                      }
                    }
                  },
                  "Signed": {
                    "selected": {
                      "gradient_l2": 19.225767254829407,
                      "train_acc": 0.9817746100604139,
                      "train_loss": 0.32308016950264573,
                      "val_acc": 0.7720514112903225,
                      "val_ce_original": 0.7120498716831207
                    },
                    "selected_epoch_median": 82.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 16.9431095123291,
                        "train_acc": 0.721537920050751,
                        "train_loss": 2.145801120623946,
                        "val_acc": 0.5712484357619578,
                        "val_ce_original": 0.6852902211248875
                      },
                      "11-20": {
                        "gradient_l2": 19.707030737400054,
                        "train_acc": 0.8814971621937899,
                        "train_loss": 1.3246374493464828,
                        "val_acc": 0.6339339717741935,
                        "val_ce_original": 0.6468144983053208
                      },
                      "21-30": {
                        "gradient_l2": 21.758402609825133,
                        "train_acc": 0.9344403839994745,
                        "train_loss": 0.8953086424618959,
                        "val_acc": 0.668187526070634,
                        "val_ce_original": 0.6524816874414683
                      },
                      "81-90": {
                        "gradient_l2": 13.581782460212708,
                        "train_acc": 0.9884410218086956,
                        "train_loss": 0.24047083060722801,
                        "val_acc": 0.727336363320356,
                        "val_ce_original": 0.7641362361609936
                      },
                      "91-100": {
                        "gradient_l2": 12.97309347987175,
                        "train_acc": 0.9872155264800322,
                        "train_loss": 0.2229897735174745,
                        "val_acc": 0.726362842394327,
                        "val_ce_original": 0.7633148387074471
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": 7.077688692286425,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "Basis": {
                  "accuracy_pp": 77.86414565826331,
                  "kappa": 0.5572204503059002,
                  "macro_f1": 0.7730552500760133,
                  "nll": 0.5875852191606161,
                  "parameters": 6722,
                  "recall": [
                    0.6806944444444445,
                    0.8764736346516008
                  ]
                },
                "Free": {
                  "accuracy_pp": 78.65231092436974,
                  "kappa": 0.5727051156698049,
                  "macro_f1": 0.7805467852879493,
                  "nll": 0.7231235082938758,
                  "parameters": 8258,
                  "recall": [
                    0.7438888888888889,
                    0.8285828625235405
                  ]
                },
                "Signed": {
                  "accuracy_pp": 65.54715219421102,
                  "kappa": 0.3106172757968715,
                  "macro_f1": 0.6484008609414602,
                  "nll": 1.1213841354491907,
                  "parameters": 7234,
                  "recall": [
                    0.6640277777777778,
                    0.6464265536723164
                  ]
                }
              },
              "support": false
            }
          },
          "disposition": "RISK_STOP",
          "equal_dataset_delta_pp": 3.471722261292695,
          "fit_count": 216,
          "fit_seal_sha256": "0a28d6b3bc253527ac8d471526b03a75a34ebb2722b0cd81e84ae61063da77f4",
          "hosts_sha256": "12dbf1eacebd6b348e753c8a8180c1a802207791cf34abeeb4fcf7272fa7d90e",
          "intake_proof": {
            "analysis_receipt_sha256": "f1c6a91f90e5e5b61a27738548cd246dcb8916d634174c33e6665705ebaa830b",
            "artifact_manifest_sha256": "4365b67791a51b6287a2d8fa122ad3343e6f259685a1479c47ab982ec3984330",
            "contract_sha256": "082ebdb2c69ff0ee4f028c155c894a23dd08d6a7efe6055752177c3b847249de",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-26_mvcnet_basis_lab10-full-w1",
            "transaction_id": "2026-12-26_mvcnet_basis_lab10-tx",
            "transfer_bytes": 54414475,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "round_id": "mvcnet-md5-basis-v1",
          "run_id": "2026-12-26_mvcnet_basis_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "Signed",
              "outer": 3,
              "primary_acc_ties": 3,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 43,
              "seed": 0,
              "source_only_shadow_epoch": 99,
              "task_id": "fit-Signed-BNCI2014004-seed0-outer3"
            },
            {
              "arm": "Free",
              "outer": 6,
              "primary_acc_ties": 3,
              "primary_ce_tiebreaks": 0,
              "primary_epoch": 32,
              "seed": 1,
              "source_only_shadow_epoch": 42,
              "task_id": "fit-Free-BNCI2014002-seed1-outer6"
            }
          ],
          "supporting_datasets": 0,
          "transaction_id": "2026-12-26_mvcnet_basis_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "RISK_STOP",
        "round_id": "mvcnet-md5-basis-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-basis-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-basis-v1",
      "round_id": "mvcnet-md5-basis-v1",
      "run": {
        "bundle_id": "2026-12-26_mvcnet_basis_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 11.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 444,
        "recorded_at": "2026-12-26T07:09:00.677172+00:00",
        "round_id": "mvcnet-md5-basis-v1",
        "run_prefix": "2026-12-26_mvcnet_basis_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-26T07:14:12.591848+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-26_mvcnet_basis_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-26T07:15:12.861980+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-26_mvcnet_basis_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-26T07:16:15.158235+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-26_mvcnet_basis_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "082ebdb2c69ff0ee4f028c155c894a23dd08d6a7efe6055752177c3b847249de",
                "execution_seconds": 54.13426971435547,
                "queue_seconds": 1.6090939044952393,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-26_mvcnet_basis_lab10-full-w1",
                "transaction_id": "2026-12-26_mvcnet_basis_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 55.74336361885071
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-26T08:45:51.852952+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-26_mvcnet_basis_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "082ebdb2c69ff0ee4f028c155c894a23dd08d6a7efe6055752177c3b847249de",
                "execution_seconds": 5423.944193124771,
                "queue_seconds": 8.634668827056885,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-26_mvcnet_basis_lab10-full-w1",
                "transaction_id": "2026-12-26_mvcnet_basis_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 5432.578861951828
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-26T09:39:42.402098+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-26_mvcnet_basis_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "082ebdb2c69ff0ee4f028c155c894a23dd08d6a7efe6055752177c3b847249de",
                "execution_seconds": 8654.63031578064,
                "queue_seconds": 8.634668827056885,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-26_mvcnet_basis_lab10-full-w1",
                "transaction_id": "2026-12-26_mvcnet_basis_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 8663.264984607697
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-26T09:47:10.737099+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-26_mvcnet_basis_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "082ebdb2c69ff0ee4f028c155c894a23dd08d6a7efe6055752177c3b847249de",
                "execution_seconds": 8984.987129449844,
                "queue_seconds": 8.634668827056885,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-26_mvcnet_basis_lab10-full-w1",
                "transaction_id": "2026-12-26_mvcnet_basis_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 8993.621798276901
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-26T10:03:21.559807+00:00",
            "result": {
              "analysis_receipt_sha256": "f1c6a91f90e5e5b61a27738548cd246dcb8916d634174c33e6665705ebaa830b",
              "artifact_manifest_sha256": "4365b67791a51b6287a2d8fa122ad3343e6f259685a1479c47ab982ec3984330",
              "contract_sha256": "082ebdb2c69ff0ee4f028c155c894a23dd08d6a7efe6055752177c3b847249de",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-26_mvcnet_basis_lab10-full-w1",
              "transaction_id": "2026-12-26_mvcnet_basis_lab10-tx",
              "transfer_bytes": 54414475,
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
        "mvcnet_multidataset_v5_analysis": {
          "check_count": 216,
          "contract_sha256": "9e1e4c644a0071715d52658fdaedf71863ed9c40c2e5019b4411e38f14550e38",
          "datasets": {
            "BNCI2014001": {
              "candidate_reference": {
                "by_person_pp": [
                  3.298611111111111,
                  0.34722222222222227,
                  1.1284722222222223,
                  0.8680555555555556,
                  -9.635416666666666,
                  -1.6493055555555558,
                  2.34375,
                  2.083333333333333,
                  3.9930555555555554
                ],
                "by_seed_pp": [
                  -0.636574074074074,
                  1.2538580246913582
                ],
                "fixed_trial_seed": 1009,
                "harmed": 1,
                "left": "Half",
                "lost_trial_seed": 977,
                "mean_pp": 0.30864197530864207,
                "person_seed_pp": [
                  [
                    3.298611111111111,
                    3.298611111111111
                  ],
                  [
                    1.0416666666666667,
                    -0.3472222222222222
                  ],
                  [
                    1.7361111111111112,
                    0.5208333333333334
                  ],
                  [
                    1.3888888888888888,
                    0.3472222222222222
                  ],
                  [
                    -9.54861111111111,
                    -9.722222222222221
                  ],
                  [
                    -9.027777777777779,
                    5.729166666666667
                  ],
                  [
                    1.3888888888888888,
                    3.298611111111111
                  ],
                  [
                    3.9930555555555554,
                    0.1736111111111111
                  ],
                  [
                    0.0,
                    7.986111111111111
                  ]
                ],
                "right": "Signed",
                "risk_pass": true,
                "severe": 0,
                "wins": 7
              },
              "controls": {
                "Free": {
                  "candidate_control": {
                    "by_person_pp": [
                      1.1284722222222223,
                      0.4340277777777778,
                      2.170138888888889,
                      -2.170138888888889,
                      5.815972222222222,
                      0.3472222222222222,
                      3.298611111111111,
                      2.690972222222222,
                      2.864583333333333
                    ],
                    "by_seed_pp": [
                      2.044753086419753,
                      1.6396604938271604
                    ],
                    "fixed_trial_seed": 922,
                    "harmed": 0,
                    "left": "Half",
                    "lost_trial_seed": 731,
                    "mean_pp": 1.8422067901234567,
                    "person_seed_pp": [
                      [
                        1.3888888888888888,
                        0.8680555555555556
                      ],
                      [
                        -0.1736111111111111,
                        1.0416666666666667
                      ],
                      [
                        3.125,
                        1.2152777777777777
                      ],
                      [
                        1.0416666666666667,
                        -5.381944444444445
                      ],
                      [
                        3.8194444444444446,
                        7.8125
                      ],
                      [
                        0.1736111111111111,
                        0.5208333333333334
                      ],
                      [
                        1.2152777777777777,
                        5.381944444444445
                      ],
                      [
                        5.208333333333333,
                        0.1736111111111111
                      ],
                      [
                        2.6041666666666665,
                        3.125
                      ]
                    ],
                    "right": "Free",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 8
                  },
                  "control_reference": {
                    "by_person_pp": [
                      2.170138888888889,
                      -0.08680555555555558,
                      -1.0416666666666665,
                      3.0381944444444446,
                      -15.45138888888889,
                      -1.9965277777777781,
                      -0.9548611111111112,
                      -0.6076388888888888,
                      1.128472222222222
                    ],
                    "by_seed_pp": [
                      -2.6813271604938276,
                      -0.3858024691358024
                    ],
                    "fixed_trial_seed": 900,
                    "harmed": 1,
                    "left": "Free",
                    "lost_trial_seed": 1059,
                    "mean_pp": -1.533564814814815,
                    "person_seed_pp": [
                      [
                        1.9097222222222223,
                        2.4305555555555554
                      ],
                      [
                        1.2152777777777777,
                        -1.3888888888888888
                      ],
                      [
                        -1.3888888888888888,
                        -0.6944444444444444
                      ],
                      [
                        0.3472222222222222,
                        5.729166666666667
                      ],
                      [
                        -13.368055555555555,
                        -17.53472222222222
                      ],
                      [
                        -9.20138888888889,
                        5.208333333333333
                      ],
                      [
                        0.1736111111111111,
                        -2.0833333333333335
                      ],
                      [
                        -1.2152777777777777,
                        0.0
                      ],
                      [
                        -2.6041666666666665,
                        4.861111111111111
                      ]
                    ],
                    "right": "Signed",
                    "risk_pass": false,
                    "severe": 1,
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
                  "Free": {
                    "selected": {
                      "gradient_l2": 37.17536163330078,
                      "train_acc": 0.8056763285024154,
                      "train_loss": 2.0461463359009717,
                      "val_acc": 0.7646072796934866,
                      "val_ce_original": 0.6557762172487047
                    },
                    "selected_epoch_median": 80.5,
                    "spikes": {
                      "fit-Free-BNCI2014001-seed0-outer2": {
                        "train_loss": [],
                        "val_ce_original": [
                          80,
                          84
                        ]
                      },
                      "fit-Free-BNCI2014001-seed0-outer3": {
                        "train_loss": [],
                        "val_ce_original": [
                          98
                        ]
                      },
                      "fit-Free-BNCI2014001-seed0-outer6": {
                        "train_loss": [],
                        "val_ce_original": [
                          95
                        ]
                      },
                      "fit-Free-BNCI2014001-seed1-outer2": {
                        "train_loss": [],
                        "val_ce_original": [
                          69,
                          74
                        ]
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 43.72767922083537,
                        "train_acc": 0.6023112922705315,
                        "train_loss": 3.8508941020773753,
                        "val_acc": 0.6192109674329502,
                        "val_ce_original": 0.9376571869960537
                      },
                      "11-20": {
                        "gradient_l2": 43.58641612794664,
                        "train_acc": 0.7202083333333333,
                        "train_loss": 2.8802719307128495,
                        "val_acc": 0.702610153256705,
                        "val_ce_original": 0.7674507789368983
                      },
                      "21-30": {
                        "gradient_l2": 40.75295836130778,
                        "train_acc": 0.7501992753623188,
                        "train_loss": 2.5800646833076333,
                        "val_acc": 0.7194264846743295,
                        "val_ce_original": 0.7277960094478395
                      },
                      "81-90": {
                        "gradient_l2": 33.182387807634136,
                        "train_acc": 0.8107004830917874,
                        "train_loss": 1.9863416155065157,
                        "val_acc": 0.6830519636015326,
                        "val_ce_original": 1.0101437969009082
                      },
                      "91-100": {
                        "gradient_l2": 36.55847524007161,
                        "train_acc": 0.8135160024154588,
                        "train_loss": 1.9541106692104964,
                        "val_acc": 0.6723419540229885,
                        "val_ce_original": 1.0813561092096347
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 37.25376319885254,
                      "train_acc": 0.8260718599033816,
                      "train_loss": 1.8346545508423984,
                      "val_acc": 0.7747246168582377,
                      "val_ce_original": 0.6260049163191408
                    },
                    "selected_epoch_median": 73.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 45.03954439163208,
                        "train_acc": 0.6133484299516908,
                        "train_loss": 3.751425830306221,
                        "val_acc": 0.621264367816092,
                        "val_ce_original": 0.9399307081986356
                      },
                      "11-20": {
                        "gradient_l2": 45.544182766808404,
                        "train_acc": 0.738822463768116,
                        "train_loss": 2.6944327657135965,
                        "val_acc": 0.7139427681992336,
                        "val_ce_original": 0.729615737343276
                      },
                      "21-30": {
                        "gradient_l2": 44.556015502081976,
                        "train_acc": 0.7725558574879225,
                        "train_loss": 2.3717548885107953,
                        "val_acc": 0.7342313218390806,
                        "val_ce_original": 0.6880465057381877
                      },
                      "81-90": {
                        "gradient_l2": 36.18765081829494,
                        "train_acc": 0.8311065821256038,
                        "train_loss": 1.7799352779070996,
                        "val_acc": 0.7263290229885058,
                        "val_ce_original": 0.787674780294851
                      },
                      "91-100": {
                        "gradient_l2": 38.4392876095242,
                        "train_acc": 0.8339160628019324,
                        "train_loss": 1.7480945974873856,
                        "val_acc": 0.7160680076628352,
                        "val_ce_original": 0.8383627846837043
                      }
                    }
                  },
                  "Signed": {
                    "selected": {
                      "gradient_l2": 27.50495211283366,
                      "train_acc": 0.7798460144927537,
                      "train_loss": 2.2918519570681326,
                      "val_acc": 0.7663433908045977,
                      "val_ce_original": 0.6636652894594051
                    },
                    "selected_epoch_median": 92.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 29.41380500793457,
                        "train_acc": 0.5623686594202898,
                        "train_loss": 4.140104838120983,
                        "val_acc": 0.5882243773946362,
                        "val_ce_original": 1.0066816304348134
                      },
                      "11-20": {
                        "gradient_l2": 31.691683928171795,
                        "train_acc": 0.6860069444444444,
                        "train_loss": 3.203282068115998,
                        "val_acc": 0.6831297892720306,
                        "val_ce_original": 0.8112816972644241
                      },
                      "21-30": {
                        "gradient_l2": 30.080694770812993,
                        "train_acc": 0.7188360507246376,
                        "train_loss": 2.894696575346121,
                        "val_acc": 0.7099197796934865,
                        "val_ce_original": 0.7549929705041427
                      },
                      "81-90": {
                        "gradient_l2": 25.299873468610976,
                        "train_acc": 0.7808076690821256,
                        "train_loss": 2.304440895465142,
                        "val_acc": 0.7513948754789271,
                        "val_ce_original": 0.6750241765655853
                      },
                      "91-100": {
                        "gradient_l2": 26.496076954735646,
                        "train_acc": 0.7851298309178744,
                        "train_loss": 2.263478273781323,
                        "val_acc": 0.7538553639846743,
                        "val_ce_original": 0.6702187221083376
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": -20.906492445896284,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "Free": {
                  "accuracy_pp": 60.50347222222222,
                  "kappa": 0.47337962962962965,
                  "macro_f1": 0.5904890977343353,
                  "nll": 1.2289926922074912,
                  "parameters": 11844,
                  "recall": [
                    0.6219135802469136,
                    0.6018518518518519,
                    0.6064814814814815,
                    0.589891975308642
                  ]
                },
                "Half": {
                  "accuracy_pp": 62.34567901234568,
                  "kappa": 0.4979423868312757,
                  "macro_f1": 0.610205494799996,
                  "nll": 1.198593784941459,
                  "parameters": 11844,
                  "recall": [
                    0.6234567901234568,
                    0.6589506172839507,
                    0.5837191358024691,
                    0.6277006172839507
                  ]
                },
                "Signed": {
                  "accuracy_pp": 62.03703703703703,
                  "kappa": 0.4938271604938272,
                  "macro_f1": 0.6077115753619642,
                  "nll": 1.1071676686616119,
                  "parameters": 9796,
                  "recall": [
                    0.5983796296296297,
                    0.6350308641975307,
                    0.6273148148148149,
                    0.6207561728395062
                  ]
                }
              },
              "support": false
            },
            "BNCI2014002": {
              "candidate_reference": {
                "by_person_pp": [
                  3.75,
                  -1.5625,
                  -2.1875,
                  3.125,
                  4.6875,
                  0.3125,
                  5.3125,
                  3.125,
                  -3.4375,
                  3.125,
                  7.1875,
                  10.9375,
                  -1.25,
                  1.25
                ],
                "by_seed_pp": [
                  2.5892857142857144,
                  2.3214285714285716
                ],
                "fixed_trial_seed": 473,
                "harmed": 0,
                "left": "Half",
                "lost_trial_seed": 363,
                "mean_pp": 2.455357142857143,
                "person_seed_pp": [
                  [
                    1.25,
                    6.25
                  ],
                  [
                    1.25,
                    -4.375
                  ],
                  [
                    -9.375,
                    5.0
                  ],
                  [
                    4.375,
                    1.875
                  ],
                  [
                    5.625,
                    3.75
                  ],
                  [
                    1.875,
                    -1.25
                  ],
                  [
                    6.875,
                    3.75
                  ],
                  [
                    6.25,
                    0.0
                  ],
                  [
                    -7.5,
                    0.625
                  ],
                  [
                    4.375,
                    1.875
                  ],
                  [
                    5.0,
                    9.375
                  ],
                  [
                    9.375,
                    12.5
                  ],
                  [
                    4.375,
                    -6.875
                  ],
                  [
                    2.5,
                    0.0
                  ]
                ],
                "right": "Signed",
                "risk_pass": true,
                "severe": 0,
                "wins": 10
              },
              "controls": {
                "Free": {
                  "candidate_control": {
                    "by_person_pp": [
                      -2.8125,
                      0.0,
                      -7.1875,
                      0.3125,
                      0.9375,
                      -1.875,
                      3.4375,
                      1.5625,
                      -3.75,
                      3.4375,
                      2.8125,
                      10.9375,
                      1.5625,
                      0.625
                    ],
                    "by_seed_pp": [
                      0.625,
                      0.8035714285714286
                    ],
                    "fixed_trial_seed": 395,
                    "harmed": 1,
                    "left": "Half",
                    "lost_trial_seed": 363,
                    "mean_pp": 0.7142857142857143,
                    "person_seed_pp": [
                      [
                        -6.25,
                        0.625
                      ],
                      [
                        -5.625,
                        5.625
                      ],
                      [
                        -13.75,
                        -0.625
                      ],
                      [
                        -1.875,
                        2.5
                      ],
                      [
                        7.5,
                        -5.625
                      ],
                      [
                        -3.75,
                        0.0
                      ],
                      [
                        1.25,
                        5.625
                      ],
                      [
                        3.75,
                        -0.625
                      ],
                      [
                        -7.5,
                        0.0
                      ],
                      [
                        5.625,
                        1.25
                      ],
                      [
                        9.375,
                        -3.75
                      ],
                      [
                        15.0,
                        6.875
                      ],
                      [
                        3.75,
                        -0.625
                      ],
                      [
                        1.25,
                        0.0
                      ]
                    ],
                    "right": "Free",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 9
                  },
                  "control_reference": {
                    "by_person_pp": [
                      6.5625,
                      -1.5625,
                      5.0,
                      2.8125,
                      3.75,
                      2.1875,
                      1.875,
                      1.5625,
                      0.3125,
                      -0.3125,
                      4.375,
                      0.0,
                      -2.8125,
                      0.625
                    ],
                    "by_seed_pp": [
                      1.9642857142857142,
                      1.5178571428571428
                    ],
                    "fixed_trial_seed": 373,
                    "harmed": 0,
                    "left": "Free",
                    "lost_trial_seed": 295,
                    "mean_pp": 1.7410714285714286,
                    "person_seed_pp": [
                      [
                        7.5,
                        5.625
                      ],
                      [
                        6.875,
                        -10.0
                      ],
                      [
                        4.375,
                        5.625
                      ],
                      [
                        6.25,
                        -0.625
                      ],
                      [
                        -1.875,
                        9.375
                      ],
                      [
                        5.625,
                        -1.25
                      ],
                      [
                        5.625,
                        -1.875
                      ],
                      [
                        2.5,
                        0.625
                      ],
                      [
                        0.0,
                        0.625
                      ],
                      [
                        -1.25,
                        0.625
                      ],
                      [
                        -4.375,
                        13.125
                      ],
                      [
                        -5.625,
                        5.625
                      ],
                      [
                        0.625,
                        -6.25
                      ],
                      [
                        1.25,
                        0.0
                      ]
                    ],
                    "right": "Signed",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 10
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Free": {
                    "selected": {
                      "gradient_l2": 21.917783396584646,
                      "train_acc": 0.865277300824176,
                      "train_loss": 1.2661121955939703,
                      "val_acc": 0.7893200549450549,
                      "val_ce_original": 0.5373932258511076
                    },
                    "selected_epoch_median": 54.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.081693274634226,
                        "train_acc": 0.7450892857142856,
                        "train_loss": 2.0599626306894714,
                        "val_acc": 0.6756953983516484,
                        "val_ce_original": 1.0400172814042592
                      },
                      "11-20": {
                        "gradient_l2": 25.468260765075687,
                        "train_acc": 0.8121394230769231,
                        "train_loss": 1.6511027443048718,
                        "val_acc": 0.7362122252747251,
                        "val_ce_original": 0.5982643141430252
                      },
                      "21-30": {
                        "gradient_l2": 24.296230884960718,
                        "train_acc": 0.8327953296703298,
                        "train_loss": 1.4966352446066153,
                        "val_acc": 0.7492445054945056,
                        "val_ce_original": 0.576706653133947
                      },
                      "81-90": {
                        "gradient_l2": 21.094327572413853,
                        "train_acc": 0.879749742445055,
                        "train_loss": 1.1307191112048023,
                        "val_acc": 0.754275412087912,
                        "val_ce_original": 0.6315793446284168
                      },
                      "91-100": {
                        "gradient_l2": 19.962592700549532,
                        "train_acc": 0.8856606284340659,
                        "train_loss": 1.087160934667502,
                        "val_acc": 0.7550738324175823,
                        "val_ce_original": 0.6476340351512236
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 22.505739552634104,
                      "train_acc": 0.8762877747252747,
                      "train_loss": 1.1637023541216667,
                      "val_acc": 0.8045157967032966,
                      "val_ce_original": 0.5238200765179128
                    },
                    "selected_epoch_median": 60.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.741098935263494,
                        "train_acc": 0.7501523866758243,
                        "train_loss": 2.0230232944937194,
                        "val_acc": 0.6740985576923075,
                        "val_ce_original": 1.411787345937016
                      },
                      "11-20": {
                        "gradient_l2": 27.89811353002276,
                        "train_acc": 0.8182692307692305,
                        "train_loss": 1.5929100259483513,
                        "val_acc": 0.7422046703296703,
                        "val_ce_original": 0.5816083559196213
                      },
                      "21-30": {
                        "gradient_l2": 26.19614872932434,
                        "train_acc": 0.8402665693681318,
                        "train_loss": 1.431259904302411,
                        "val_acc": 0.759314903846154,
                        "val_ce_original": 0.5572423836862553
                      },
                      "81-90": {
                        "gradient_l2": 22.484664876120434,
                        "train_acc": 0.8922390109890111,
                        "train_loss": 1.0188719772662105,
                        "val_acc": 0.7672991071428571,
                        "val_ce_original": 0.6246154473448288
                      },
                      "91-100": {
                        "gradient_l2": 20.947620919772557,
                        "train_acc": 0.8984396462912088,
                        "train_loss": 0.9678859479029428,
                        "val_acc": 0.7648609203296705,
                        "val_ce_original": 0.6515319512928931
                      }
                    }
                  },
                  "Signed": {
                    "selected": {
                      "gradient_l2": 12.946667671203613,
                      "train_acc": 0.8132082760989012,
                      "train_loss": 1.6067904631842624,
                      "val_acc": 0.7725789835164837,
                      "val_ce_original": 0.5149732925453965
                    },
                    "selected_epoch_median": 73.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 14.87959621293204,
                        "train_acc": 0.6627876030219779,
                        "train_loss": 2.4133073870297315,
                        "val_acc": 0.6478794642857143,
                        "val_ce_original": 0.6263502687671962
                      },
                      "11-20": {
                        "gradient_l2": 14.177832324164253,
                        "train_acc": 0.7473257211538461,
                        "train_loss": 2.01939659685224,
                        "val_acc": 0.7126030219780218,
                        "val_ce_original": 0.5705588766202634
                      },
                      "21-30": {
                        "gradient_l2": 14.738197364125933,
                        "train_acc": 0.772697029532967,
                        "train_loss": 1.8759832831856968,
                        "val_acc": 0.7264852335164835,
                        "val_ce_original": 0.5533573654537298
                      },
                      "81-90": {
                        "gradient_l2": 13.548892484392438,
                        "train_acc": 0.8184602506868133,
                        "train_loss": 1.5753313513656895,
                        "val_acc": 0.7400326236263736,
                        "val_ce_original": 0.538235377619157
                      },
                      "91-100": {
                        "gradient_l2": 14.850475924355646,
                        "train_acc": 0.8245042067307693,
                        "train_loss": 1.5349510529784711,
                        "val_acc": 0.7388993818681319,
                        "val_ce_original": 0.5410012969405067
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": -14.031241436009866,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "Free": {
                  "accuracy_pp": 71.18303571428571,
                  "kappa": 0.42366071428571433,
                  "macro_f1": 0.692458523862845,
                  "nll": 0.8348221457852313,
                  "parameters": 8322,
                  "recall": [
                    0.7,
                    0.7236607142857141
                  ]
                },
                "Half": {
                  "accuracy_pp": 71.89732142857143,
                  "kappa": 0.43794642857142857,
                  "macro_f1": 0.7019476461838066,
                  "nll": 0.7509438829795767,
                  "parameters": 8322,
                  "recall": [
                    0.7379464285714283,
                    0.7
                  ]
                },
                "Signed": {
                  "accuracy_pp": 69.44196428571429,
                  "kappa": 0.38883928571428567,
                  "macro_f1": 0.6679782979006434,
                  "nll": 3.582493809589345,
                  "parameters": 7298,
                  "recall": [
                    0.6973214285714286,
                    0.6915178571428573
                  ]
                }
              },
              "support": true
            },
            "BNCI2014004": {
              "candidate_reference": {
                "by_person_pp": [
                  -0.625,
                  0.6617647058823529,
                  1.1111111111111112,
                  3.3783783783783785,
                  0.7432432432432433,
                  1.1805555555555556,
                  0.625,
                  1.513157894736842,
                  0.20833333333333334
                ],
                "by_seed_pp": [
                  1.7826650179591352,
                  0.1721225869832681
                ],
                "fixed_trial_seed": 983,
                "harmed": 0,
                "left": "Half",
                "lost_trial_seed": 854,
                "mean_pp": 0.9773938024712019,
                "person_seed_pp": [
                  [
                    0.2777777777777778,
                    -1.5277777777777777
                  ],
                  [
                    1.7647058823529411,
                    -0.4411764705882353
                  ],
                  [
                    3.888888888888889,
                    -1.6666666666666667
                  ],
                  [
                    4.324324324324325,
                    2.4324324324324325
                  ],
                  [
                    1.6216216216216217,
                    -0.13513513513513514
                  ],
                  [
                    1.25,
                    1.1111111111111112
                  ],
                  [
                    0.8333333333333334,
                    0.4166666666666667
                  ],
                  [
                    2.5,
                    0.5263157894736842
                  ],
                  [
                    -0.4166666666666667,
                    0.8333333333333334
                  ]
                ],
                "right": "Signed",
                "risk_pass": true,
                "severe": 0,
                "wins": 8
              },
              "controls": {
                "Free": {
                  "candidate_control": {
                    "by_person_pp": [
                      -3.8194444444444446,
                      1.911764705882353,
                      0.4166666666666667,
                      0.9459459459459458,
                      -1.0810810810810811,
                      -0.41666666666666663,
                      -0.41666666666666663,
                      -1.1842105263157894,
                      -0.9722222222222223
                    ],
                    "by_seed_pp": [
                      -0.7276432779528754,
                      -0.29811545291421454
                    ],
                    "fixed_trial_seed": 726,
                    "harmed": 0,
                    "left": "Half",
                    "lost_trial_seed": 795,
                    "mean_pp": -0.5128793654335451,
                    "person_seed_pp": [
                      [
                        -3.4722222222222223,
                        -4.166666666666667
                      ],
                      [
                        -0.14705882352941177,
                        3.9705882352941178
                      ],
                      [
                        1.6666666666666667,
                        -0.8333333333333334
                      ],
                      [
                        -0.9459459459459459,
                        2.8378378378378377
                      ],
                      [
                        -1.4864864864864864,
                        -0.6756756756756757
                      ],
                      [
                        -0.6944444444444444,
                        -0.1388888888888889
                      ],
                      [
                        1.6666666666666667,
                        -2.5
                      ],
                      [
                        -1.0526315789473684,
                        -1.3157894736842106
                      ],
                      [
                        -2.0833333333333335,
                        0.1388888888888889
                      ]
                    ],
                    "right": "Free",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 3
                  },
                  "control_reference": {
                    "by_person_pp": [
                      3.1944444444444446,
                      -1.25,
                      0.6944444444444444,
                      2.4324324324324325,
                      1.8243243243243241,
                      1.5972222222222223,
                      1.0416666666666665,
                      2.697368421052632,
                      1.1805555555555556
                    ],
                    "by_seed_pp": [
                      2.5103082959120115,
                      0.47023803989748253
                    ],
                    "fixed_trial_seed": 1040,
                    "harmed": 0,
                    "left": "Free",
                    "lost_trial_seed": 842,
                    "mean_pp": 1.490273167904747,
                    "person_seed_pp": [
                      [
                        3.75,
                        2.638888888888889
                      ],
                      [
                        1.911764705882353,
                        -4.411764705882353
                      ],
                      [
                        2.2222222222222223,
                        -0.8333333333333334
                      ],
                      [
                        5.27027027027027,
                        -0.40540540540540543
                      ],
                      [
                        3.108108108108108,
                        0.5405405405405406
                      ],
                      [
                        1.9444444444444444,
                        1.25
                      ],
                      [
                        -0.8333333333333334,
                        2.9166666666666665
                      ],
                      [
                        3.5526315789473686,
                        1.8421052631578947
                      ],
                      [
                        1.6666666666666667,
                        0.6944444444444444
                      ]
                    ],
                    "right": "Signed",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 8
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Free": {
                    "selected": {
                      "gradient_l2": 22.24001185099284,
                      "train_acc": 0.7623794231352637,
                      "train_loss": 1.9811915224306216,
                      "val_acc": 0.7647496118466957,
                      "val_ce_original": 0.5119425941106173
                    },
                    "selected_epoch_median": 77.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 28.431459569931025,
                        "train_acc": 0.7164629277746851,
                        "train_loss": 2.2511850918386913,
                        "val_acc": 0.7185259884932058,
                        "val_ce_original": 0.5624530119060153
                      },
                      "11-20": {
                        "gradient_l2": 23.314162286122638,
                        "train_acc": 0.7434936456960132,
                        "train_loss": 2.1092932307249432,
                        "val_acc": 0.7360794831664097,
                        "val_ce_original": 0.5389808736499484
                      },
                      "21-30": {
                        "gradient_l2": 22.82640488942464,
                        "train_acc": 0.7491800530161099,
                        "train_loss": 2.075817010507338,
                        "val_acc": 0.7398888855445609,
                        "val_ce_original": 0.537508266938147
                      },
                      "81-90": {
                        "gradient_l2": 18.311604181925457,
                        "train_acc": 0.7651096915072158,
                        "train_loss": 1.9618088763874388,
                        "val_acc": 0.7405939030836463,
                        "val_ce_original": 0.5401072771654568
                      },
                      "91-100": {
                        "gradient_l2": 17.69264080259535,
                        "train_acc": 0.7662919290419266,
                        "train_loss": 1.9549171959831695,
                        "val_acc": 0.7423139335384906,
                        "val_ce_original": 0.5350955625868914
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 29.396864626142715,
                      "train_acc": 0.7635749296857466,
                      "train_loss": 1.9729207859461368,
                      "val_acc": 0.7629328327172782,
                      "val_ce_original": 0.5163021076076056
                    },
                    "selected_epoch_median": 63.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.747281016243832,
                        "train_acc": 0.7210142019958119,
                        "train_loss": 2.2225908607020206,
                        "val_acc": 0.7219030960321976,
                        "val_ce_original": 0.5562001990731698
                      },
                      "11-20": {
                        "gradient_l2": 22.898608907063803,
                        "train_acc": 0.7462291523610488,
                        "train_loss": 2.084005482442666,
                        "val_acc": 0.7369011335466182,
                        "val_ce_original": 0.5360590279044231
                      },
                      "21-30": {
                        "gradient_l2": 22.277649996015764,
                        "train_acc": 0.7522171057088556,
                        "train_loss": 2.0530790658358655,
                        "val_acc": 0.7399862211807139,
                        "val_ce_original": 0.5357812996510758
                      },
                      "81-90": {
                        "gradient_l2": 17.967496161990695,
                        "train_acc": 0.7687471626480322,
                        "train_loss": 1.9341952411359928,
                        "val_acc": 0.7362495607853923,
                        "val_ce_original": 0.546173781218507
                      },
                      "91-100": {
                        "gradient_l2": 17.389613019095528,
                        "train_acc": 0.7694763147398196,
                        "train_loss": 1.9278462369514715,
                        "val_acc": 0.7351610892982223,
                        "val_ce_original": 0.5514026012951829
                      }
                    }
                  },
                  "Signed": {
                    "selected": {
                      "gradient_l2": 11.638865152994791,
                      "train_acc": 0.755201497663262,
                      "train_loss": 2.0358147414534424,
                      "val_acc": 0.7509508850118066,
                      "val_ce_original": 0.5414133489693506
                    },
                    "selected_epoch_median": 84.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 17.083036544587877,
                        "train_acc": 0.693767794964137,
                        "train_loss": 2.335323506292052,
                        "val_acc": 0.6903116634513444,
                        "val_ce_original": 0.5933928491723196
                      },
                      "11-20": {
                        "gradient_l2": 14.570890029271444,
                        "train_acc": 0.7307664307260233,
                        "train_loss": 2.1655445504433994,
                        "val_acc": 0.7181234706832575,
                        "val_ce_original": 0.5638413914951936
                      },
                      "21-30": {
                        "gradient_l2": 13.76214705573188,
                        "train_acc": 0.7407182487116426,
                        "train_loss": 2.1183259284508407,
                        "val_acc": 0.7241487438553654,
                        "val_ce_original": 0.5594728085139187
                      },
                      "81-90": {
                        "gradient_l2": 11.741094795862834,
                        "train_acc": 0.7588253183033221,
                        "train_loss": 2.0235213016935223,
                        "val_acc": 0.7377434383608358,
                        "val_ce_original": 0.548362266909164
                      },
                      "91-100": {
                        "gradient_l2": 11.404976969295078,
                        "train_acc": 0.7599950946716346,
                        "train_loss": 2.013999933533089,
                        "val_acc": 0.7390253622377414,
                        "val_ce_original": 0.5470559865410564
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": -15.681470137825421,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "Free": {
                  "accuracy_pp": 72.60467510854508,
                  "kappa": 0.45209350217090155,
                  "macro_f1": 0.7237761747761082,
                  "nll": 0.5555119941310498,
                  "parameters": 7554,
                  "recall": [
                    0.6994040996620975,
                    0.7526894025088039
                  ]
                },
                "Half": {
                  "accuracy_pp": 72.09179574311153,
                  "kappa": 0.4418359148622306,
                  "macro_f1": 0.7184334746683184,
                  "nll": 0.5654629770722049,
                  "parameters": 7554,
                  "recall": [
                    0.6934505584015388,
                    0.7483853564606919
                  ]
                },
                "Signed": {
                  "accuracy_pp": 71.11440194064033,
                  "kappa": 0.4222880388128066,
                  "macro_f1": 0.7076942772225355,
                  "nll": 0.6193917245814133,
                  "parameters": 6530,
                  "recall": [
                    0.7043935576443316,
                    0.717894481168475
                  ]
                }
              },
              "support": false
            },
            "Zhou2016": {
              "candidate_reference": {
                "by_person_pp": [
                  14.705882352941176,
                  19.0,
                  16.0,
                  10.555555555555557
                ],
                "by_seed_pp": [
                  18.248599439775912,
                  11.882119514472455
                ],
                "fixed_trial_seed": 171,
                "harmed": 0,
                "left": "Half",
                "lost_trial_seed": 47,
                "mean_pp": 15.065359477124183,
                "person_seed_pp": [
                  [
                    19.327731092436974,
                    10.084033613445378
                  ],
                  [
                    19.0,
                    19.0
                  ],
                  [
                    18.0,
                    14.0
                  ],
                  [
                    16.666666666666668,
                    4.444444444444445
                  ]
                ],
                "right": "Signed",
                "risk_pass": true,
                "severe": 0,
                "wins": 4
              },
              "controls": {
                "Free": {
                  "candidate_control": {
                    "by_person_pp": [
                      7.563025210084033,
                      4.5,
                      3.0,
                      -7.222222222222222
                    ],
                    "by_seed_pp": [
                      5.0280112044817935,
                      -1.1076097105508869
                    ],
                    "fixed_trial_seed": 65,
                    "harmed": 1,
                    "left": "Half",
                    "lost_trial_seed": 45,
                    "mean_pp": 1.9602007469654528,
                    "person_seed_pp": [
                      [
                        13.445378151260504,
                        1.680672268907563
                      ],
                      [
                        7.0,
                        2.0
                      ],
                      [
                        3.0,
                        3.0
                      ],
                      [
                        -3.3333333333333335,
                        -11.11111111111111
                      ]
                    ],
                    "right": "Free",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 3
                  },
                  "control_reference": {
                    "by_person_pp": [
                      7.142857142857143,
                      14.5,
                      13.0,
                      17.77777777777778
                    ],
                    "by_seed_pp": [
                      13.220588235294118,
                      12.989729225023343
                    ],
                    "fixed_trial_seed": 156,
                    "harmed": 0,
                    "left": "Free",
                    "lost_trial_seed": 52,
                    "mean_pp": 13.10515873015873,
                    "person_seed_pp": [
                      [
                        5.882352941176471,
                        8.403361344537815
                      ],
                      [
                        12.0,
                        17.0
                      ],
                      [
                        15.0,
                        11.0
                      ],
                      [
                        20.0,
                        15.555555555555555
                      ]
                    ],
                    "right": "Signed",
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
                  "Free": {
                    "selected": {
                      "gradient_l2": 7.205441921949387,
                      "train_acc": 0.9955237614730381,
                      "train_loss": 0.10852101689670235,
                      "val_acc": 0.8921436144327031,
                      "val_ce_original": 0.3052091933786869
                    },
                    "selected_epoch_median": 72.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 24.681505274772647,
                        "train_acc": 0.8523293381292207,
                        "train_loss": 1.3679721157997848,
                        "val_acc": 0.5157195060483871,
                        "val_ce_original": 4.198280794918538
                      },
                      "11-20": {
                        "gradient_l2": 13.032169294357299,
                        "train_acc": 0.9844802504975185,
                        "train_loss": 0.3307168821338564,
                        "val_acc": 0.7045584503615128,
                        "val_ce_original": 0.916115053370595
                      },
                      "21-30": {
                        "gradient_l2": 9.144155701994897,
                        "train_acc": 0.9944392035049396,
                        "train_loss": 0.1599791103042662,
                        "val_acc": 0.844556017102336,
                        "val_ce_original": 0.36213539727032185
                      },
                      "81-90": {
                        "gradient_l2": 5.9693266138434415,
                        "train_acc": 0.998517326238048,
                        "train_loss": 0.04387163939245511,
                        "val_acc": 0.853048960650723,
                        "val_ce_original": 0.39761781133711344
                      },
                      "91-100": {
                        "gradient_l2": 6.56298358887434,
                        "train_acc": 0.9988733582571657,
                        "train_loss": 0.04449557768530212,
                        "val_acc": 0.8475600059093438,
                        "val_ce_original": 0.41595829613506796
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 8.84945647418499,
                      "train_acc": 0.9955078846769756,
                      "train_loss": 0.10133139853132889,
                      "val_acc": 0.8897863946051168,
                      "val_ce_original": 0.35700783133506775
                    },
                    "selected_epoch_median": 41.0,
                    "spikes": {
                      "fit-Half-Zhou2016-seed1-outer2": {
                        "train_loss": [
                          81
                        ],
                        "val_ce_original": []
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 23.94899764060974,
                        "train_acc": 0.8662629768855747,
                        "train_loss": 1.281423736549914,
                        "val_acc": 0.5031439012096774,
                        "val_ce_original": 5.144368190318346
                      },
                      "11-20": {
                        "gradient_l2": 11.189110815525055,
                        "train_acc": 0.9877794025260531,
                        "train_loss": 0.28558739959262314,
                        "val_acc": 0.6470570599276974,
                        "val_ce_original": 1.6617818046361208
                      },
                      "21-30": {
                        "gradient_l2": 8.08855580687523,
                        "train_acc": 0.9951482247757403,
                        "train_loss": 0.1406360502820462,
                        "val_acc": 0.8327308120133481,
                        "val_ce_original": 0.39290716759860517
                      },
                      "81-90": {
                        "gradient_l2": 4.094877592474222,
                        "train_acc": 0.9990709277044616,
                        "train_loss": 0.032075160153908655,
                        "val_acc": 0.8306797048804226,
                        "val_ce_original": 0.43053295426070687
                      },
                      "91-100": {
                        "gradient_l2": 5.096013794839383,
                        "train_acc": 0.9988161102602426,
                        "train_loss": 0.0364547540404601,
                        "val_acc": 0.8345218645717463,
                        "val_ce_original": 0.43540412373840814
                      }
                    }
                  },
                  "Signed": {
                    "selected": {
                      "gradient_l2": 19.225767254829407,
                      "train_acc": 0.9817746100604139,
                      "train_loss": 0.32308016950264573,
                      "val_acc": 0.7720514112903225,
                      "val_ce_original": 0.7120498716831207
                    },
                    "selected_epoch_median": 82.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 16.9431095123291,
                        "train_acc": 0.721537920050751,
                        "train_loss": 2.145801120623946,
                        "val_acc": 0.5712484357619578,
                        "val_ce_original": 0.6852902211248875
                      },
                      "11-20": {
                        "gradient_l2": 19.707030737400054,
                        "train_acc": 0.8814971621937899,
                        "train_loss": 1.3246374493464828,
                        "val_acc": 0.6339339717741935,
                        "val_ce_original": 0.6468144983053208
                      },
                      "21-30": {
                        "gradient_l2": 21.758402609825133,
                        "train_acc": 0.9344403839994745,
                        "train_loss": 0.8953086424618959,
                        "val_acc": 0.668187526070634,
                        "val_ce_original": 0.6524816874414683
                      },
                      "81-90": {
                        "gradient_l2": 13.581782460212708,
                        "train_acc": 0.9884410218086956,
                        "train_loss": 0.24047083060722801,
                        "val_acc": 0.727336363320356,
                        "val_ce_original": 0.7641362361609936
                      },
                      "91-100": {
                        "gradient_l2": 12.97309347987175,
                        "train_acc": 0.9872155264800322,
                        "train_loss": 0.2229897735174745,
                        "val_acc": 0.726362842394327,
                        "val_ce_original": 0.7633148387074471
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": -14.15537738457285,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "Free": {
                  "accuracy_pp": 78.65231092436974,
                  "kappa": 0.5727051156698049,
                  "macro_f1": 0.7805467852879493,
                  "nll": 0.7231235082938758,
                  "parameters": 8258,
                  "recall": [
                    0.7438888888888889,
                    0.8285828625235405
                  ]
                },
                "Half": {
                  "accuracy_pp": 80.6125116713352,
                  "kappa": 0.6122742435858501,
                  "macro_f1": 0.8047196519629318,
                  "nll": 0.5565454278312798,
                  "parameters": 8258,
                  "recall": [
                    0.7848611111111112,
                    0.8274529190207156
                  ]
                },
                "Signed": {
                  "accuracy_pp": 65.54715219421102,
                  "kappa": 0.3106172757968715,
                  "macro_f1": 0.6484008609414602,
                  "nll": 1.1213841354491907,
                  "parameters": 7234,
                  "recall": [
                    0.6640277777777778,
                    0.6464265536723164
                  ]
                }
              },
              "support": false
            }
          },
          "disposition": "INSUFFICIENT_JOINT_SUPPORT",
          "equal_dataset_delta_pp": 4.701688099440292,
          "fit_count": 216,
          "fit_seal_sha256": "c8743fe789504da8538bbcf03ab7b86379c6f74101cec589f684ecb53709d4f9",
          "hosts_sha256": "12dbf1eacebd6b348e753c8a8180c1a802207791cf34abeeb4fcf7272fa7d90e",
          "intake_proof": {
            "analysis_receipt_sha256": "84f71b0e30f5bcbb3591f6c7ee9544cfbca81ed055ac187b1fe9746d31edb8d1",
            "artifact_manifest_sha256": "a8d4587eaf3e08168d0bbaafc541a7aa7926c780fc3462e90a7a7bab570829d9",
            "contract_sha256": "9e1e4c644a0071715d52658fdaedf71863ed9c40c2e5019b4411e38f14550e38",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-26_mvcnet_halfmap_lab10-full-w1",
            "transaction_id": "2026-12-26_mvcnet_halfmap_lab10-tx",
            "transfer_bytes": 54040962,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "round_id": "mvcnet-md5-halfmap-v1",
          "run_id": "2026-12-26_mvcnet_halfmap_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "Half",
              "outer": 5,
              "primary_acc_ties": 3,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 24,
              "seed": 0,
              "source_only_shadow_epoch": 34,
              "task_id": "fit-Half-BNCI2014002-seed0-outer5"
            },
            {
              "arm": "Signed",
              "outer": 3,
              "primary_acc_ties": 3,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 43,
              "seed": 0,
              "source_only_shadow_epoch": 99,
              "task_id": "fit-Signed-BNCI2014004-seed0-outer3"
            },
            {
              "arm": "Free",
              "outer": 6,
              "primary_acc_ties": 3,
              "primary_ce_tiebreaks": 0,
              "primary_epoch": 32,
              "seed": 1,
              "source_only_shadow_epoch": 42,
              "task_id": "fit-Free-BNCI2014002-seed1-outer6"
            },
            {
              "arm": "Half",
              "outer": 11,
              "primary_acc_ties": 3,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 78,
              "seed": 1,
              "source_only_shadow_epoch": 70,
              "task_id": "fit-Half-BNCI2014002-seed1-outer11"
            }
          ],
          "supporting_datasets": 1,
          "transaction_id": "2026-12-26_mvcnet_halfmap_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "INSUFFICIENT_JOINT_SUPPORT",
        "round_id": "mvcnet-md5-halfmap-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-halfmap-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-halfmap-v1",
      "round_id": "mvcnet-md5-halfmap-v1",
      "run": {
        "bundle_id": "2026-12-26_mvcnet_halfmap_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 7.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 444,
        "recorded_at": "2026-12-26T10:39:16.282534+00:00",
        "round_id": "mvcnet-md5-halfmap-v1",
        "run_prefix": "2026-12-26_mvcnet_halfmap_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-26T10:44:37.849347+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-26_mvcnet_halfmap_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-26T10:45:31.006382+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-26_mvcnet_halfmap_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-26T10:46:31.701856+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-26_mvcnet_halfmap_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "9e1e4c644a0071715d52658fdaedf71863ed9c40c2e5019b4411e38f14550e38",
                "execution_seconds": 54.37585210800171,
                "queue_seconds": 1.4723174571990967,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-26_mvcnet_halfmap_lab10-full-w1",
                "transaction_id": "2026-12-26_mvcnet_halfmap_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 55.848169565200806
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-26T11:43:00.440554+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-26_mvcnet_halfmap_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "9e1e4c644a0071715d52658fdaedf71863ed9c40c2e5019b4411e38f14550e38",
                "execution_seconds": 3438.740578889847,
                "queue_seconds": 5.969677925109863,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-26_mvcnet_halfmap_lab10-full-w1",
                "transaction_id": "2026-12-26_mvcnet_halfmap_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3444.7102568149567
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-26T12:47:26.167085+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-26_mvcnet_halfmap_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "9e1e4c644a0071715d52658fdaedf71863ed9c40c2e5019b4411e38f14550e38",
                "execution_seconds": 6831.21025967598,
                "queue_seconds": 5.969677925109863,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-26_mvcnet_halfmap_lab10-full-w1",
                "transaction_id": "2026-12-26_mvcnet_halfmap_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 6837.1799376010895
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-26T13:00:41.175572+00:00",
            "result": {
              "analysis_receipt_sha256": "84f71b0e30f5bcbb3591f6c7ee9544cfbca81ed055ac187b1fe9746d31edb8d1",
              "artifact_manifest_sha256": "a8d4587eaf3e08168d0bbaafc541a7aa7926c780fc3462e90a7a7bab570829d9",
              "contract_sha256": "9e1e4c644a0071715d52658fdaedf71863ed9c40c2e5019b4411e38f14550e38",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-26_mvcnet_halfmap_lab10-full-w1",
              "transaction_id": "2026-12-26_mvcnet_halfmap_lab10-tx",
              "transfer_bytes": 54040962,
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
        "mvcnet_multidataset_v5_analysis": {
          "check_count": 216,
          "contract_sha256": "71ea211bb18bf3e24b5b275607e2757c401e1fc7e62e6847732ef2e39ede6f45",
          "datasets": {
            "BNCI2014001": {
              "candidate_reference": {
                "by_person_pp": [
                  -0.2604166666666667,
                  -4.427083333333334,
                  -1.128472222222222,
                  -0.26041666666666674,
                  3.3854166666666665,
                  0.9548611111111109,
                  -0.9548611111111112,
                  -4.427083333333334,
                  -3.4722222222222223
                ],
                "by_seed_pp": [
                  -0.13503086419753102,
                  -2.2183641975308643
                ],
                "fixed_trial_seed": 771,
                "harmed": 0,
                "left": "Axis",
                "lost_trial_seed": 893,
                "mean_pp": -1.1766975308641976,
                "person_seed_pp": [
                  [
                    0.5208333333333334,
                    -1.0416666666666667
                  ],
                  [
                    -3.125,
                    -5.729166666666667
                  ],
                  [
                    -2.6041666666666665,
                    0.3472222222222222
                  ],
                  [
                    -3.8194444444444446,
                    3.298611111111111
                  ],
                  [
                    6.25,
                    0.5208333333333334
                  ],
                  [
                    5.555555555555555,
                    -3.6458333333333335
                  ],
                  [
                    1.7361111111111112,
                    -3.6458333333333335
                  ],
                  [
                    -6.597222222222222,
                    -2.2569444444444446
                  ],
                  [
                    0.8680555555555556,
                    -7.8125
                  ]
                ],
                "right": "Half",
                "risk_pass": true,
                "severe": 0,
                "wins": 2
              },
              "controls": {
                "Sensor": {
                  "candidate_control": {
                    "by_person_pp": [
                      3.298611111111111,
                      -1.7361111111111112,
                      0.2604166666666665,
                      -1.8229166666666665,
                      2.34375,
                      -1.909722222222222,
                      0.3472222222222223,
                      -0.607638888888889,
                      -2.2569444444444446
                    ],
                    "by_seed_pp": [
                      -0.21219135802469133,
                      -0.25077160493827166
                    ],
                    "fixed_trial_seed": 746,
                    "harmed": 0,
                    "left": "Axis",
                    "lost_trial_seed": 770,
                    "mean_pp": -0.2314814814814815,
                    "person_seed_pp": [
                      [
                        6.597222222222222,
                        0.0
                      ],
                      [
                        0.3472222222222222,
                        -3.8194444444444446
                      ],
                      [
                        -1.9097222222222223,
                        2.4305555555555554
                      ],
                      [
                        -4.340277777777778,
                        0.6944444444444444
                      ],
                      [
                        -1.7361111111111112,
                        6.423611111111111
                      ],
                      [
                        -2.6041666666666665,
                        -1.2152777777777777
                      ],
                      [
                        2.2569444444444446,
                        -1.5625
                      ],
                      [
                        -1.0416666666666667,
                        -0.1736111111111111
                      ],
                      [
                        0.5208333333333334,
                        -5.034722222222222
                      ]
                    ],
                    "right": "Sensor",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 4
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -3.559027777777778,
                      -2.6909722222222223,
                      -1.3888888888888888,
                      1.5625,
                      1.0416666666666665,
                      2.864583333333333,
                      -1.3020833333333335,
                      -3.8194444444444446,
                      -1.2152777777777777
                    ],
                    "by_seed_pp": [
                      0.0771604938271605,
                      -1.9675925925925928
                    ],
                    "fixed_trial_seed": 806,
                    "harmed": 0,
                    "left": "Sensor",
                    "lost_trial_seed": 904,
                    "mean_pp": -0.9452160493827163,
                    "person_seed_pp": [
                      [
                        -6.076388888888889,
                        -1.0416666666666667
                      ],
                      [
                        -3.4722222222222223,
                        -1.9097222222222223
                      ],
                      [
                        -0.6944444444444444,
                        -2.0833333333333335
                      ],
                      [
                        0.5208333333333334,
                        2.6041666666666665
                      ],
                      [
                        7.986111111111111,
                        -5.902777777777778
                      ],
                      [
                        8.159722222222221,
                        -2.4305555555555554
                      ],
                      [
                        -0.5208333333333334,
                        -2.0833333333333335
                      ],
                      [
                        -5.555555555555555,
                        -2.0833333333333335
                      ],
                      [
                        0.3472222222222222,
                        -2.7777777777777777
                      ]
                    ],
                    "right": "Half",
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
                  "Axis": {
                    "selected": {
                      "gradient_l2": 37.40177896287706,
                      "train_acc": 0.8039402173913044,
                      "train_loss": 2.0419838841847535,
                      "val_acc": 0.7665828544061303,
                      "val_ce_original": 0.6405903331659458
                    },
                    "selected_epoch_median": 65.0,
                    "spikes": {
                      "fit-Axis-BNCI2014001-seed0-outer3": {
                        "train_loss": [],
                        "val_ce_original": [
                          64
                        ]
                      },
                      "fit-Axis-BNCI2014001-seed1-outer0": {
                        "train_loss": [],
                        "val_ce_original": [
                          62,
                          80,
                          99
                        ]
                      },
                      "fit-Axis-BNCI2014001-seed1-outer1": {
                        "train_loss": [],
                        "val_ce_original": [
                          65,
                          67,
                          69,
                          88,
                          91
                        ]
                      },
                      "fit-Axis-BNCI2014001-seed1-outer3": {
                        "train_loss": [],
                        "val_ce_original": [
                          84,
                          88,
                          93,
                          97
                        ]
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 44.15060796737671,
                        "train_acc": 0.6091530797101449,
                        "train_loss": 3.8011126506488444,
                        "val_acc": 0.6252514367816091,
                        "val_ce_original": 0.922865033260098
                      },
                      "11-20": {
                        "gradient_l2": 44.98594858381483,
                        "train_acc": 0.7276449275362319,
                        "train_loss": 2.8026465454206617,
                        "val_acc": 0.7117756226053641,
                        "val_ce_original": 0.7398664274811745
                      },
                      "21-30": {
                        "gradient_l2": 43.406265078650584,
                        "train_acc": 0.7602596618357488,
                        "train_loss": 2.4903341580282223,
                        "val_acc": 0.7307650862068966,
                        "val_ce_original": 0.6969499556996204
                      },
                      "81-90": {
                        "gradient_l2": 34.100852828555645,
                        "train_acc": 0.8184390096618357,
                        "train_loss": 1.901107595438473,
                        "val_acc": 0.6966774425287356,
                        "val_ce_original": 0.9385076572994391
                      },
                      "91-100": {
                        "gradient_l2": 38.417872227562796,
                        "train_acc": 0.8223007246376812,
                        "train_loss": 1.866994348767845,
                        "val_acc": 0.6830340038314177,
                        "val_ce_original": 1.0512351786979923
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 37.25376319885254,
                      "train_acc": 0.8260718599033816,
                      "train_loss": 1.8346545508423984,
                      "val_acc": 0.7747246168582377,
                      "val_ce_original": 0.6260049163191408
                    },
                    "selected_epoch_median": 73.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 45.03954439163208,
                        "train_acc": 0.6133484299516908,
                        "train_loss": 3.751425830306221,
                        "val_acc": 0.621264367816092,
                        "val_ce_original": 0.9399307081986356
                      },
                      "11-20": {
                        "gradient_l2": 45.544182766808404,
                        "train_acc": 0.738822463768116,
                        "train_loss": 2.6944327657135965,
                        "val_acc": 0.7139427681992336,
                        "val_ce_original": 0.729615737343276
                      },
                      "21-30": {
                        "gradient_l2": 44.556015502081976,
                        "train_acc": 0.7725558574879225,
                        "train_loss": 2.3717548885107953,
                        "val_acc": 0.7342313218390806,
                        "val_ce_original": 0.6880465057381877
                      },
                      "81-90": {
                        "gradient_l2": 36.18765081829494,
                        "train_acc": 0.8311065821256038,
                        "train_loss": 1.7799352779070996,
                        "val_acc": 0.7263290229885058,
                        "val_ce_original": 0.787674780294851
                      },
                      "91-100": {
                        "gradient_l2": 38.4392876095242,
                        "train_acc": 0.8339160628019324,
                        "train_loss": 1.7480945974873856,
                        "val_acc": 0.7160680076628352,
                        "val_ce_original": 0.8383627846837043
                      }
                    }
                  },
                  "Sensor": {
                    "selected": {
                      "gradient_l2": 41.010420375400116,
                      "train_acc": 0.7989281400966184,
                      "train_loss": 2.0963767183466433,
                      "val_acc": 0.7656848659003832,
                      "val_ce_original": 0.6571130260273262
                    },
                    "selected_epoch_median": 68.0,
                    "spikes": {
                      "fit-Sensor-BNCI2014001-seed0-outer3": {
                        "train_loss": [],
                        "val_ce_original": [
                          82
                        ]
                      },
                      "fit-Sensor-BNCI2014001-seed0-outer4": {
                        "train_loss": [],
                        "val_ce_original": [
                          74,
                          84
                        ]
                      },
                      "fit-Sensor-BNCI2014001-seed1-outer3": {
                        "train_loss": [],
                        "val_ce_original": [
                          62
                        ]
                      },
                      "fit-Sensor-BNCI2014001-seed1-outer5": {
                        "train_loss": [],
                        "val_ce_original": [
                          65,
                          75,
                          94
                        ]
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 43.37517419391209,
                        "train_acc": 0.6021437198067632,
                        "train_loss": 3.8576474319815173,
                        "val_acc": 0.6156010536398467,
                        "val_ce_original": 0.9452777773914514
                      },
                      "11-20": {
                        "gradient_l2": 44.50461719301011,
                        "train_acc": 0.7208695652173912,
                        "train_loss": 2.8719631938413643,
                        "val_acc": 0.7006465517241379,
                        "val_ce_original": 0.7699154417161589
                      },
                      "21-30": {
                        "gradient_l2": 41.79835357666016,
                        "train_acc": 0.752806461352657,
                        "train_loss": 2.561833435068642,
                        "val_acc": 0.7197916666666666,
                        "val_ce_original": 0.7300068831167839
                      },
                      "81-90": {
                        "gradient_l2": 33.118980132208925,
                        "train_acc": 0.8106944444444445,
                        "train_loss": 1.979091228807338,
                        "val_acc": 0.7010715996168583,
                        "val_ce_original": 0.8775369398792585
                      },
                      "91-100": {
                        "gradient_l2": 36.97989377975463,
                        "train_acc": 0.814735809178744,
                        "train_loss": 1.9484389448531287,
                        "val_acc": 0.6819743773946361,
                        "val_ce_original": 0.9754419942752077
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
                "Axis": {
                  "accuracy_pp": 61.16898148148149,
                  "kappa": 0.4822530864197532,
                  "macro_f1": 0.5949098206010852,
                  "nll": 1.214959438034809,
                  "parameters": 11844,
                  "recall": [
                    0.5817901234567902,
                    0.620756172839506,
                    0.6203703703703702,
                    0.6238425925925927
                  ]
                },
                "Half": {
                  "accuracy_pp": 62.34567901234568,
                  "kappa": 0.4979423868312757,
                  "macro_f1": 0.610205494799996,
                  "nll": 1.198593784941459,
                  "parameters": 11844,
                  "recall": [
                    0.6234567901234568,
                    0.6589506172839507,
                    0.5837191358024691,
                    0.6277006172839507
                  ]
                },
                "Sensor": {
                  "accuracy_pp": 61.40046296296297,
                  "kappa": 0.4853395061728396,
                  "macro_f1": 0.5997955009142991,
                  "nll": 1.1944794795930604,
                  "parameters": 11844,
                  "recall": [
                    0.5702160493827162,
                    0.6307870370370371,
                    0.6246141975308641,
                    0.6304012345679012
                  ]
                }
              },
              "support": false
            },
            "BNCI2014002": {
              "candidate_reference": {
                "by_person_pp": [
                  0.625,
                  -4.375,
                  3.4375,
                  -3.4375,
                  -2.5,
                  1.25,
                  -0.3125,
                  -5.3125,
                  2.8125,
                  -1.25,
                  -5.9375,
                  -8.75,
                  -0.625,
                  0.0
                ],
                "by_seed_pp": [
                  -1.9642857142857142,
                  -1.5178571428571428
                ],
                "fixed_trial_seed": 296,
                "harmed": 3,
                "left": "Axis",
                "lost_trial_seed": 374,
                "mean_pp": -1.7410714285714286,
                "person_seed_pp": [
                  [
                    5.0,
                    -3.75
                  ],
                  [
                    -5.0,
                    -3.75
                  ],
                  [
                    5.625,
                    1.25
                  ],
                  [
                    -3.125,
                    -3.75
                  ],
                  [
                    -4.375,
                    -0.625
                  ],
                  [
                    2.5,
                    0.0
                  ],
                  [
                    1.25,
                    -1.875
                  ],
                  [
                    -8.125,
                    -2.5
                  ],
                  [
                    6.875,
                    -1.25
                  ],
                  [
                    -5.0,
                    2.5
                  ],
                  [
                    -9.375,
                    -2.5
                  ],
                  [
                    -10.625,
                    -6.875
                  ],
                  [
                    -4.375,
                    3.125
                  ],
                  [
                    1.25,
                    -1.25
                  ]
                ],
                "right": "Half",
                "risk_pass": false,
                "severe": 0,
                "wins": 4
              },
              "controls": {
                "Sensor": {
                  "candidate_control": {
                    "by_person_pp": [
                      0.0,
                      -4.0625,
                      -1.875,
                      -5.0,
                      0.3125,
                      1.875,
                      1.25,
                      -3.4375,
                      -0.625,
                      0.0,
                      -5.625,
                      -0.625,
                      3.75,
                      -2.5
                    ],
                    "by_seed_pp": [
                      -1.3839285714285714,
                      -0.9821428571428571
                    ],
                    "fixed_trial_seed": 325,
                    "harmed": 2,
                    "left": "Axis",
                    "lost_trial_seed": 378,
                    "mean_pp": -1.1830357142857142,
                    "person_seed_pp": [
                      [
                        -1.25,
                        1.25
                      ],
                      [
                        -6.25,
                        -1.875
                      ],
                      [
                        -7.5,
                        3.75
                      ],
                      [
                        -7.5,
                        -2.5
                      ],
                      [
                        2.5,
                        -1.875
                      ],
                      [
                        1.25,
                        2.5
                      ],
                      [
                        4.375,
                        -1.875
                      ],
                      [
                        -3.75,
                        -3.125
                      ],
                      [
                        0.625,
                        -1.875
                      ],
                      [
                        -1.25,
                        1.25
                      ],
                      [
                        -5.625,
                        -5.625
                      ],
                      [
                        -1.25,
                        0.0
                      ],
                      [
                        4.375,
                        3.125
                      ],
                      [
                        1.875,
                        -6.875
                      ]
                    ],
                    "right": "Sensor",
                    "risk_pass": false,
                    "severe": 0,
                    "wins": 4
                  },
                  "control_reference": {
                    "by_person_pp": [
                      0.625,
                      -0.3125,
                      5.3125,
                      1.5625,
                      -2.8125,
                      -0.625,
                      -1.5625,
                      -1.875,
                      3.4375,
                      -1.25,
                      -0.3125,
                      -8.125,
                      -4.375,
                      2.5
                    ],
                    "by_seed_pp": [
                      -0.5803571428571429,
                      -0.5357142857142857
                    ],
                    "fixed_trial_seed": 362,
                    "harmed": 1,
                    "left": "Sensor",
                    "lost_trial_seed": 387,
                    "mean_pp": -0.5580357142857143,
                    "person_seed_pp": [
                      [
                        6.25,
                        -5.0
                      ],
                      [
                        1.25,
                        -1.875
                      ],
                      [
                        13.125,
                        -2.5
                      ],
                      [
                        4.375,
                        -1.25
                      ],
                      [
                        -6.875,
                        1.25
                      ],
                      [
                        1.25,
                        -2.5
                      ],
                      [
                        -3.125,
                        0.0
                      ],
                      [
                        -4.375,
                        0.625
                      ],
                      [
                        6.25,
                        0.625
                      ],
                      [
                        -3.75,
                        1.25
                      ],
                      [
                        -3.75,
                        3.125
                      ],
                      [
                        -9.375,
                        -6.875
                      ],
                      [
                        -8.75,
                        0.0
                      ],
                      [
                        -0.625,
                        5.625
                      ]
                    ],
                    "right": "Half",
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
                  "Axis": {
                    "selected": {
                      "gradient_l2": 23.01261101450239,
                      "train_acc": 0.8670157967032968,
                      "train_loss": 1.2344235635393268,
                      "val_acc": 0.7985061813186815,
                      "val_ce_original": 0.5324763914532199
                    },
                    "selected_epoch_median": 64.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 26.613197462899343,
                        "train_acc": 0.7402794471153846,
                        "train_loss": 2.0885561346680253,
                        "val_acc": 0.6846583104395604,
                        "val_ce_original": 0.9968413731425392
                      },
                      "11-20": {
                        "gradient_l2": 25.385087364060535,
                        "train_acc": 0.8093513907967033,
                        "train_loss": 1.6607710569278225,
                        "val_acc": 0.7535542582417584,
                        "val_ce_original": 0.5418253317779425
                      },
                      "21-30": {
                        "gradient_l2": 25.30669775690351,
                        "train_acc": 0.8295222355769231,
                        "train_loss": 1.5088200763932298,
                        "val_acc": 0.7614955357142856,
                        "val_ce_original": 0.5357770227846138
                      },
                      "81-90": {
                        "gradient_l2": 21.67753739697593,
                        "train_acc": 0.8822158310439561,
                        "train_loss": 1.1064126114637314,
                        "val_acc": 0.7693252060439562,
                        "val_ce_original": 0.5828541798289029
                      },
                      "91-100": {
                        "gradient_l2": 21.00207496711186,
                        "train_acc": 0.8874399038461539,
                        "train_loss": 1.0623206449038052,
                        "val_acc": 0.7652730082417583,
                        "val_ce_original": 0.6085375562462272
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 22.505739552634104,
                      "train_acc": 0.8762877747252747,
                      "train_loss": 1.1637023541216667,
                      "val_acc": 0.8045157967032966,
                      "val_ce_original": 0.5238200765179128
                    },
                    "selected_epoch_median": 60.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.741098935263494,
                        "train_acc": 0.7501523866758243,
                        "train_loss": 2.0230232944937194,
                        "val_acc": 0.6740985576923075,
                        "val_ce_original": 1.411787345937016
                      },
                      "11-20": {
                        "gradient_l2": 27.89811353002276,
                        "train_acc": 0.8182692307692305,
                        "train_loss": 1.5929100259483513,
                        "val_acc": 0.7422046703296703,
                        "val_ce_original": 0.5816083559196213
                      },
                      "21-30": {
                        "gradient_l2": 26.19614872932434,
                        "train_acc": 0.8402665693681318,
                        "train_loss": 1.431259904302411,
                        "val_acc": 0.759314903846154,
                        "val_ce_original": 0.5572423836862553
                      },
                      "81-90": {
                        "gradient_l2": 22.484664876120434,
                        "train_acc": 0.8922390109890111,
                        "train_loss": 1.0188719772662105,
                        "val_acc": 0.7672991071428571,
                        "val_ce_original": 0.6246154473448288
                      },
                      "91-100": {
                        "gradient_l2": 20.947620919772557,
                        "train_acc": 0.8984396462912088,
                        "train_loss": 0.9678859479029428,
                        "val_acc": 0.7648609203296705,
                        "val_ce_original": 0.6515319512928931
                      }
                    }
                  },
                  "Sensor": {
                    "selected": {
                      "gradient_l2": 21.564170326505387,
                      "train_acc": 0.864955357142857,
                      "train_loss": 1.242319011098736,
                      "val_acc": 0.7984203296703297,
                      "val_ce_original": 0.5224739711123462
                    },
                    "selected_epoch_median": 55.5,
                    "spikes": {
                      "fit-Sensor-BNCI2014002-seed0-outer1": {
                        "train_loss": [],
                        "val_ce_original": [
                          79,
                          88
                        ]
                      },
                      "fit-Sensor-BNCI2014002-seed1-outer8": {
                        "train_loss": [],
                        "val_ce_original": [
                          81,
                          84
                        ]
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 26.91380743980407,
                        "train_acc": 0.7459263392857142,
                        "train_loss": 2.056183582945512,
                        "val_acc": 0.6787774725274726,
                        "val_ce_original": 1.0904498574533024
                      },
                      "11-20": {
                        "gradient_l2": 25.064858583041598,
                        "train_acc": 0.8137405563186813,
                        "train_loss": 1.6356183471751735,
                        "val_acc": 0.7370106456043956,
                        "val_ce_original": 0.5933400514858718
                      },
                      "21-30": {
                        "gradient_l2": 24.067581837517878,
                        "train_acc": 0.8335679945054945,
                        "train_loss": 1.4918675406539177,
                        "val_acc": 0.7565247252747253,
                        "val_ce_original": 0.5527475858145222
                      },
                      "81-90": {
                        "gradient_l2": 20.54593924794878,
                        "train_acc": 0.8808851304945053,
                        "train_loss": 1.1200594166068587,
                        "val_acc": 0.7549107142857142,
                        "val_ce_original": 0.6510386898505445
                      },
                      "91-100": {
                        "gradient_l2": 20.066640833445962,
                        "train_acc": 0.8869376717032967,
                        "train_loss": 1.0691420883144978,
                        "val_acc": 0.7601820054945055,
                        "val_ce_original": 0.6221548603049346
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
                "Axis": {
                  "accuracy_pp": 70.15625,
                  "kappa": 0.4031249999999999,
                  "macro_f1": 0.6865260895610844,
                  "nll": 0.7698881533404592,
                  "parameters": 8322,
                  "recall": [
                    0.7267857142857143,
                    0.6763392857142857
                  ]
                },
                "Half": {
                  "accuracy_pp": 71.89732142857143,
                  "kappa": 0.43794642857142857,
                  "macro_f1": 0.7019476461838066,
                  "nll": 0.7509438829795767,
                  "parameters": 8322,
                  "recall": [
                    0.7379464285714283,
                    0.7
                  ]
                },
                "Sensor": {
                  "accuracy_pp": 71.33928571428571,
                  "kappa": 0.42678571428571427,
                  "macro_f1": 0.6958673331442311,
                  "nll": 0.7811276675039727,
                  "parameters": 8322,
                  "recall": [
                    0.692857142857143,
                    0.7339285714285714
                  ]
                }
              },
              "support": false
            },
            "BNCI2014004": {
              "candidate_reference": {
                "by_person_pp": [
                  2.2222222222222223,
                  -1.1029411764705883,
                  0.9722222222222222,
                  -2.5,
                  0.06756756756756754,
                  -1.3888888888888888,
                  -0.5555555555555556,
                  -1.3157894736842106,
                  0.48611111111111116
                ],
                "by_seed_pp": [
                  -0.0652794177045983,
                  -0.6269543537345394
                ],
                "fixed_trial_seed": 665,
                "harmed": 0,
                "left": "Axis",
                "lost_trial_seed": 711,
                "mean_pp": -0.3461168857195689,
                "person_seed_pp": [
                  [
                    1.5277777777777777,
                    2.9166666666666665
                  ],
                  [
                    -0.7352941176470589,
                    -1.4705882352941178
                  ],
                  [
                    0.9722222222222222,
                    0.9722222222222222
                  ],
                  [
                    -1.6216216216216217,
                    -3.3783783783783785
                  ],
                  [
                    -0.5405405405405406,
                    0.6756756756756757
                  ],
                  [
                    0.2777777777777778,
                    -3.0555555555555554
                  ],
                  [
                    0.6944444444444444,
                    -1.8055555555555556
                  ],
                  [
                    -1.5789473684210527,
                    -1.0526315789473684
                  ],
                  [
                    0.4166666666666667,
                    0.5555555555555556
                  ]
                ],
                "right": "Half",
                "risk_pass": true,
                "severe": 0,
                "wins": 4
              },
              "controls": {
                "Sensor": {
                  "candidate_control": {
                    "by_person_pp": [
                      0.5555555555555556,
                      0.8823529411764706,
                      1.3194444444444444,
                      -1.7567567567567568,
                      1.4864864864864864,
                      2.1527777777777777,
                      1.4583333333333335,
                      -1.8421052631578947,
                      0.06944444444444445
                    ],
                    "by_seed_pp": [
                      1.3990086577805878,
                      -0.43777911037972966
                    ],
                    "fixed_trial_seed": 849,
                    "harmed": 0,
                    "left": "Axis",
                    "lost_trial_seed": 789,
                    "mean_pp": 0.48061477370042904,
                    "person_seed_pp": [
                      [
                        0.5555555555555556,
                        0.5555555555555556
                      ],
                      [
                        2.5,
                        -0.7352941176470589
                      ],
                      [
                        4.027777777777778,
                        -1.3888888888888888
                      ],
                      [
                        -2.2972972972972974,
                        -1.2162162162162162
                      ],
                      [
                        2.7027027027027026,
                        0.2702702702702703
                      ],
                      [
                        3.888888888888889,
                        0.4166666666666667
                      ],
                      [
                        3.4722222222222223,
                        -0.5555555555555556
                      ],
                      [
                        -1.8421052631578947,
                        -1.8421052631578947
                      ],
                      [
                        -0.4166666666666667,
                        0.5555555555555556
                      ]
                    ],
                    "right": "Sensor",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 7
                  },
                  "control_reference": {
                    "by_person_pp": [
                      1.6666666666666667,
                      -1.9852941176470589,
                      -0.3472222222222221,
                      -0.7432432432432433,
                      -1.418918918918919,
                      -3.541666666666667,
                      -2.013888888888889,
                      0.5263157894736842,
                      0.4166666666666667
                    ],
                    "by_seed_pp": [
                      -1.4642880754851857,
                      -0.18917524335480995
                    ],
                    "fixed_trial_seed": 776,
                    "harmed": 0,
                    "left": "Sensor",
                    "lost_trial_seed": 882,
                    "mean_pp": -0.8267316594199979,
                    "person_seed_pp": [
                      [
                        0.9722222222222222,
                        2.361111111111111
                      ],
                      [
                        -3.235294117647059,
                        -0.7352941176470589
                      ],
                      [
                        -3.0555555555555554,
                        2.361111111111111
                      ],
                      [
                        0.6756756756756757,
                        -2.1621621621621623
                      ],
                      [
                        -3.2432432432432434,
                        0.40540540540540543
                      ],
                      [
                        -3.611111111111111,
                        -3.4722222222222223
                      ],
                      [
                        -2.7777777777777777,
                        -1.25
                      ],
                      [
                        0.2631578947368421,
                        0.7894736842105263
                      ],
                      [
                        0.8333333333333334,
                        0.0
                      ]
                    ],
                    "right": "Half",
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
                  "Axis": {
                    "selected": {
                      "gradient_l2": 18.530535221099854,
                      "train_acc": 0.7630186878729341,
                      "train_loss": 1.973850249743907,
                      "val_acc": 0.7671413183037722,
                      "val_ce_original": 0.507632051367625
                    },
                    "selected_epoch_median": 68.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 28.10263415442573,
                        "train_acc": 0.7202417513279048,
                        "train_loss": 2.228889910925767,
                        "val_acc": 0.7245672354698729,
                        "val_ce_original": 0.552608051404231
                      },
                      "11-20": {
                        "gradient_l2": 23.41062609354655,
                        "train_acc": 0.7464964458531693,
                        "train_loss": 2.087465096504358,
                        "val_acc": 0.7400185977431818,
                        "val_ce_original": 0.5325485146093129
                      },
                      "21-30": {
                        "gradient_l2": 22.753633483250937,
                        "train_acc": 0.7520068704288393,
                        "train_loss": 2.050530566007363,
                        "val_acc": 0.7439028269965005,
                        "val_ce_original": 0.5304146974523629
                      },
                      "81-90": {
                        "gradient_l2": 17.60463702413771,
                        "train_acc": 0.7687006408369967,
                        "train_loss": 1.9359698113131527,
                        "val_acc": 0.7438870475205139,
                        "val_ce_original": 0.5310409292583538
                      },
                      "91-100": {
                        "gradient_l2": 18.240161079830596,
                        "train_acc": 0.7696885544525812,
                        "train_loss": 1.9289097367534025,
                        "val_acc": 0.740945212995756,
                        "val_ce_original": 0.538872071546566
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 29.396864626142715,
                      "train_acc": 0.7635749296857466,
                      "train_loss": 1.9729207859461368,
                      "val_acc": 0.7629328327172782,
                      "val_ce_original": 0.5163021076076056
                    },
                    "selected_epoch_median": 63.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.747281016243832,
                        "train_acc": 0.7210142019958119,
                        "train_loss": 2.2225908607020206,
                        "val_acc": 0.7219030960321976,
                        "val_ce_original": 0.5562001990731698
                      },
                      "11-20": {
                        "gradient_l2": 22.898608907063803,
                        "train_acc": 0.7462291523610488,
                        "train_loss": 2.084005482442666,
                        "val_acc": 0.7369011335466182,
                        "val_ce_original": 0.5360590279044231
                      },
                      "21-30": {
                        "gradient_l2": 22.277649996015764,
                        "train_acc": 0.7522171057088556,
                        "train_loss": 2.0530790658358655,
                        "val_acc": 0.7399862211807139,
                        "val_ce_original": 0.5357812996510758
                      },
                      "81-90": {
                        "gradient_l2": 17.967496161990695,
                        "train_acc": 0.7687471626480322,
                        "train_loss": 1.9341952411359928,
                        "val_acc": 0.7362495607853923,
                        "val_ce_original": 0.546173781218507
                      },
                      "91-100": {
                        "gradient_l2": 17.389613019095528,
                        "train_acc": 0.7694763147398196,
                        "train_loss": 1.9278462369514715,
                        "val_acc": 0.7351610892982223,
                        "val_ce_original": 0.5514026012951829
                      }
                    }
                  },
                  "Sensor": {
                    "selected": {
                      "gradient_l2": 21.072550985548233,
                      "train_acc": 0.7634326153506144,
                      "train_loss": 1.9710245744457364,
                      "val_acc": 0.7663794763315833,
                      "val_ce_original": 0.5167787026146776
                    },
                    "selected_epoch_median": 72.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 28.035402107238767,
                        "train_acc": 0.7191406714507528,
                        "train_loss": 2.235632274974482,
                        "val_acc": 0.7197940656174864,
                        "val_ce_original": 0.5591114436092897
                      },
                      "11-20": {
                        "gradient_l2": 23.491689825057982,
                        "train_acc": 0.7447524264253402,
                        "train_loss": 2.0942482140504293,
                        "val_acc": 0.7384816217783617,
                        "val_ce_original": 0.5352034056531368
                      },
                      "21-30": {
                        "gradient_l2": 22.861562940809463,
                        "train_acc": 0.7513651920890108,
                        "train_loss": 2.0599765788576647,
                        "val_acc": 0.7422122981737889,
                        "val_ce_original": 0.5333675787002913
                      },
                      "81-90": {
                        "gradient_l2": 18.98319829834832,
                        "train_acc": 0.7669799760665007,
                        "train_loss": 1.948150823235451,
                        "val_acc": 0.7408631928325332,
                        "val_ce_original": 0.5376634744076448
                      },
                      "91-100": {
                        "gradient_l2": 20.404554584291247,
                        "train_acc": 0.7673757110114959,
                        "train_loss": 1.9417946975613316,
                        "val_acc": 0.7423819838802113,
                        "val_ce_original": 0.5373533002027662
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
                "Axis": {
                  "accuracy_pp": 71.74567885739197,
                  "kappa": 0.43491357714783924,
                  "macro_f1": 0.7139459890246979,
                  "nll": 0.5711392941928772,
                  "parameters": 7554,
                  "recall": [
                    0.7050137598899209,
                    0.7298998172579184
                  ]
                },
                "Half": {
                  "accuracy_pp": 72.09179574311153,
                  "kappa": 0.4418359148622306,
                  "macro_f1": 0.7184334746683184,
                  "nll": 0.5654629770722049,
                  "parameters": 7554,
                  "recall": [
                    0.6934505584015388,
                    0.7483853564606919
                  ]
                },
                "Sensor": {
                  "accuracy_pp": 71.26506408369153,
                  "kappa": 0.42530128167383074,
                  "macro_f1": 0.7073343741882961,
                  "nll": 0.5822808870384613,
                  "parameters": 7554,
                  "recall": [
                    0.7046599876450238,
                    0.7206412940288071
                  ]
                }
              },
              "support": false
            },
            "Zhou2016": {
              "candidate_reference": {
                "by_person_pp": [
                  -5.882352941176471,
                  -2.5,
                  -1.0,
                  -0.5555555555555556
                ],
                "by_seed_pp": [
                  -3.5140056022408968,
                  -1.4549486461251167
                ],
                "fixed_trial_seed": 28,
                "harmed": 1,
                "left": "Axis",
                "lost_trial_seed": 50,
                "mean_pp": -2.4844771241830066,
                "person_seed_pp": [
                  [
                    -6.722689075630252,
                    -5.042016806722689
                  ],
                  [
                    -5.0,
                    0.0
                  ],
                  [
                    1.0,
                    -3.0
                  ],
                  [
                    -3.3333333333333335,
                    2.2222222222222223
                  ]
                ],
                "right": "Half",
                "risk_pass": true,
                "severe": 0,
                "wins": 0
              },
              "controls": {
                "Sensor": {
                  "candidate_control": {
                    "by_person_pp": [
                      4.201680672268908,
                      11.5,
                      0.0,
                      -6.111111111111112
                    ],
                    "by_seed_pp": [
                      2.9185340802987865,
                      1.876750700280112
                    ],
                    "fixed_trial_seed": 76,
                    "harmed": 1,
                    "left": "Axis",
                    "lost_trial_seed": 54,
                    "mean_pp": 2.397642390289449,
                    "person_seed_pp": [
                      [
                        7.563025210084033,
                        0.8403361344537815
                      ],
                      [
                        10.0,
                        13.0
                      ],
                      [
                        3.0,
                        -3.0
                      ],
                      [
                        -8.88888888888889,
                        -3.3333333333333335
                      ]
                    ],
                    "right": "Sensor",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 2
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -10.084033613445378,
                      -14.0,
                      -1.0,
                      5.555555555555555
                    ],
                    "by_seed_pp": [
                      -6.432539682539682,
                      -3.331699346405229
                    ],
                    "fixed_trial_seed": 42,
                    "harmed": 2,
                    "left": "Sensor",
                    "lost_trial_seed": 86,
                    "mean_pp": -4.882119514472455,
                    "person_seed_pp": [
                      [
                        -14.285714285714286,
                        -5.882352941176471
                      ],
                      [
                        -15.0,
                        -13.0
                      ],
                      [
                        -2.0,
                        0.0
                      ],
                      [
                        5.555555555555555,
                        5.555555555555555
                      ]
                    ],
                    "right": "Half",
                    "risk_pass": false,
                    "severe": 2,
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
                  "Axis": {
                    "selected": {
                      "gradient_l2": 9.796580389142036,
                      "train_acc": 0.997974741865195,
                      "train_loss": 0.08126439875923097,
                      "val_acc": 0.8880983210511679,
                      "val_ce_original": 0.3519658148288727
                    },
                    "selected_epoch_median": 59.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 25.130426251888274,
                        "train_acc": 0.8475585354203108,
                        "train_loss": 1.4022454187273978,
                        "val_acc": 0.5287626442575084,
                        "val_ce_original": 3.505344025045633
                      },
                      "11-20": {
                        "gradient_l2": 13.629866349697114,
                        "train_acc": 0.9824087563267663,
                        "train_loss": 0.36097373375669123,
                        "val_acc": 0.7088661881256952,
                        "val_ce_original": 0.9628937263041735
                      },
                      "21-30": {
                        "gradient_l2": 9.226434385776521,
                        "train_acc": 0.993270182863736,
                        "train_loss": 0.17392299422062932,
                        "val_acc": 0.8286622723164627,
                        "val_ce_original": 0.37467401642352344
                      },
                      "81-90": {
                        "gradient_l2": 5.508275477588176,
                        "train_acc": 0.9983050810195641,
                        "train_loss": 0.04672342978883535,
                        "val_acc": 0.8435136262513905,
                        "val_ce_original": 0.415017512626946
                      },
                      "91-100": {
                        "gradient_l2": 6.924611015617847,
                        "train_acc": 0.9981386800497108,
                        "train_loss": 0.05158519578981213,
                        "val_acc": 0.8307409708704115,
                        "val_ce_original": 0.42830368466675284
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 8.84945647418499,
                      "train_acc": 0.9955078846769756,
                      "train_loss": 0.10133139853132889,
                      "val_acc": 0.8897863946051168,
                      "val_ce_original": 0.35700783133506775
                    },
                    "selected_epoch_median": 41.0,
                    "spikes": {
                      "fit-Half-Zhou2016-seed1-outer2": {
                        "train_loss": [
                          81
                        ],
                        "val_ce_original": []
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 23.94899764060974,
                        "train_acc": 0.8662629768855747,
                        "train_loss": 1.281423736549914,
                        "val_acc": 0.5031439012096774,
                        "val_ce_original": 5.144368190318346
                      },
                      "11-20": {
                        "gradient_l2": 11.189110815525055,
                        "train_acc": 0.9877794025260531,
                        "train_loss": 0.28558739959262314,
                        "val_acc": 0.6470570599276974,
                        "val_ce_original": 1.6617818046361208
                      },
                      "21-30": {
                        "gradient_l2": 8.08855580687523,
                        "train_acc": 0.9951482247757403,
                        "train_loss": 0.1406360502820462,
                        "val_acc": 0.8327308120133481,
                        "val_ce_original": 0.39290716759860517
                      },
                      "81-90": {
                        "gradient_l2": 4.094877592474222,
                        "train_acc": 0.9990709277044616,
                        "train_loss": 0.032075160153908655,
                        "val_acc": 0.8306797048804226,
                        "val_ce_original": 0.43053295426070687
                      },
                      "91-100": {
                        "gradient_l2": 5.096013794839383,
                        "train_acc": 0.9988161102602426,
                        "train_loss": 0.0364547540404601,
                        "val_acc": 0.8345218645717463,
                        "val_ce_original": 0.43540412373840814
                      }
                    }
                  },
                  "Sensor": {
                    "selected": {
                      "gradient_l2": 6.661775231361389,
                      "train_acc": 0.9949532147774648,
                      "train_loss": 0.0884659513249062,
                      "val_acc": 0.88831340378198,
                      "val_ce_original": 0.3613630812615156
                    },
                    "selected_epoch_median": 46.5,
                    "spikes": {
                      "fit-Sensor-Zhou2016-seed1-outer1": {
                        "train_loss": [
                          91
                        ],
                        "val_ce_original": []
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 24.036833500862123,
                        "train_acc": 0.8589328030004407,
                        "train_loss": 1.318784921988845,
                        "val_acc": 0.512367691532258,
                        "val_ce_original": 4.316944505646825
                      },
                      "11-20": {
                        "gradient_l2": 12.274594688415526,
                        "train_acc": 0.9859111159471468,
                        "train_loss": 0.30865817209705715,
                        "val_acc": 0.674223095105673,
                        "val_ce_original": 1.2311762105673552
                      },
                      "21-30": {
                        "gradient_l2": 8.661006510257721,
                        "train_acc": 0.9953504246700775,
                        "train_loss": 0.14899960185866803,
                        "val_acc": 0.8426589439655173,
                        "val_ce_original": 0.3775640042498708
                      },
                      "81-90": {
                        "gradient_l2": 4.980506013333797,
                        "train_acc": 0.9990429345862315,
                        "train_loss": 0.03679850228945725,
                        "val_acc": 0.8467296562152391,
                        "val_ce_original": 0.41321556400507686
                      },
                      "91-100": {
                        "gradient_l2": 5.388428232818843,
                        "train_acc": 0.998874849273089,
                        "train_loss": 0.03909079010190908,
                        "val_acc": 0.8399428184093437,
                        "val_ce_original": 0.42903258837759495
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
                "Axis": {
                  "accuracy_pp": 78.1280345471522,
                  "kappa": 0.5626591185405004,
                  "macro_f1": 0.7796897758375598,
                  "nll": 0.6311001367496958,
                  "parameters": 8258,
                  "recall": [
                    0.7280555555555555,
                    0.8347080979284369
                  ]
                },
                "Half": {
                  "accuracy_pp": 80.6125116713352,
                  "kappa": 0.6122742435858501,
                  "macro_f1": 0.8047196519629318,
                  "nll": 0.5565454278312798,
                  "parameters": 8258,
                  "recall": [
                    0.7848611111111112,
                    0.8274529190207156
                  ]
                },
                "Sensor": {
                  "accuracy_pp": 75.73039215686275,
                  "kappa": 0.5142988691392504,
                  "macro_f1": 0.7445379349232545,
                  "nll": 0.7506576852882426,
                  "parameters": 8258,
                  "recall": [
                    0.6918055555555556,
                    0.8222975517890773
                  ]
                }
              },
              "support": false
            }
          },
          "disposition": "RISK_STOP",
          "equal_dataset_delta_pp": -1.4370907423345503,
          "fit_count": 216,
          "fit_seal_sha256": "e71956ea597aaf6090adf6938887373be737fc7ebb3ddabc61b7bf9c6a4c1e4e",
          "hosts_sha256": "12dbf1eacebd6b348e753c8a8180c1a802207791cf34abeeb4fcf7272fa7d90e",
          "intake_proof": {
            "analysis_receipt_sha256": "9e540644c2fdb6fdd7231c0fc659d8f737f1121a0ec9897ca0190161e3fb90d4",
            "artifact_manifest_sha256": "d74a840d0b853dfd9c5525e9819ea40fe988bb8ad46f089b9e27657ff9242c8d",
            "contract_sha256": "71ea211bb18bf3e24b5b275607e2757c401e1fc7e62e6847732ef2e39ede6f45",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-full-w1",
            "transaction_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-tx",
            "transfer_bytes": 54313017,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "round_id": "mvcnet-md5-axisgain-v1-repair1",
          "run_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "Half",
              "outer": 5,
              "primary_acc_ties": 3,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 24,
              "seed": 0,
              "source_only_shadow_epoch": 34,
              "task_id": "fit-Half-BNCI2014002-seed0-outer5"
            },
            {
              "arm": "Half",
              "outer": 11,
              "primary_acc_ties": 3,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 78,
              "seed": 1,
              "source_only_shadow_epoch": 70,
              "task_id": "fit-Half-BNCI2014002-seed1-outer11"
            }
          ],
          "supporting_datasets": 0,
          "transaction_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-tx"
        },
        "next_training_authorized": false,
        "reason": "RISK_STOP",
        "round_id": "mvcnet-md5-axisgain-v1-repair1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-axisgain-v1-repair1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-axisgain-v1-repair1",
      "round_id": "mvcnet-md5-axisgain-v1-repair1",
      "run": {
        "bundle_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 7.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 444,
        "recorded_at": "2026-12-26T16:55:23.609359+00:00",
        "round_id": "mvcnet-md5-axisgain-v1-repair1",
        "run_prefix": "2026-12-27_mvcnet_axisgain_lab10_repair1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-27T04:45:35.971632+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-27T04:46:22.541801+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T04:47:26.625858+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "71ea211bb18bf3e24b5b275607e2757c401e1fc7e62e6847732ef2e39ede6f45",
                "execution_seconds": 60.33946490287781,
                "queue_seconds": 0.9640862941741943,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-full-w1",
                "transaction_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 61.303551197052
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T05:16:25.908650+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "71ea211bb18bf3e24b5b275607e2757c401e1fc7e62e6847732ef2e39ede6f45",
                "execution_seconds": 1797.8460838794708,
                "queue_seconds": 2.778092622756958,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-full-w1",
                "transaction_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1800.6241765022278
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T05:29:28.197519+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "71ea211bb18bf3e24b5b275607e2757c401e1fc7e62e6847732ef2e39ede6f45",
                "execution_seconds": 2324.985331058502,
                "queue_seconds": 2.778092622756958,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-full-w1",
                "transaction_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2327.763423681259
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-27T05:37:54.325853+00:00",
            "result": {
              "analysis_receipt_sha256": "9e540644c2fdb6fdd7231c0fc659d8f737f1121a0ec9897ca0190161e3fb90d4",
              "artifact_manifest_sha256": "d74a840d0b853dfd9c5525e9819ea40fe988bb8ad46f089b9e27657ff9242c8d",
              "contract_sha256": "71ea211bb18bf3e24b5b275607e2757c401e1fc7e62e6847732ef2e39ede6f45",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-full-w1",
              "transaction_id": "2026-12-27_mvcnet_axisgain_lab10_repair1-tx",
              "transfer_bytes": 54313017,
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
        "mvcnet_multidataset_v5_analysis": {
          "check_count": 216,
          "contract_sha256": "edb8447f8d6b73b8157cbc621a7a381d294521f8c894266e891c14f730cb81bf",
          "datasets": {
            "BNCI2014001": {
              "candidate_reference": {
                "by_person_pp": [
                  0.26041666666666674,
                  -9.114583333333332,
                  -0.6944444444444444,
                  -1.3020833333333333,
                  -6.597222222222222,
                  -6.25,
                  -6.857638888888889,
                  -8.59375,
                  -1.996527777777778
                ],
                "by_seed_pp": [
                  -3.7808641975308643,
                  -5.362654320987654
                ],
                "fixed_trial_seed": 928,
                "harmed": 5,
                "left": "Clock",
                "lost_trial_seed": 1402,
                "mean_pp": -4.5717592592592595,
                "person_seed_pp": [
                  [
                    -1.2152777777777777,
                    1.7361111111111112
                  ],
                  [
                    -7.986111111111111,
                    -10.243055555555555
                  ],
                  [
                    -2.7777777777777777,
                    1.3888888888888888
                  ],
                  [
                    -3.125,
                    0.5208333333333334
                  ],
                  [
                    -6.597222222222222,
                    -6.597222222222222
                  ],
                  [
                    -2.4305555555555554,
                    -10.069444444444445
                  ],
                  [
                    -6.25,
                    -7.465277777777778
                  ],
                  [
                    -6.597222222222222,
                    -10.590277777777779
                  ],
                  [
                    2.951388888888889,
                    -6.944444444444445
                  ]
                ],
                "right": "Half",
                "risk_pass": false,
                "severe": 0,
                "wins": 1
              },
              "controls": {
                "Uniform": {
                  "candidate_control": {
                    "by_person_pp": [
                      2.8645833333333335,
                      -1.0416666666666667,
                      1.1284722222222223,
                      1.6493055555555556,
                      -2.951388888888889,
                      0.08680555555555558,
                      0.1736111111111111,
                      -1.3888888888888888,
                      0.6944444444444444
                    ],
                    "by_seed_pp": [
                      0.19290123456790123,
                      0.07716049382716052
                    ],
                    "fixed_trial_seed": 993,
                    "harmed": 0,
                    "left": "Clock",
                    "lost_trial_seed": 979,
                    "mean_pp": 0.13503086419753094,
                    "person_seed_pp": [
                      [
                        -0.5208333333333334,
                        6.25
                      ],
                      [
                        -0.1736111111111111,
                        -1.9097222222222223
                      ],
                      [
                        0.6944444444444444,
                        1.5625
                      ],
                      [
                        0.0,
                        3.298611111111111
                      ],
                      [
                        -0.5208333333333334,
                        -5.381944444444445
                      ],
                      [
                        -0.6944444444444444,
                        0.8680555555555556
                      ],
                      [
                        -0.3472222222222222,
                        0.6944444444444444
                      ],
                      [
                        -0.1736111111111111,
                        -2.6041666666666665
                      ],
                      [
                        3.4722222222222223,
                        -2.0833333333333335
                      ]
                    ],
                    "right": "Uniform",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 6
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -2.604166666666667,
                      -8.072916666666668,
                      -1.8229166666666667,
                      -2.951388888888889,
                      -3.6458333333333335,
                      -6.336805555555555,
                      -7.03125,
                      -7.204861111111111,
                      -2.690972222222222
                    ],
                    "by_seed_pp": [
                      -3.973765432098766,
                      -5.439814814814816
                    ],
                    "fixed_trial_seed": 950,
                    "harmed": 4,
                    "left": "Uniform",
                    "lost_trial_seed": 1438,
                    "mean_pp": -4.70679012345679,
                    "person_seed_pp": [
                      [
                        -0.6944444444444444,
                        -4.513888888888889
                      ],
                      [
                        -7.8125,
                        -8.333333333333334
                      ],
                      [
                        -3.4722222222222223,
                        -0.1736111111111111
                      ],
                      [
                        -3.125,
                        -2.7777777777777777
                      ],
                      [
                        -6.076388888888889,
                        -1.2152777777777777
                      ],
                      [
                        -1.7361111111111112,
                        -10.9375
                      ],
                      [
                        -5.902777777777778,
                        -8.159722222222221
                      ],
                      [
                        -6.423611111111111,
                        -7.986111111111111
                      ],
                      [
                        -0.5208333333333334,
                        -4.861111111111111
                      ]
                    ],
                    "right": "Half",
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
                  "Clock": {
                    "selected": {
                      "gradient_l2": 30.48818514082167,
                      "train_acc": 0.7649758454106279,
                      "train_loss": 2.4321576610378832,
                      "val_acc": 0.7568247126436782,
                      "val_ce_original": 0.6520010249482261
                    },
                    "selected_epoch_median": 95.0,
                    "spikes": {
                      "fit-Clock-BNCI2014001-seed0-outer3": {
                        "train_loss": [],
                        "val_ce_original": [
                          99
                        ]
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 29.213300662570532,
                        "train_acc": 0.6061730072463768,
                        "train_loss": 3.799380616803736,
                        "val_acc": 0.62919061302682,
                        "val_ce_original": 0.9142901498962333
                      },
                      "11-20": {
                        "gradient_l2": 31.534426922268338,
                        "train_acc": 0.6840021135265701,
                        "train_loss": 3.163710622243954,
                        "val_acc": 0.6886613984674329,
                        "val_ce_original": 0.7854483288747294
                      },
                      "21-30": {
                        "gradient_l2": 31.756128321753604,
                        "train_acc": 0.7089855072463768,
                        "train_loss": 2.9542027508276174,
                        "val_acc": 0.6964559386973179,
                        "val_ce_original": 0.7683589315855944
                      },
                      "81-90": {
                        "gradient_l2": 28.124074480268693,
                        "train_acc": 0.7621376811594203,
                        "train_loss": 2.445266697267463,
                        "val_acc": 0.7292564655172414,
                        "val_ce_original": 0.7017221338991766
                      },
                      "91-100": {
                        "gradient_l2": 31.080538039737277,
                        "train_acc": 0.7657457729468599,
                        "train_loss": 2.409229314852492,
                        "val_acc": 0.7286937260536398,
                        "val_ce_original": 0.7134370472585715
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 37.25376319885254,
                      "train_acc": 0.8260718599033816,
                      "train_loss": 1.8346545508423984,
                      "val_acc": 0.7747246168582377,
                      "val_ce_original": 0.6260049163191408
                    },
                    "selected_epoch_median": 73.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 45.03954439163208,
                        "train_acc": 0.6133484299516908,
                        "train_loss": 3.751425830306221,
                        "val_acc": 0.621264367816092,
                        "val_ce_original": 0.9399307081986356
                      },
                      "11-20": {
                        "gradient_l2": 45.544182766808404,
                        "train_acc": 0.738822463768116,
                        "train_loss": 2.6944327657135965,
                        "val_acc": 0.7139427681992336,
                        "val_ce_original": 0.729615737343276
                      },
                      "21-30": {
                        "gradient_l2": 44.556015502081976,
                        "train_acc": 0.7725558574879225,
                        "train_loss": 2.3717548885107953,
                        "val_acc": 0.7342313218390806,
                        "val_ce_original": 0.6880465057381877
                      },
                      "81-90": {
                        "gradient_l2": 36.18765081829494,
                        "train_acc": 0.8311065821256038,
                        "train_loss": 1.7799352779070996,
                        "val_acc": 0.7263290229885058,
                        "val_ce_original": 0.787674780294851
                      },
                      "91-100": {
                        "gradient_l2": 38.4392876095242,
                        "train_acc": 0.8339160628019324,
                        "train_loss": 1.7480945974873856,
                        "val_acc": 0.7160680076628352,
                        "val_ce_original": 0.8383627846837043
                      }
                    }
                  },
                  "Uniform": {
                    "selected": {
                      "gradient_l2": 29.219921112060547,
                      "train_acc": 0.7451690821256037,
                      "train_loss": 2.5925966626839623,
                      "val_acc": 0.7443127394636015,
                      "val_ce_original": 0.6889571631396258
                    },
                    "selected_epoch_median": 88.5,
                    "spikes": {
                      "fit-Uniform-BNCI2014001-seed0-outer8": {
                        "train_loss": [],
                        "val_ce_original": [
                          29
                        ]
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 30.74250283771091,
                        "train_acc": 0.5861518719806763,
                        "train_loss": 3.9722904968535766,
                        "val_acc": 0.6112966954022989,
                        "val_ce_original": 0.9623626117463466
                      },
                      "11-20": {
                        "gradient_l2": 32.69954356087579,
                        "train_acc": 0.6704996980676329,
                        "train_loss": 3.301188907381219,
                        "val_acc": 0.6756764846743294,
                        "val_ce_original": 0.8206744915909236
                      },
                      "21-30": {
                        "gradient_l2": 33.69727324379815,
                        "train_acc": 0.6942330917874396,
                        "train_loss": 3.078782945448868,
                        "val_acc": 0.6819264846743294,
                        "val_ce_original": 0.8121372854820004
                      },
                      "81-90": {
                        "gradient_l2": 28.730626085069446,
                        "train_acc": 0.750486111111111,
                        "train_loss": 2.561979146535826,
                        "val_acc": 0.7141822318007663,
                        "val_ce_original": 0.7385804494222005
                      },
                      "91-100": {
                        "gradient_l2": 31.63451902601454,
                        "train_acc": 0.7527732487922705,
                        "train_loss": 2.5280624701373875,
                        "val_acc": 0.7211027298850574,
                        "val_ce_original": 0.7201572077583384
                      }
                    }
                  }
                }
              },
              "direction": false,
              "parameter_saving_pct": 22.15467747382641,
              "reversal": true,
              "risk_pass": false,
              "summary": {
                "Clock": {
                  "accuracy_pp": 57.773919753086425,
                  "kappa": 0.4369855967078189,
                  "macro_f1": 0.5585870821410883,
                  "nll": 1.2353973655448116,
                  "parameters": 9220,
                  "recall": [
                    0.599922839506173,
                    0.5675154320987654,
                    0.5389660493827161,
                    0.6045524691358025
                  ]
                },
                "Half": {
                  "accuracy_pp": 62.34567901234568,
                  "kappa": 0.4979423868312757,
                  "macro_f1": 0.610205494799996,
                  "nll": 1.198593784941459,
                  "parameters": 11844,
                  "recall": [
                    0.6234567901234568,
                    0.6589506172839507,
                    0.5837191358024691,
                    0.6277006172839507
                  ]
                },
                "Uniform": {
                  "accuracy_pp": 57.63888888888888,
                  "kappa": 0.43518518518518523,
                  "macro_f1": 0.5562769072547284,
                  "nll": 1.2010990413661995,
                  "parameters": 9220,
                  "recall": [
                    0.5601851851851852,
                    0.5979938271604939,
                    0.5358796296296295,
                    0.6114969135802469
                  ]
                }
              },
              "support": false
            },
            "BNCI2014002": {
              "candidate_reference": {
                "by_person_pp": [
                  -2.5,
                  3.75,
                  8.125,
                  -1.875,
                  1.25,
                  2.1875,
                  -1.875,
                  -4.0625,
                  1.5625,
                  -2.1875,
                  2.5,
                  5.9375,
                  -0.3125,
                  0.0
                ],
                "by_seed_pp": [
                  0.35714285714285715,
                  1.4285714285714286
                ],
                "fixed_trial_seed": 357,
                "harmed": 0,
                "left": "Clock",
                "lost_trial_seed": 317,
                "mean_pp": 0.8928571428571429,
                "person_seed_pp": [
                  [
                    -1.25,
                    -3.75
                  ],
                  [
                    3.75,
                    3.75
                  ],
                  [
                    11.25,
                    5.0
                  ],
                  [
                    -2.5,
                    -1.25
                  ],
                  [
                    0.0,
                    2.5
                  ],
                  [
                    3.125,
                    1.25
                  ],
                  [
                    -2.5,
                    -1.25
                  ],
                  [
                    -7.5,
                    -0.625
                  ],
                  [
                    3.75,
                    -0.625
                  ],
                  [
                    -3.75,
                    -0.625
                  ],
                  [
                    -3.75,
                    8.75
                  ],
                  [
                    3.75,
                    8.125
                  ],
                  [
                    -1.25,
                    0.625
                  ],
                  [
                    1.875,
                    -1.875
                  ]
                ],
                "right": "Half",
                "risk_pass": true,
                "severe": 0,
                "wins": 7
              },
              "controls": {
                "Uniform": {
                  "candidate_control": {
                    "by_person_pp": [
                      -2.8125,
                      5.0,
                      2.1875,
                      -3.75,
                      6.5625,
                      -1.5625,
                      -4.0625,
                      -3.75,
                      -0.3125,
                      -3.4375,
                      0.625,
                      2.8125,
                      -1.5625,
                      2.1875
                    ],
                    "by_seed_pp": [
                      -1.3839285714285714,
                      1.1160714285714286
                    ],
                    "fixed_trial_seed": 270,
                    "harmed": 0,
                    "left": "Clock",
                    "lost_trial_seed": 276,
                    "mean_pp": -0.13392857142857142,
                    "person_seed_pp": [
                      [
                        -5.0,
                        -0.625
                      ],
                      [
                        6.875,
                        3.125
                      ],
                      [
                        -0.625,
                        5.0
                      ],
                      [
                        -6.25,
                        -1.25
                      ],
                      [
                        4.375,
                        8.75
                      ],
                      [
                        -4.375,
                        1.25
                      ],
                      [
                        -4.375,
                        -3.75
                      ],
                      [
                        -8.125,
                        0.625
                      ],
                      [
                        -1.875,
                        1.25
                      ],
                      [
                        -3.125,
                        -3.75
                      ],
                      [
                        -5.0,
                        6.25
                      ],
                      [
                        5.0,
                        0.625
                      ],
                      [
                        -3.75,
                        0.625
                      ],
                      [
                        6.875,
                        -2.5
                      ]
                    ],
                    "right": "Uniform",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 6
                  },
                  "control_reference": {
                    "by_person_pp": [
                      0.3125,
                      -1.25,
                      5.9375,
                      1.875,
                      -5.3125,
                      3.75,
                      2.1875,
                      -0.3125,
                      1.875,
                      1.25,
                      1.875,
                      3.125,
                      1.25,
                      -2.1875
                    ],
                    "by_seed_pp": [
                      1.7410714285714286,
                      0.3125
                    ],
                    "fixed_trial_seed": 337,
                    "harmed": 1,
                    "left": "Uniform",
                    "lost_trial_seed": 291,
                    "mean_pp": 1.0267857142857142,
                    "person_seed_pp": [
                      [
                        3.75,
                        -3.125
                      ],
                      [
                        -3.125,
                        0.625
                      ],
                      [
                        11.875,
                        0.0
                      ],
                      [
                        3.75,
                        0.0
                      ],
                      [
                        -4.375,
                        -6.25
                      ],
                      [
                        7.5,
                        0.0
                      ],
                      [
                        1.875,
                        2.5
                      ],
                      [
                        0.625,
                        -1.25
                      ],
                      [
                        5.625,
                        -1.875
                      ],
                      [
                        -0.625,
                        3.125
                      ],
                      [
                        1.25,
                        2.5
                      ],
                      [
                        -1.25,
                        7.5
                      ],
                      [
                        2.5,
                        0.0
                      ],
                      [
                        -5.0,
                        0.625
                      ]
                    ],
                    "right": "Half",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 10
                  }
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Clock": {
                    "selected": {
                      "gradient_l2": 18.58754587173462,
                      "train_acc": 0.8717591002747251,
                      "train_loss": 1.1735772269849594,
                      "val_acc": 0.8118131868131868,
                      "val_ce_original": 0.4971325744931795
                    },
                    "selected_epoch_median": 77.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 23.67293519633157,
                        "train_acc": 0.7630623282967033,
                        "train_loss": 1.933795391023159,
                        "val_acc": 0.6774381868131868,
                        "val_ce_original": 1.3529299470310918
                      },
                      "11-20": {
                        "gradient_l2": 24.151419155938292,
                        "train_acc": 0.8274016998626373,
                        "train_loss": 1.530083781112354,
                        "val_acc": 0.7483688186813187,
                        "val_ce_original": 0.5632381408342294
                      },
                      "21-30": {
                        "gradient_l2": 21.825148286138255,
                        "train_acc": 0.8400476476648352,
                        "train_loss": 1.420536748835674,
                        "val_acc": 0.759632554945055,
                        "val_ce_original": 0.5428252048714429
                      },
                      "81-90": {
                        "gradient_l2": 19.17160551207406,
                        "train_acc": 0.8802090487637365,
                        "train_loss": 1.1197873923640984,
                        "val_acc": 0.7761761675824176,
                        "val_ce_original": 0.5595693563814371
                      },
                      "91-100": {
                        "gradient_l2": 17.85984299182892,
                        "train_acc": 0.8847827953296703,
                        "train_loss": 1.074786838099033,
                        "val_acc": 0.7789234203296703,
                        "val_ce_original": 0.5551595903210798
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 22.505739552634104,
                      "train_acc": 0.8762877747252747,
                      "train_loss": 1.1637023541216667,
                      "val_acc": 0.8045157967032966,
                      "val_ce_original": 0.5238200765179128
                    },
                    "selected_epoch_median": 60.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.741098935263494,
                        "train_acc": 0.7501523866758243,
                        "train_loss": 2.0230232944937194,
                        "val_acc": 0.6740985576923075,
                        "val_ce_original": 1.411787345937016
                      },
                      "11-20": {
                        "gradient_l2": 27.89811353002276,
                        "train_acc": 0.8182692307692305,
                        "train_loss": 1.5929100259483513,
                        "val_acc": 0.7422046703296703,
                        "val_ce_original": 0.5816083559196213
                      },
                      "21-30": {
                        "gradient_l2": 26.19614872932434,
                        "train_acc": 0.8402665693681318,
                        "train_loss": 1.431259904302411,
                        "val_acc": 0.759314903846154,
                        "val_ce_original": 0.5572423836862553
                      },
                      "81-90": {
                        "gradient_l2": 22.484664876120434,
                        "train_acc": 0.8922390109890111,
                        "train_loss": 1.0188719772662105,
                        "val_acc": 0.7672991071428571,
                        "val_ce_original": 0.6246154473448288
                      },
                      "91-100": {
                        "gradient_l2": 20.947620919772557,
                        "train_acc": 0.8984396462912088,
                        "train_loss": 0.9678859479029428,
                        "val_acc": 0.7648609203296705,
                        "val_ce_original": 0.6515319512928931
                      }
                    }
                  },
                  "Uniform": {
                    "selected": {
                      "gradient_l2": 18.733308826174056,
                      "train_acc": 0.8718234890109889,
                      "train_loss": 1.1814941270174562,
                      "val_acc": 0.8113839285714287,
                      "val_ce_original": 0.49691646899647857
                    },
                    "selected_epoch_median": 60.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 23.394710326194765,
                        "train_acc": 0.7655520260989013,
                        "train_loss": 1.9167694725833098,
                        "val_acc": 0.6778159340659341,
                        "val_ce_original": 1.3716423419589288
                      },
                      "11-20": {
                        "gradient_l2": 23.732991286686488,
                        "train_acc": 0.8281614869505493,
                        "train_loss": 1.515087088836091,
                        "val_acc": 0.7493389423076923,
                        "val_ce_original": 0.5570461869771991
                      },
                      "21-30": {
                        "gradient_l2": 22.06263117449624,
                        "train_acc": 0.8425931490384616,
                        "train_loss": 1.403900899918197,
                        "val_acc": 0.7603880494505496,
                        "val_ce_original": 0.5493948986259649
                      },
                      "81-90": {
                        "gradient_l2": 18.426841119357515,
                        "train_acc": 0.8821857829670331,
                        "train_loss": 1.0983690207025834,
                        "val_acc": 0.7735662774725275,
                        "val_ce_original": 0.5762188679101514
                      },
                      "91-100": {
                        "gradient_l2": 17.795947303090777,
                        "train_acc": 0.8872038118131867,
                        "train_loss": 1.0516119538059274,
                        "val_acc": 0.7801425137362638,
                        "val_ce_original": 0.567089335821873
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": 18.457101658255226,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "Clock": {
                  "accuracy_pp": 72.79017857142857,
                  "kappa": 0.4558035714285714,
                  "macro_f1": 0.7092913081237091,
                  "nll": 0.7365524286596484,
                  "parameters": 6786,
                  "recall": [
                    0.753125,
                    0.7026785714285715
                  ]
                },
                "Half": {
                  "accuracy_pp": 71.89732142857143,
                  "kappa": 0.43794642857142857,
                  "macro_f1": 0.7019476461838066,
                  "nll": 0.7509438829795767,
                  "parameters": 8322,
                  "recall": [
                    0.7379464285714283,
                    0.7
                  ]
                },
                "Uniform": {
                  "accuracy_pp": 72.92410714285714,
                  "kappa": 0.4584821428571429,
                  "macro_f1": 0.7092924361054099,
                  "nll": 0.7005174376624289,
                  "parameters": 6786,
                  "recall": [
                    0.7366071428571427,
                    0.7218749999999999
                  ]
                }
              },
              "support": false
            },
            "BNCI2014004": {
              "candidate_reference": {
                "by_person_pp": [
                  2.986111111111111,
                  -2.8676470588235294,
                  -1.25,
                  4.121621621621622,
                  0.7432432432432432,
                  1.5972222222222223,
                  -0.06944444444444453,
                  -1.1842105263157894,
                  0.6944444444444444
                ],
                "by_seed_pp": [
                  0.16795045819813623,
                  0.892347455814948
                ],
                "fixed_trial_seed": 881,
                "harmed": 0,
                "left": "Clock",
                "lost_trial_seed": 809,
                "mean_pp": 0.5301489570065422,
                "person_seed_pp": [
                  [
                    3.4722222222222223,
                    2.5
                  ],
                  [
                    -3.3823529411764706,
                    -2.3529411764705883
                  ],
                  [
                    -2.5,
                    0.0
                  ],
                  [
                    3.918918918918919,
                    4.324324324324325
                  ],
                  [
                    1.2162162162162162,
                    0.2702702702702703
                  ],
                  [
                    0.0,
                    3.1944444444444446
                  ],
                  [
                    -1.6666666666666667,
                    1.5277777777777777
                  ],
                  [
                    -0.6578947368421053,
                    -1.7105263157894737
                  ],
                  [
                    1.1111111111111112,
                    0.2777777777777778
                  ]
                ],
                "right": "Half",
                "risk_pass": true,
                "severe": 0,
                "wins": 5
              },
              "controls": {
                "Uniform": {
                  "candidate_control": {
                    "by_person_pp": [
                      4.236111111111111,
                      0.9558823529411765,
                      1.9444444444444444,
                      0.9459459459459459,
                      -0.5405405405405406,
                      2.013888888888889,
                      1.0416666666666665,
                      4.407894736842105,
                      1.6666666666666667
                    ],
                    "by_seed_pp": [
                      1.8853515538242058,
                      1.8195285068350084
                    ],
                    "fixed_trial_seed": 950,
                    "harmed": 0,
                    "left": "Clock",
                    "lost_trial_seed": 707,
                    "mean_pp": 1.8524400303296074,
                    "person_seed_pp": [
                      [
                        4.305555555555555,
                        4.166666666666667
                      ],
                      [
                        0.4411764705882353,
                        1.4705882352941178
                      ],
                      [
                        2.361111111111111,
                        1.5277777777777777
                      ],
                      [
                        0.5405405405405406,
                        1.3513513513513513
                      ],
                      [
                        0.5405405405405406,
                        -1.6216216216216217
                      ],
                      [
                        0.9722222222222222,
                        3.0555555555555554
                      ],
                      [
                        -0.8333333333333334,
                        2.9166666666666665
                      ],
                      [
                        6.973684210526316,
                        1.8421052631578947
                      ],
                      [
                        1.6666666666666667,
                        1.6666666666666667
                      ]
                    ],
                    "right": "Uniform",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 8
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -1.25,
                      -3.823529411764706,
                      -3.194444444444444,
                      3.1756756756756754,
                      1.2837837837837838,
                      -0.41666666666666663,
                      -1.1111111111111112,
                      -5.592105263157895,
                      -0.9722222222222222
                    ],
                    "by_seed_pp": [
                      -1.7174010956260697,
                      -0.9271810510200604
                    ],
                    "fixed_trial_seed": 997,
                    "harmed": 1,
                    "left": "Uniform",
                    "lost_trial_seed": 1168,
                    "mean_pp": -1.3222910733230653,
                    "person_seed_pp": [
                      [
                        -0.8333333333333334,
                        -1.6666666666666667
                      ],
                      [
                        -3.823529411764706,
                        -3.823529411764706
                      ],
                      [
                        -4.861111111111111,
                        -1.5277777777777777
                      ],
                      [
                        3.3783783783783785,
                        2.972972972972973
                      ],
                      [
                        0.6756756756756757,
                        1.8918918918918919
                      ],
                      [
                        -0.9722222222222222,
                        0.1388888888888889
                      ],
                      [
                        -0.8333333333333334,
                        -1.3888888888888888
                      ],
                      [
                        -7.631578947368421,
                        -3.5526315789473686
                      ],
                      [
                        -0.5555555555555556,
                        -1.3888888888888888
                      ]
                    ],
                    "right": "Half",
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
                  "Clock": {
                    "selected": {
                      "gradient_l2": 12.815612898932564,
                      "train_acc": 0.7583324141239357,
                      "train_loss": 1.9816858476362071,
                      "val_acc": 0.7694968391751742,
                      "val_ce_original": 0.5019666524948897
                    },
                    "selected_epoch_median": 63.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 19.554961665471396,
                        "train_acc": 0.7255040954186214,
                        "train_loss": 2.1561122902351326,
                        "val_acc": 0.738683203804956,
                        "val_ce_original": 0.5269457832937351
                      },
                      "11-20": {
                        "gradient_l2": 15.123864075872635,
                        "train_acc": 0.7481769039347406,
                        "train_loss": 2.0371260798411654,
                        "val_acc": 0.7511935997120065,
                        "val_ce_original": 0.5096790057249352
                      },
                      "21-30": {
                        "gradient_l2": 14.227485148111978,
                        "train_acc": 0.7524745088102239,
                        "train_loss": 2.011288625893129,
                        "val_acc": 0.7530810230836666,
                        "val_ce_original": 0.5082297309671538
                      },
                      "81-90": {
                        "gradient_l2": 12.004647750324672,
                        "train_acc": 0.7627354445114376,
                        "train_loss": 1.954250302284568,
                        "val_acc": 0.7506419396523095,
                        "val_ce_original": 0.5137778254614355
                      },
                      "91-100": {
                        "gradient_l2": 12.050232768058775,
                        "train_acc": 0.763683996570644,
                        "train_loss": 1.949293230316995,
                        "val_acc": 0.7505488386316748,
                        "val_ce_original": 0.5129005549193552
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 29.396864626142715,
                      "train_acc": 0.7635749296857466,
                      "train_loss": 1.9729207859461368,
                      "val_acc": 0.7629328327172782,
                      "val_ce_original": 0.5163021076076056
                    },
                    "selected_epoch_median": 63.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.747281016243832,
                        "train_acc": 0.7210142019958119,
                        "train_loss": 2.2225908607020206,
                        "val_acc": 0.7219030960321976,
                        "val_ce_original": 0.5562001990731698
                      },
                      "11-20": {
                        "gradient_l2": 22.898608907063803,
                        "train_acc": 0.7462291523610488,
                        "train_loss": 2.084005482442666,
                        "val_acc": 0.7369011335466182,
                        "val_ce_original": 0.5360590279044231
                      },
                      "21-30": {
                        "gradient_l2": 22.277649996015764,
                        "train_acc": 0.7522171057088556,
                        "train_loss": 2.0530790658358655,
                        "val_acc": 0.7399862211807139,
                        "val_ce_original": 0.5357812996510758
                      },
                      "81-90": {
                        "gradient_l2": 17.967496161990695,
                        "train_acc": 0.7687471626480322,
                        "train_loss": 1.9341952411359928,
                        "val_acc": 0.7362495607853923,
                        "val_ce_original": 0.546173781218507
                      },
                      "91-100": {
                        "gradient_l2": 17.389613019095528,
                        "train_acc": 0.7694763147398196,
                        "train_loss": 1.9278462369514715,
                        "val_acc": 0.7351610892982223,
                        "val_ce_original": 0.5514026012951829
                      }
                    }
                  },
                  "Uniform": {
                    "selected": {
                      "gradient_l2": 14.232035530938042,
                      "train_acc": 0.748312814805414,
                      "train_loss": 2.04378479496136,
                      "val_acc": 0.7546853980265857,
                      "val_ce_original": 0.5252568488232573
                    },
                    "selected_epoch_median": 69.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 20.825564363267688,
                        "train_acc": 0.7105474601155313,
                        "train_loss": 2.2358996769695914,
                        "val_acc": 0.7219061199659536,
                        "val_ce_original": 0.556193891312392
                      },
                      "11-20": {
                        "gradient_l2": 16.100396887461347,
                        "train_acc": 0.7347685088176971,
                        "train_loss": 2.113040974824416,
                        "val_acc": 0.7361871205075184,
                        "val_ce_original": 0.5370110787765945
                      },
                      "21-30": {
                        "gradient_l2": 15.143883819050258,
                        "train_acc": 0.7406900046924545,
                        "train_loss": 2.083621061396855,
                        "val_acc": 0.738298375083273,
                        "val_ce_original": 0.5353566066989502
                      },
                      "81-90": {
                        "gradient_l2": 12.566048304239908,
                        "train_acc": 0.7518617642501558,
                        "train_loss": 2.024750282421252,
                        "val_acc": 0.731195388834517,
                        "val_ce_original": 0.545081689548597
                      },
                      "91-100": {
                        "gradient_l2": 12.411605260107253,
                        "train_acc": 0.751892576454452,
                        "train_loss": 2.0207181350656733,
                        "val_acc": 0.7306638905738854,
                        "val_ce_original": 0.5466433459172743
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": 25.416997617156472,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "Clock": {
                  "accuracy_pp": 72.62194470011808,
                  "kappa": 0.45243889400236154,
                  "macro_f1": 0.7240777484758484,
                  "nll": 0.5426606177126895,
                  "parameters": 5634,
                  "recall": [
                    0.7045959401093559,
                    0.7478429538930055
                  ]
                },
                "Half": {
                  "accuracy_pp": 72.09179574311153,
                  "kappa": 0.4418359148622306,
                  "macro_f1": 0.7184334746683184,
                  "nll": 0.5654629770722049,
                  "parameters": 7554,
                  "recall": [
                    0.6934505584015388,
                    0.7483853564606919
                  ]
                },
                "Uniform": {
                  "accuracy_pp": 70.76950466978846,
                  "kappa": 0.4153900933957694,
                  "macro_f1": 0.7049330593571846,
                  "nll": 0.5728149168184434,
                  "parameters": 5634,
                  "recall": [
                    0.6961294498833198,
                    0.7192606435124494
                  ]
                }
              },
              "support": false
            },
            "Zhou2016": {
              "candidate_reference": {
                "by_person_pp": [
                  -1.680672268907563,
                  2.0,
                  0.0,
                  3.8888888888888893
                ],
                "by_seed_pp": [
                  -1.272642390289449,
                  3.376750700280112
                ],
                "fixed_trial_seed": 68,
                "harmed": 0,
                "left": "Clock",
                "lost_trial_seed": 61,
                "mean_pp": 1.0520541549953315,
                "person_seed_pp": [
                  [
                    -4.201680672268908,
                    0.8403361344537815
                  ],
                  [
                    -1.0,
                    5.0
                  ],
                  [
                    -1.0,
                    1.0
                  ],
                  [
                    1.1111111111111112,
                    6.666666666666667
                  ]
                ],
                "right": "Half",
                "risk_pass": true,
                "severe": 0,
                "wins": 2
              },
              "controls": {
                "Uniform": {
                  "candidate_control": {
                    "by_person_pp": [
                      -2.5210084033613445,
                      -1.5,
                      -0.5,
                      1.1111111111111112
                    ],
                    "by_seed_pp": [
                      -1.1701680672268908,
                      -0.5347805788982261
                    ],
                    "fixed_trial_seed": 42,
                    "harmed": 0,
                    "left": "Clock",
                    "lost_trial_seed": 50,
                    "mean_pp": -0.8524743230625583,
                    "person_seed_pp": [
                      [
                        -1.680672268907563,
                        -3.361344537815126
                      ],
                      [
                        -1.0,
                        -2.0
                      ],
                      [
                        -2.0,
                        1.0
                      ],
                      [
                        0.0,
                        2.2222222222222223
                      ]
                    ],
                    "right": "Uniform",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 1
                  },
                  "control_reference": {
                    "by_person_pp": [
                      0.8403361344537816,
                      3.5,
                      0.5,
                      2.7777777777777777
                    ],
                    "by_seed_pp": [
                      -0.10247432306255833,
                      3.911531279178338
                    ],
                    "fixed_trial_seed": 51,
                    "harmed": 0,
                    "left": "Uniform",
                    "lost_trial_seed": 36,
                    "mean_pp": 1.90452847805789,
                    "person_seed_pp": [
                      [
                        -2.5210084033613445,
                        4.201680672268908
                      ],
                      [
                        0.0,
                        7.0
                      ],
                      [
                        1.0,
                        0.0
                      ],
                      [
                        1.1111111111111112,
                        4.444444444444445
                      ]
                    ],
                    "right": "Half",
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
                  "Clock": {
                    "selected": {
                      "gradient_l2": 7.794969737529755,
                      "train_acc": 0.997974741865195,
                      "train_loss": 0.11158814531518146,
                      "val_acc": 0.9243017415183536,
                      "val_ce_original": 0.24640005361288786
                    },
                    "selected_epoch_median": 58.0,
                    "spikes": {
                      "fit-Clock-Zhou2016-seed1-outer0": {
                        "train_loss": [
                          98
                        ],
                        "val_ce_original": []
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 22.770047235488892,
                        "train_acc": 0.8351587636834714,
                        "train_loss": 1.5209164742380379,
                        "val_acc": 0.5189453125000001,
                        "val_ce_original": 4.75865156687796
                      },
                      "11-20": {
                        "gradient_l2": 13.807873344421386,
                        "train_acc": 0.9761917853662476,
                        "train_loss": 0.46959955701604483,
                        "val_acc": 0.6856161794354838,
                        "val_ce_original": 1.2458391658961774
                      },
                      "21-30": {
                        "gradient_l2": 10.471344435214995,
                        "train_acc": 0.9915667455031713,
                        "train_loss": 0.23781636394560335,
                        "val_acc": 0.8581668433676308,
                        "val_ce_original": 0.31776057099923494
                      },
                      "81-90": {
                        "gradient_l2": 5.998003026843071,
                        "train_acc": 0.9981709169602505,
                        "train_loss": 0.05561913756537251,
                        "val_acc": 0.8763884785177976,
                        "val_ce_original": 0.292286962363869
                      },
                      "91-100": {
                        "gradient_l2": 6.860322196781635,
                        "train_acc": 0.9978871346283872,
                        "train_loss": 0.05860372000315693,
                        "val_acc": 0.8724770143909899,
                        "val_ce_original": 0.3151710512116551
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 8.84945647418499,
                      "train_acc": 0.9955078846769756,
                      "train_loss": 0.10133139853132889,
                      "val_acc": 0.8897863946051168,
                      "val_ce_original": 0.35700783133506775
                    },
                    "selected_epoch_median": 41.0,
                    "spikes": {
                      "fit-Half-Zhou2016-seed1-outer2": {
                        "train_loss": [
                          81
                        ],
                        "val_ce_original": []
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 23.94899764060974,
                        "train_acc": 0.8662629768855747,
                        "train_loss": 1.281423736549914,
                        "val_acc": 0.5031439012096774,
                        "val_ce_original": 5.144368190318346
                      },
                      "11-20": {
                        "gradient_l2": 11.189110815525055,
                        "train_acc": 0.9877794025260531,
                        "train_loss": 0.28558739959262314,
                        "val_acc": 0.6470570599276974,
                        "val_ce_original": 1.6617818046361208
                      },
                      "21-30": {
                        "gradient_l2": 8.08855580687523,
                        "train_acc": 0.9951482247757403,
                        "train_loss": 0.1406360502820462,
                        "val_acc": 0.8327308120133481,
                        "val_ce_original": 0.39290716759860517
                      },
                      "81-90": {
                        "gradient_l2": 4.094877592474222,
                        "train_acc": 0.9990709277044616,
                        "train_loss": 0.032075160153908655,
                        "val_acc": 0.8306797048804226,
                        "val_ce_original": 0.43053295426070687
                      },
                      "91-100": {
                        "gradient_l2": 5.096013794839383,
                        "train_acc": 0.9988161102602426,
                        "train_loss": 0.0364547540404601,
                        "val_acc": 0.8345218645717463,
                        "val_ce_original": 0.43540412373840814
                      }
                    }
                  },
                  "Uniform": {
                    "selected": {
                      "gradient_l2": 4.9446426928043365,
                      "train_acc": 0.9957878158592768,
                      "train_loss": 0.05935261712875217,
                      "val_acc": 0.9345974694104561,
                      "val_ce_original": 0.25313510466367006
                    },
                    "selected_epoch_median": 84.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 21.3417587518692,
                        "train_acc": 0.8555705715030673,
                        "train_loss": 1.3796276612207294,
                        "val_acc": 0.5080078125,
                        "val_ce_original": 5.020291768759489
                      },
                      "11-20": {
                        "gradient_l2": 11.039034485816956,
                        "train_acc": 0.9837749238324396,
                        "train_loss": 0.3745473406277597,
                        "val_acc": 0.6549054070494994,
                        "val_ce_original": 1.5192673435434698
                      },
                      "21-30": {
                        "gradient_l2": 8.638311526179313,
                        "train_acc": 0.9930124193157649,
                        "train_loss": 0.19107457282952964,
                        "val_acc": 0.8571904981229144,
                        "val_ce_original": 0.3253210041671991
                      },
                      "81-90": {
                        "gradient_l2": 4.717679685354232,
                        "train_acc": 0.9989892486032524,
                        "train_loss": 0.044705699358019046,
                        "val_acc": 0.8780278868882091,
                        "val_ce_original": 0.28202296011149885
                      },
                      "91-100": {
                        "gradient_l2": 5.5340340524911875,
                        "train_acc": 0.9983541972910901,
                        "train_loss": 0.04906569060112815,
                        "val_acc": 0.8752454984705228,
                        "val_ce_original": 0.3063832184299827
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": 24.800193751513685,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "Clock": {
                  "accuracy_pp": 81.66456582633053,
                  "kappa": 0.6334450637658802,
                  "macro_f1": 0.8152231960717476,
                  "nll": 0.4922911287687216,
                  "parameters": 6210,
                  "recall": [
                    0.7683333333333332,
                    0.8653389830508473
                  ]
                },
                "Half": {
                  "accuracy_pp": 80.6125116713352,
                  "kappa": 0.6122742435858501,
                  "macro_f1": 0.8047196519629318,
                  "nll": 0.5565454278312798,
                  "parameters": 8258,
                  "recall": [
                    0.7848611111111112,
                    0.8274529190207156
                  ]
                },
                "Uniform": {
                  "accuracy_pp": 82.5170401493931,
                  "kappa": 0.6502842457312785,
                  "macro_f1": 0.8235861601464209,
                  "nll": 0.5422797373225386,
                  "parameters": 6690,
                  "recall": [
                    0.7831944444444444,
                    0.8670338983050847
                  ]
                }
              },
              "support": false
            }
          },
          "disposition": "RISK_STOP",
          "equal_dataset_delta_pp": -0.5241747511000607,
          "fit_count": 216,
          "fit_seal_sha256": "da9f33cf189b5a1befb27020464c0b73615d2ea32ee4a4e04e7e848795a37ad6",
          "hosts_sha256": "12dbf1eacebd6b348e753c8a8180c1a802207791cf34abeeb4fcf7272fa7d90e",
          "intake_proof": {
            "analysis_receipt_sha256": "0e727c46cb5808e85bc168fcc0d82b14d39c81f09f1c64b153fa6e40d61b93ce",
            "artifact_manifest_sha256": "ab4a1369b65ed33492d5e80a78538e9ddae451c4f77396b301a4b60f6d509813",
            "contract_sha256": "edb8447f8d6b73b8157cbc621a7a381d294521f8c894266e891c14f730cb81bf",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-27_mvcnet_clock_lab10_pack1-full-w1",
            "transaction_id": "2026-12-27_mvcnet_clock_lab10_pack1-tx",
            "transfer_bytes": 54350238,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "round_id": "mvcnet-md5-clock-v1-pack1",
          "run_id": "2026-12-27_mvcnet_clock_lab10_pack1-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "Clock",
              "outer": 7,
              "primary_acc_ties": 2,
              "primary_ce_tiebreaks": 2,
              "primary_epoch": 96,
              "seed": 0,
              "source_only_shadow_epoch": 86,
              "task_id": "fit-Clock-BNCI2014001-seed0-outer7"
            },
            {
              "arm": "Uniform",
              "outer": 0,
              "primary_acc_ties": 6,
              "primary_ce_tiebreaks": 3,
              "primary_epoch": 40,
              "seed": 0,
              "source_only_shadow_epoch": 43,
              "task_id": "fit-Uniform-BNCI2014002-seed0-outer0"
            },
            {
              "arm": "Half",
              "outer": 5,
              "primary_acc_ties": 3,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 24,
              "seed": 0,
              "source_only_shadow_epoch": 34,
              "task_id": "fit-Half-BNCI2014002-seed0-outer5"
            },
            {
              "arm": "Uniform",
              "outer": 4,
              "primary_acc_ties": 3,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 79,
              "seed": 0,
              "source_only_shadow_epoch": 88,
              "task_id": "fit-Uniform-BNCI2014004-seed0-outer4"
            },
            {
              "arm": "Half",
              "outer": 11,
              "primary_acc_ties": 3,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 78,
              "seed": 1,
              "source_only_shadow_epoch": 70,
              "task_id": "fit-Half-BNCI2014002-seed1-outer11"
            },
            {
              "arm": "Clock",
              "outer": 2,
              "primary_acc_ties": 5,
              "primary_ce_tiebreaks": 4,
              "primary_epoch": 75,
              "seed": 1,
              "source_only_shadow_epoch": 43,
              "task_id": "fit-Clock-BNCI2014004-seed1-outer2"
            }
          ],
          "supporting_datasets": 0,
          "transaction_id": "2026-12-27_mvcnet_clock_lab10_pack1-tx"
        },
        "next_training_authorized": false,
        "reason": "RISK_STOP",
        "round_id": "mvcnet-md5-clock-v1-pack1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-clock-v1-pack1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-clock-v1-pack1",
      "round_id": "mvcnet-md5-clock-v1-pack1",
      "run": {
        "bundle_id": "2026-12-27_mvcnet_clock_lab10_pack1-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 6.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 444,
        "recorded_at": "2026-12-27T06:26:55.275951+00:00",
        "round_id": "mvcnet-md5-clock-v1-pack1",
        "run_prefix": "2026-12-27_mvcnet_clock_lab10_pack1",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-27T06:30:43.802026+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-27_mvcnet_clock_lab10_pack1-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-27T06:31:33.096555+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-27_mvcnet_clock_lab10_pack1-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T06:32:35.773033+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-27_mvcnet_clock_lab10_pack1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "edb8447f8d6b73b8157cbc621a7a381d294521f8c894266e891c14f730cb81bf",
                "execution_seconds": 58.638458251953125,
                "queue_seconds": 0.8593850135803223,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_clock_lab10_pack1-full-w1",
                "transaction_id": "2026-12-27_mvcnet_clock_lab10_pack1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 59.49784326553345
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T07:02:53.994175+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-27_mvcnet_clock_lab10_pack1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "edb8447f8d6b73b8157cbc621a7a381d294521f8c894266e891c14f730cb81bf",
                "execution_seconds": 1874.9656624794006,
                "queue_seconds": 2.776806354522705,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_clock_lab10_pack1-full-w1",
                "transaction_id": "2026-12-27_mvcnet_clock_lab10_pack1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 1877.7424688339233
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T07:10:41.711509+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-27_mvcnet_clock_lab10_pack1-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "edb8447f8d6b73b8157cbc621a7a381d294521f8c894266e891c14f730cb81bf",
                "execution_seconds": 2342.6874811649323,
                "queue_seconds": 2.776806354522705,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_clock_lab10_pack1-full-w1",
                "transaction_id": "2026-12-27_mvcnet_clock_lab10_pack1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2345.464287519455
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T07:14:28.080572+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-27_mvcnet_clock_lab10_pack1-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "edb8447f8d6b73b8157cbc621a7a381d294521f8c894266e891c14f730cb81bf",
                "execution_seconds": 2369.067907810211,
                "queue_seconds": 2.776806354522705,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_clock_lab10_pack1-full-w1",
                "transaction_id": "2026-12-27_mvcnet_clock_lab10_pack1-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2371.844714164734
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-27T07:23:43.761874+00:00",
            "result": {
              "analysis_receipt_sha256": "0e727c46cb5808e85bc168fcc0d82b14d39c81f09f1c64b153fa6e40d61b93ce",
              "artifact_manifest_sha256": "ab4a1369b65ed33492d5e80a78538e9ddae451c4f77396b301a4b60f6d509813",
              "contract_sha256": "edb8447f8d6b73b8157cbc621a7a381d294521f8c894266e891c14f730cb81bf",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-27_mvcnet_clock_lab10_pack1-full-w1",
              "transaction_id": "2026-12-27_mvcnet_clock_lab10_pack1-tx",
              "transfer_bytes": 54350238,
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
        "mvcnet_multidataset_v5_analysis": {
          "check_count": 216,
          "contract_sha256": "6f144a60d4bf8d49723f36c083312a29d678a2537df04a963015377f8b54bcc1",
          "datasets": {
            "BNCI2014001": {
              "candidate_reference": {
                "by_person_pp": [
                  -3.0381944444444446,
                  -4.513888888888889,
                  -9.809027777777779,
                  0.1736111111111111,
                  0.6076388888888888,
                  1.3020833333333335,
                  -4.774305555555555,
                  -10.15625,
                  -6.076388888888889
                ],
                "by_seed_pp": [
                  -2.7777777777777772,
                  -5.285493827160494
                ],
                "fixed_trial_seed": 813,
                "harmed": 3,
                "left": "Order",
                "lost_trial_seed": 1231,
                "mean_pp": -4.031635802469136,
                "person_seed_pp": [
                  [
                    -3.4722222222222223,
                    -2.6041666666666665
                  ],
                  [
                    -3.4722222222222223,
                    -5.555555555555555
                  ],
                  [
                    -10.243055555555555,
                    -9.375
                  ],
                  [
                    0.8680555555555556,
                    -0.5208333333333334
                  ],
                  [
                    2.7777777777777777,
                    -1.5625
                  ],
                  [
                    8.333333333333334,
                    -5.729166666666667
                  ],
                  [
                    -2.4305555555555554,
                    -7.118055555555555
                  ],
                  [
                    -13.88888888888889,
                    -6.423611111111111
                  ],
                  [
                    -3.4722222222222223,
                    -8.680555555555555
                  ]
                ],
                "right": "Half",
                "risk_pass": false,
                "severe": 1,
                "wins": 3
              },
              "controls": {
                "Even": {
                  "candidate_control": {
                    "by_person_pp": [
                      -0.08680555555555558,
                      0.17361111111111116,
                      -6.25,
                      2.8645833333333335,
                      -1.2152777777777777,
                      2.951388888888889,
                      -0.17361111111111116,
                      0.6076388888888888,
                      -1.3888888888888888
                    ],
                    "by_seed_pp": [
                      0.3665123456790124,
                      -0.9259259259259258
                    ],
                    "fixed_trial_seed": 938,
                    "harmed": 1,
                    "left": "Order",
                    "lost_trial_seed": 967,
                    "mean_pp": -0.27970679012345673,
                    "person_seed_pp": [
                      [
                        -1.3888888888888888,
                        1.2152777777777777
                      ],
                      [
                        -0.6944444444444444,
                        1.0416666666666667
                      ],
                      [
                        -7.465277777777778,
                        -5.034722222222222
                      ],
                      [
                        5.729166666666667,
                        0.0
                      ],
                      [
                        1.0416666666666667,
                        -3.4722222222222223
                      ],
                      [
                        6.423611111111111,
                        -0.5208333333333334
                      ],
                      [
                        0.6944444444444444,
                        -1.0416666666666667
                      ],
                      [
                        -1.7361111111111112,
                        2.951388888888889
                      ],
                      [
                        0.6944444444444444,
                        -3.4722222222222223
                      ]
                    ],
                    "right": "Even",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 4
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -2.9513888888888893,
                      -4.6875,
                      -3.5590277777777777,
                      -2.690972222222222,
                      1.8229166666666667,
                      -1.6493055555555554,
                      -4.600694444444445,
                      -10.76388888888889,
                      -4.6875
                    ],
                    "by_seed_pp": [
                      -3.1442901234567904,
                      -4.359567901234568
                    ],
                    "fixed_trial_seed": 775,
                    "harmed": 1,
                    "left": "Even",
                    "lost_trial_seed": 1164,
                    "mean_pp": -3.751929012345679,
                    "person_seed_pp": [
                      [
                        -2.0833333333333335,
                        -3.8194444444444446
                      ],
                      [
                        -2.7777777777777777,
                        -6.597222222222222
                      ],
                      [
                        -2.7777777777777777,
                        -4.340277777777778
                      ],
                      [
                        -4.861111111111111,
                        -0.5208333333333334
                      ],
                      [
                        1.7361111111111112,
                        1.9097222222222223
                      ],
                      [
                        1.9097222222222223,
                        -5.208333333333333
                      ],
                      [
                        -3.125,
                        -6.076388888888889
                      ],
                      [
                        -12.152777777777779,
                        -9.375
                      ],
                      [
                        -4.166666666666667,
                        -5.208333333333333
                      ]
                    ],
                    "right": "Half",
                    "risk_pass": false,
                    "severe": 1,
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
                  "Even": {
                    "selected": {
                      "gradient_l2": 36.8780460357666,
                      "train_acc": 0.83743961352657,
                      "train_loss": 1.6840539196099358,
                      "val_acc": 0.7449113984674329,
                      "val_ce_original": 0.7460660637528808
                    },
                    "selected_epoch_median": 39.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 44.762977218627924,
                        "train_acc": 0.6292059178743962,
                        "train_loss": 3.613098162389806,
                        "val_acc": 0.6199952107279694,
                        "val_ce_original": 0.9425164283867237
                      },
                      "11-20": {
                        "gradient_l2": 43.534023422665065,
                        "train_acc": 0.7650075483091787,
                        "train_loss": 2.4296706056115274,
                        "val_acc": 0.7054837164750958,
                        "val_ce_original": 0.7629533902141783
                      },
                      "21-30": {
                        "gradient_l2": 40.43395104938083,
                        "train_acc": 0.8066727053140096,
                        "train_loss": 2.0186931063388958,
                        "val_acc": 0.7187080938697318,
                        "val_ce_original": 0.7495162808122457
                      },
                      "81-90": {
                        "gradient_l2": 28.783771853976777,
                        "train_acc": 0.8873112922705315,
                        "train_loss": 1.1873138556449576,
                        "val_acc": 0.7033644636015325,
                        "val_ce_original": 0.9562089328302277
                      },
                      "91-100": {
                        "gradient_l2": 30.80458868874444,
                        "train_acc": 0.8912892512077294,
                        "train_loss": 1.1375741306992095,
                        "val_acc": 0.7015684865900383,
                        "val_ce_original": 0.9911694272028073
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 37.25376319885254,
                      "train_acc": 0.8260718599033816,
                      "train_loss": 1.8346545508423984,
                      "val_acc": 0.7747246168582377,
                      "val_ce_original": 0.6260049163191408
                    },
                    "selected_epoch_median": 73.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 45.03954439163208,
                        "train_acc": 0.6133484299516908,
                        "train_loss": 3.751425830306221,
                        "val_acc": 0.621264367816092,
                        "val_ce_original": 0.9399307081986356
                      },
                      "11-20": {
                        "gradient_l2": 45.544182766808404,
                        "train_acc": 0.738822463768116,
                        "train_loss": 2.6944327657135965,
                        "val_acc": 0.7139427681992336,
                        "val_ce_original": 0.729615737343276
                      },
                      "21-30": {
                        "gradient_l2": 44.556015502081976,
                        "train_acc": 0.7725558574879225,
                        "train_loss": 2.3717548885107953,
                        "val_acc": 0.7342313218390806,
                        "val_ce_original": 0.6880465057381877
                      },
                      "81-90": {
                        "gradient_l2": 36.18765081829494,
                        "train_acc": 0.8311065821256038,
                        "train_loss": 1.7799352779070996,
                        "val_acc": 0.7263290229885058,
                        "val_ce_original": 0.787674780294851
                      },
                      "91-100": {
                        "gradient_l2": 38.4392876095242,
                        "train_acc": 0.8339160628019324,
                        "train_loss": 1.7480945974873856,
                        "val_acc": 0.7160680076628352,
                        "val_ce_original": 0.8383627846837043
                      }
                    }
                  },
                  "Order": {
                    "selected": {
                      "gradient_l2": 36.81099955240885,
                      "train_acc": 0.8526419082125605,
                      "train_loss": 1.5528626382008366,
                      "val_acc": 0.7558668582375478,
                      "val_ce_original": 0.7332017747340378
                    },
                    "selected_epoch_median": 63.5,
                    "spikes": {
                      "fit-Order-BNCI2014001-seed1-outer6": {
                        "train_loss": [],
                        "val_ce_original": [
                          66
                        ]
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 45.041737747192386,
                        "train_acc": 0.6279347826086956,
                        "train_loss": 3.6250280868276326,
                        "val_acc": 0.6269276819923372,
                        "val_ce_original": 0.9316522036437634
                      },
                      "11-20": {
                        "gradient_l2": 43.440897348192,
                        "train_acc": 0.7608922101449275,
                        "train_loss": 2.4711682805156343,
                        "val_acc": 0.712978927203065,
                        "val_ce_original": 0.7433849325996857
                      },
                      "21-30": {
                        "gradient_l2": 41.02892423205905,
                        "train_acc": 0.7993780193236715,
                        "train_loss": 2.0908222081161094,
                        "val_acc": 0.7257483237547893,
                        "val_ce_original": 0.7295420011546877
                      },
                      "81-90": {
                        "gradient_l2": 30.264056195153128,
                        "train_acc": 0.871724033816425,
                        "train_loss": 1.3442242873811172,
                        "val_acc": 0.7171455938697318,
                        "val_ce_original": 0.886788600175469
                      },
                      "91-100": {
                        "gradient_l2": 33.29310860104031,
                        "train_acc": 0.8763239734299516,
                        "train_loss": 1.3010354584603931,
                        "val_acc": 0.7153376436781609,
                        "val_ce_original": 0.9038713818457391
                      }
                    }
                  }
                }
              },
              "direction": false,
              "parameter_saving_pct": -32.28638973319824,
              "reversal": true,
              "risk_pass": false,
              "summary": {
                "Even": {
                  "accuracy_pp": 58.59375,
                  "kappa": 0.4479166666666667,
                  "macro_f1": 0.5735150411322246,
                  "nll": 1.3114973879293885,
                  "parameters": 15668,
                  "recall": [
                    0.5790895061728395,
                    0.6118827160493826,
                    0.5949074074074074,
                    0.5578703703703703
                  ]
                },
                "Half": {
                  "accuracy_pp": 62.34567901234568,
                  "kappa": 0.4979423868312757,
                  "macro_f1": 0.610205494799996,
                  "nll": 1.198593784941459,
                  "parameters": 11844,
                  "recall": [
                    0.6234567901234568,
                    0.6589506172839507,
                    0.5837191358024691,
                    0.6277006172839507
                  ]
                },
                "Order": {
                  "accuracy_pp": 58.314043209876544,
                  "kappa": 0.4441872427983539,
                  "macro_f1": 0.5679499102617668,
                  "nll": 1.4056508193567634,
                  "parameters": 15668,
                  "recall": [
                    0.5810185185185186,
                    0.6045524691358025,
                    0.5844907407407408,
                    0.5625
                  ]
                }
              },
              "support": false
            },
            "BNCI2014002": {
              "candidate_reference": {
                "by_person_pp": [
                  -2.1875,
                  -3.75,
                  5.0,
                  -3.4375,
                  0.0,
                  -1.25,
                  -0.625,
                  3.125,
                  2.1875,
                  2.1875,
                  -0.9375,
                  2.8125,
                  4.6875,
                  -1.875
                ],
                "by_seed_pp": [
                  -0.17857142857142858,
                  1.0267857142857142
                ],
                "fixed_trial_seed": 353,
                "harmed": 0,
                "left": "Order",
                "lost_trial_seed": 334,
                "mean_pp": 0.42410714285714285,
                "person_seed_pp": [
                  [
                    -1.875,
                    -2.5
                  ],
                  [
                    -3.125,
                    -4.375
                  ],
                  [
                    10.625,
                    -0.625
                  ],
                  [
                    -4.375,
                    -2.5
                  ],
                  [
                    -3.75,
                    3.75
                  ],
                  [
                    -1.875,
                    -0.625
                  ],
                  [
                    1.25,
                    -2.5
                  ],
                  [
                    0.0,
                    6.25
                  ],
                  [
                    5.0,
                    -0.625
                  ],
                  [
                    -1.25,
                    5.625
                  ],
                  [
                    -1.875,
                    0.0
                  ],
                  [
                    1.25,
                    4.375
                  ],
                  [
                    2.5,
                    6.875
                  ],
                  [
                    -5.0,
                    1.25
                  ]
                ],
                "right": "Half",
                "risk_pass": true,
                "severe": 0,
                "wins": 6
              },
              "controls": {
                "Even": {
                  "candidate_control": {
                    "by_person_pp": [
                      -2.8125,
                      0.9375,
                      2.1875,
                      -2.5,
                      0.3125,
                      -1.5625,
                      2.5,
                      7.5,
                      3.75,
                      5.3125,
                      3.75,
                      11.25,
                      4.6875,
                      -3.125
                    ],
                    "by_seed_pp": [
                      2.3660714285714284,
                      2.232142857142857
                    ],
                    "fixed_trial_seed": 387,
                    "harmed": 0,
                    "left": "Order",
                    "lost_trial_seed": 284,
                    "mean_pp": 2.299107142857143,
                    "person_seed_pp": [
                      [
                        -2.5,
                        -3.125
                      ],
                      [
                        1.25,
                        0.625
                      ],
                      [
                        3.75,
                        0.625
                      ],
                      [
                        -3.75,
                        -1.25
                      ],
                      [
                        -2.5,
                        3.125
                      ],
                      [
                        0.0,
                        -3.125
                      ],
                      [
                        2.5,
                        2.5
                      ],
                      [
                        6.875,
                        8.125
                      ],
                      [
                        3.125,
                        4.375
                      ],
                      [
                        3.125,
                        7.5
                      ],
                      [
                        8.75,
                        -1.25
                      ],
                      [
                        11.25,
                        11.25
                      ],
                      [
                        5.625,
                        3.75
                      ],
                      [
                        -4.375,
                        -1.875
                      ]
                    ],
                    "right": "Even",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 10
                  },
                  "control_reference": {
                    "by_person_pp": [
                      0.625,
                      -4.6875,
                      2.8125,
                      -0.9375,
                      -0.3125,
                      0.3125,
                      -3.125,
                      -4.375,
                      -1.5625,
                      -3.125,
                      -4.6875,
                      -8.4375,
                      0.0,
                      1.25
                    ],
                    "by_seed_pp": [
                      -2.544642857142857,
                      -1.2053571428571428
                    ],
                    "fixed_trial_seed": 286,
                    "harmed": 1,
                    "left": "Even",
                    "lost_trial_seed": 370,
                    "mean_pp": -1.875,
                    "person_seed_pp": [
                      [
                        0.625,
                        0.625
                      ],
                      [
                        -4.375,
                        -5.0
                      ],
                      [
                        6.875,
                        -1.25
                      ],
                      [
                        -0.625,
                        -1.25
                      ],
                      [
                        -1.25,
                        0.625
                      ],
                      [
                        -1.875,
                        2.5
                      ],
                      [
                        -1.25,
                        -5.0
                      ],
                      [
                        -6.875,
                        -1.875
                      ],
                      [
                        1.875,
                        -5.0
                      ],
                      [
                        -4.375,
                        -1.875
                      ],
                      [
                        -10.625,
                        1.25
                      ],
                      [
                        -10.0,
                        -6.875
                      ],
                      [
                        -3.125,
                        3.125
                      ],
                      [
                        -0.625,
                        3.125
                      ]
                    ],
                    "right": "Half",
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
                  "Even": {
                    "selected": {
                      "gradient_l2": 18.27463047845023,
                      "train_acc": 0.8966775412087911,
                      "train_loss": 0.9626238487742759,
                      "val_acc": 0.7920673076923077,
                      "val_ce_original": 0.5889035050510143
                    },
                    "selected_epoch_median": 56.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 25.526948118209837,
                        "train_acc": 0.7598836710164836,
                        "train_loss": 1.9612493219938905,
                        "val_acc": 0.6761589972527471,
                        "val_ce_original": 1.2740102359758954
                      },
                      "11-20": {
                        "gradient_l2": 24.547681696074353,
                        "train_acc": 0.8321707589285714,
                        "train_loss": 1.4833728210202284,
                        "val_acc": 0.7431747939560439,
                        "val_ce_original": 0.5778798707057627
                      },
                      "21-30": {
                        "gradient_l2": 23.67327574321202,
                        "train_acc": 0.8584327781593408,
                        "train_loss": 1.2812637316247266,
                        "val_acc": 0.7586796016483516,
                        "val_ce_original": 0.5652649246384295
                      },
                      "81-90": {
                        "gradient_l2": 18.212280804770334,
                        "train_acc": 0.9214393028846153,
                        "train_loss": 0.7608983276718921,
                        "val_acc": 0.7607057005494505,
                        "val_ce_original": 0.7010890029484822
                      },
                      "91-100": {
                        "gradient_l2": 17.16460441521236,
                        "train_acc": 0.9282430460164834,
                        "train_loss": 0.7057230629252045,
                        "val_acc": 0.7594608516483518,
                        "val_ce_original": 0.7307842532248826
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 22.505739552634104,
                      "train_acc": 0.8762877747252747,
                      "train_loss": 1.1637023541216667,
                      "val_acc": 0.8045157967032966,
                      "val_ce_original": 0.5238200765179128
                    },
                    "selected_epoch_median": 60.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.741098935263494,
                        "train_acc": 0.7501523866758243,
                        "train_loss": 2.0230232944937194,
                        "val_acc": 0.6740985576923075,
                        "val_ce_original": 1.411787345937016
                      },
                      "11-20": {
                        "gradient_l2": 27.89811353002276,
                        "train_acc": 0.8182692307692305,
                        "train_loss": 1.5929100259483513,
                        "val_acc": 0.7422046703296703,
                        "val_ce_original": 0.5816083559196213
                      },
                      "21-30": {
                        "gradient_l2": 26.19614872932434,
                        "train_acc": 0.8402665693681318,
                        "train_loss": 1.431259904302411,
                        "val_acc": 0.759314903846154,
                        "val_ce_original": 0.5572423836862553
                      },
                      "81-90": {
                        "gradient_l2": 22.484664876120434,
                        "train_acc": 0.8922390109890111,
                        "train_loss": 1.0188719772662105,
                        "val_acc": 0.7672991071428571,
                        "val_ce_original": 0.6246154473448288
                      },
                      "91-100": {
                        "gradient_l2": 20.947620919772557,
                        "train_acc": 0.8984396462912088,
                        "train_loss": 0.9678859479029428,
                        "val_acc": 0.7648609203296705,
                        "val_ce_original": 0.6515319512928931
                      }
                    }
                  },
                  "Order": {
                    "selected": {
                      "gradient_l2": 20.75789455005101,
                      "train_acc": 0.8920630151098903,
                      "train_loss": 1.0014773502454652,
                      "val_acc": 0.8009958791208793,
                      "val_ce_original": 0.5515719089200909
                    },
                    "selected_epoch_median": 49.0,
                    "spikes": {
                      "fit-Order-BNCI2014002-seed0-outer12": {
                        "train_loss": [],
                        "val_ce_original": [
                          82
                        ]
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 25.505324098042077,
                        "train_acc": 0.7603258070054945,
                        "train_loss": 1.9545508889379086,
                        "val_acc": 0.6799021291208792,
                        "val_ce_original": 1.2814701673251636
                      },
                      "11-20": {
                        "gradient_l2": 24.84085838113512,
                        "train_acc": 0.8336323832417581,
                        "train_loss": 1.4762862794674358,
                        "val_acc": 0.74635989010989,
                        "val_ce_original": 0.5656984693693872
                      },
                      "21-30": {
                        "gradient_l2": 23.19137585163116,
                        "train_acc": 0.8584091689560439,
                        "train_loss": 1.2805174946375604,
                        "val_acc": 0.7613839285714284,
                        "val_ce_original": 0.5577017352061003
                      },
                      "81-90": {
                        "gradient_l2": 19.102601197787695,
                        "train_acc": 0.9164727850274726,
                        "train_loss": 0.8009964580637412,
                        "val_acc": 0.7646377060439561,
                        "val_ce_original": 0.6836552762255376
                      },
                      "91-100": {
                        "gradient_l2": 18.00517510686602,
                        "train_acc": 0.9231434581043955,
                        "train_loss": 0.746009886084677,
                        "val_acc": 0.7682778159340661,
                        "val_ce_original": 0.685765051461604
                      }
                    }
                  }
                }
              },
              "direction": true,
              "parameter_saving_pct": -10.862773371785629,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "Even": {
                  "accuracy_pp": 70.02232142857143,
                  "kappa": 0.40044642857142854,
                  "macro_f1": 0.6814432117306095,
                  "nll": 0.8916402193830998,
                  "parameters": 9226,
                  "recall": [
                    0.7566964285714287,
                    0.64375
                  ]
                },
                "Half": {
                  "accuracy_pp": 71.89732142857143,
                  "kappa": 0.43794642857142857,
                  "macro_f1": 0.7019476461838066,
                  "nll": 0.7509438829795767,
                  "parameters": 8322,
                  "recall": [
                    0.7379464285714283,
                    0.7
                  ]
                },
                "Order": {
                  "accuracy_pp": 72.32142857142857,
                  "kappa": 0.4464285714285715,
                  "macro_f1": 0.7040784904425251,
                  "nll": 0.8099605344676553,
                  "parameters": 9226,
                  "recall": [
                    0.7486607142857143,
                    0.697767857142857
                  ]
                }
              },
              "support": false
            },
            "BNCI2014004": {
              "candidate_reference": {
                "by_person_pp": [
                  3.333333333333333,
                  -3.6029411764705883,
                  -1.8055555555555554,
                  -1.2162162162162162,
                  0.13513513513513514,
                  1.388888888888889,
                  0.7638888888888888,
                  -2.6973684210526314,
                  0.7638888888888888
                ],
                "by_seed_pp": [
                  -0.8913906166228147,
                  0.2387358979206244
                ],
                "fixed_trial_seed": 771,
                "harmed": 0,
                "left": "Order",
                "lost_trial_seed": 813,
                "mean_pp": -0.32632735935109514,
                "person_seed_pp": [
                  [
                    2.7777777777777777,
                    3.888888888888889
                  ],
                  [
                    -3.235294117647059,
                    -3.9705882352941178
                  ],
                  [
                    -4.305555555555555,
                    0.6944444444444444
                  ],
                  [
                    -1.0810810810810811,
                    -1.3513513513513513
                  ],
                  [
                    0.0,
                    0.2702702702702703
                  ],
                  [
                    -0.4166666666666667,
                    3.1944444444444446
                  ],
                  [
                    0.1388888888888889,
                    1.3888888888888888
                  ],
                  [
                    -3.289473684210526,
                    -2.1052631578947367
                  ],
                  [
                    1.3888888888888888,
                    0.1388888888888889
                  ]
                ],
                "right": "Half",
                "risk_pass": true,
                "severe": 0,
                "wins": 5
              },
              "controls": {
                "Even": {
                  "candidate_control": {
                    "by_person_pp": [
                      0.9722222222222222,
                      -1.7647058823529411,
                      -1.8055555555555556,
                      -0.27027027027027023,
                      1.689189189189189,
                      0.13888888888888895,
                      0.2777777777777778,
                      -2.039473684210526,
                      1.1111111111111112
                    ],
                    "by_seed_pp": [
                      -0.5570456937845997,
                      0.18130875974013227
                    ],
                    "fixed_trial_seed": 813,
                    "harmed": 0,
                    "left": "Order",
                    "lost_trial_seed": 837,
                    "mean_pp": -0.1878684670222338,
                    "person_seed_pp": [
                      [
                        2.5,
                        -0.5555555555555556
                      ],
                      [
                        -1.6176470588235294,
                        -1.911764705882353
                      ],
                      [
                        -2.7777777777777777,
                        -0.8333333333333334
                      ],
                      [
                        -1.4864864864864864,
                        0.9459459459459459
                      ],
                      [
                        1.8918918918918919,
                        1.4864864864864864
                      ],
                      [
                        -1.9444444444444444,
                        2.2222222222222223
                      ],
                      [
                        0.8333333333333334,
                        -0.2777777777777778
                      ],
                      [
                        -4.078947368421052,
                        0.0
                      ],
                      [
                        1.6666666666666667,
                        0.5555555555555556
                      ]
                    ],
                    "right": "Even",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 5
                  },
                  "control_reference": {
                    "by_person_pp": [
                      2.361111111111111,
                      -1.838235294117647,
                      0.0,
                      -0.9459459459459459,
                      -1.554054054054054,
                      1.25,
                      0.48611111111111116,
                      -0.6578947368421052,
                      -0.3472222222222222
                    ],
                    "by_seed_pp": [
                      -0.3343449228382149,
                      0.05742713818049218
                    ],
                    "fixed_trial_seed": 759,
                    "harmed": 0,
                    "left": "Even",
                    "lost_trial_seed": 777,
                    "mean_pp": -0.13845889232886133,
                    "person_seed_pp": [
                      [
                        0.2777777777777778,
                        4.444444444444445
                      ],
                      [
                        -1.6176470588235294,
                        -2.0588235294117645
                      ],
                      [
                        -1.5277777777777777,
                        1.5277777777777777
                      ],
                      [
                        0.40540540540540543,
                        -2.2972972972972974
                      ],
                      [
                        -1.8918918918918919,
                        -1.2162162162162162
                      ],
                      [
                        1.5277777777777777,
                        0.9722222222222222
                      ],
                      [
                        -0.6944444444444444,
                        1.6666666666666667
                      ],
                      [
                        0.7894736842105263,
                        -2.1052631578947367
                      ],
                      [
                        -0.2777777777777778,
                        -0.4166666666666667
                      ]
                    ],
                    "right": "Half",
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
                  "Even": {
                    "selected": {
                      "gradient_l2": 18.24085235595703,
                      "train_acc": 0.7674087121761821,
                      "train_loss": 1.9433975402481884,
                      "val_acc": 0.7596708099174245,
                      "val_ce_original": 0.5206011271490301
                    },
                    "selected_epoch_median": 61.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.94452279938592,
                        "train_acc": 0.7212855764466779,
                        "train_loss": 2.220064069000563,
                        "val_acc": 0.7208292599830366,
                        "val_ce_original": 0.5575471023641057
                      },
                      "11-20": {
                        "gradient_l2": 23.03712179925707,
                        "train_acc": 0.7473091375211297,
                        "train_loss": 2.074974571472343,
                        "val_acc": 0.7358772293529969,
                        "val_ce_original": 0.5387950633832237
                      },
                      "21-30": {
                        "gradient_l2": 22.234888675477766,
                        "train_acc": 0.7540424666211465,
                        "train_loss": 2.036049086293724,
                        "val_acc": 0.7386874733472155,
                        "val_ce_original": 0.540035454909026
                      },
                      "81-90": {
                        "gradient_l2": 19.324618275960287,
                        "train_acc": 0.7723543821402239,
                        "train_loss": 1.9091489026476371,
                        "val_acc": 0.7387886967876194,
                        "val_ce_original": 0.5465335137348155
                      },
                      "91-100": {
                        "gradient_l2": 17.65144513448079,
                        "train_acc": 0.7734142352764636,
                        "train_loss": 1.9016165509792264,
                        "val_acc": 0.734590988086325,
                        "val_ce_original": 0.5552421209228705
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 29.396864626142715,
                      "train_acc": 0.7635749296857466,
                      "train_loss": 1.9729207859461368,
                      "val_acc": 0.7629328327172782,
                      "val_ce_original": 0.5163021076076056
                    },
                    "selected_epoch_median": 63.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.747281016243832,
                        "train_acc": 0.7210142019958119,
                        "train_loss": 2.2225908607020206,
                        "val_acc": 0.7219030960321976,
                        "val_ce_original": 0.5562001990731698
                      },
                      "11-20": {
                        "gradient_l2": 22.898608907063803,
                        "train_acc": 0.7462291523610488,
                        "train_loss": 2.084005482442666,
                        "val_acc": 0.7369011335466182,
                        "val_ce_original": 0.5360590279044231
                      },
                      "21-30": {
                        "gradient_l2": 22.277649996015764,
                        "train_acc": 0.7522171057088556,
                        "train_loss": 2.0530790658358655,
                        "val_acc": 0.7399862211807139,
                        "val_ce_original": 0.5357812996510758
                      },
                      "81-90": {
                        "gradient_l2": 17.967496161990695,
                        "train_acc": 0.7687471626480322,
                        "train_loss": 1.9341952411359928,
                        "val_acc": 0.7362495607853923,
                        "val_ce_original": 0.546173781218507
                      },
                      "91-100": {
                        "gradient_l2": 17.389613019095528,
                        "train_acc": 0.7694763147398196,
                        "train_loss": 1.9278462369514715,
                        "val_acc": 0.7351610892982223,
                        "val_ce_original": 0.5514026012951829
                      }
                    }
                  },
                  "Order": {
                    "selected": {
                      "gradient_l2": 17.832672331068252,
                      "train_acc": 0.7682868196651707,
                      "train_loss": 1.9254725980598393,
                      "val_acc": 0.7624960196599853,
                      "val_ce_original": 0.5188679287889083
                    },
                    "selected_epoch_median": 72.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.77606879870097,
                        "train_acc": 0.7216272741408868,
                        "train_loss": 2.2175727572285155,
                        "val_acc": 0.721898148468172,
                        "val_ce_original": 0.5570193427270538
                      },
                      "11-20": {
                        "gradient_l2": 23.065461598502267,
                        "train_acc": 0.748060963057704,
                        "train_loss": 2.073860572382075,
                        "val_acc": 0.7365755601923261,
                        "val_ce_original": 0.537445794315579
                      },
                      "21-30": {
                        "gradient_l2": 22.224962075551346,
                        "train_acc": 0.7535850132439994,
                        "train_loss": 2.0379332037808613,
                        "val_acc": 0.7405706528731127,
                        "val_ce_original": 0.5376295357245451
                      },
                      "81-90": {
                        "gradient_l2": 19.00739385286967,
                        "train_acc": 0.7720656650600184,
                        "train_loss": 1.9090411797724063,
                        "val_acc": 0.7376280316193732,
                        "val_ce_original": 0.5458120839867578
                      },
                      "91-100": {
                        "gradient_l2": 19.727618561850655,
                        "train_acc": 0.7727377076625791,
                        "train_loss": 1.9046931690804985,
                        "val_acc": 0.736316318090444,
                        "val_ce_original": 0.551154703388137
                      }
                    }
                  }
                }
              },
              "direction": false,
              "parameter_saving_pct": -1.1649457241196717,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "Even": {
                  "accuracy_pp": 71.95333685078268,
                  "kappa": 0.4390667370156534,
                  "macro_f1": 0.7172442227691253,
                  "nll": 0.5734066000660535,
                  "parameters": 7642,
                  "recall": [
                    0.7015823615152822,
                    0.7374843755003715
                  ]
                },
                "Half": {
                  "accuracy_pp": 72.09179574311153,
                  "kappa": 0.4418359148622306,
                  "macro_f1": 0.7184334746683184,
                  "nll": 0.5654629770722049,
                  "parameters": 7554,
                  "recall": [
                    0.6934505584015388,
                    0.7483853564606919
                  ]
                },
                "Order": {
                  "accuracy_pp": 71.76546838376044,
                  "kappa": 0.4353093676752088,
                  "macro_f1": 0.7146692739736554,
                  "nll": 0.5740427445826632,
                  "parameters": 7642,
                  "recall": [
                    0.683852454105292,
                    0.7514569135699166
                  ]
                }
              },
              "support": false
            },
            "Zhou2016": {
              "candidate_reference": {
                "by_person_pp": [
                  -3.361344537815126,
                  -3.0,
                  0.5,
                  1.6666666666666667
                ],
                "by_seed_pp": [
                  -3.03828197945845,
                  0.9409430438842203
                ],
                "fixed_trial_seed": 37,
                "harmed": 0,
                "left": "Order",
                "lost_trial_seed": 47,
                "mean_pp": -1.048669467787115,
                "person_seed_pp": [
                  [
                    -5.042016806722689,
                    -1.680672268907563
                  ],
                  [
                    -5.0,
                    -1.0
                  ],
                  [
                    -1.0,
                    2.0
                  ],
                  [
                    -1.1111111111111112,
                    4.444444444444445
                  ]
                ],
                "right": "Half",
                "risk_pass": true,
                "severe": 0,
                "wins": 2
              },
              "controls": {
                "Even": {
                  "candidate_control": {
                    "by_person_pp": [
                      0.8403361344537815,
                      -0.5,
                      1.0,
                      1.6666666666666667
                    ],
                    "by_seed_pp": [
                      0.9878618113912232,
                      0.515639589169001
                    ],
                    "fixed_trial_seed": 44,
                    "harmed": 0,
                    "left": "Order",
                    "lost_trial_seed": 38,
                    "mean_pp": 0.751750700280112,
                    "person_seed_pp": [
                      [
                        0.8403361344537815,
                        0.8403361344537815
                      ],
                      [
                        0.0,
                        -1.0
                      ],
                      [
                        2.0,
                        0.0
                      ],
                      [
                        1.1111111111111112,
                        2.2222222222222223
                      ]
                    ],
                    "right": "Even",
                    "risk_pass": true,
                    "severe": 0,
                    "wins": 3
                  },
                  "control_reference": {
                    "by_person_pp": [
                      -4.201680672268908,
                      -2.5,
                      -0.5,
                      0.0
                    ],
                    "by_seed_pp": [
                      -4.026143790849673,
                      0.42530345471521946
                    ],
                    "fixed_trial_seed": 32,
                    "harmed": 0,
                    "left": "Even",
                    "lost_trial_seed": 48,
                    "mean_pp": -1.800420168067227,
                    "person_seed_pp": [
                      [
                        -5.882352941176471,
                        -2.5210084033613445
                      ],
                      [
                        -5.0,
                        0.0
                      ],
                      [
                        -3.0,
                        2.0
                      ],
                      [
                        -2.2222222222222223,
                        2.2222222222222223
                      ]
                    ],
                    "right": "Half",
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
                  "Even": {
                    "selected": {
                      "gradient_l2": 5.273490935564041,
                      "train_acc": 0.9995098039215686,
                      "train_loss": 0.08385481566074304,
                      "val_acc": 0.8835989641268076,
                      "val_ce_original": 0.3513537812978029
                    },
                    "selected_epoch_median": 49.0,
                    "spikes": {
                      "fit-Even-Zhou2016-seed1-outer2": {
                        "train_loss": [
                          81
                        ],
                        "val_ce_original": []
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 22.55468863248825,
                        "train_acc": 0.8760909771209893,
                        "train_loss": 1.2044727991335094,
                        "val_acc": 0.5071320564516129,
                        "val_ce_original": 4.7581521511077876
                      },
                      "11-20": {
                        "gradient_l2": 9.311931949853896,
                        "train_acc": 0.9931548117641584,
                        "train_loss": 0.23998655439354477,
                        "val_acc": 0.6589752502780868,
                        "val_ce_original": 1.4548302061855791
                      },
                      "21-30": {
                        "gradient_l2": 6.429592089354992,
                        "train_acc": 0.9974637126245165,
                        "train_loss": 0.11326140915043653,
                        "val_acc": 0.8219810205784205,
                        "val_ce_original": 0.39741674382239583
                      },
                      "81-90": {
                        "gradient_l2": 3.089880522340536,
                        "train_acc": 0.999697847291227,
                        "train_loss": 0.02391725573834265,
                        "val_acc": 0.8297331236095662,
                        "val_ce_original": 0.43013640251010654
                      },
                      "91-100": {
                        "gradient_l2": 3.800353315472603,
                        "train_acc": 0.9991721422793605,
                        "train_loss": 0.026296271367755253,
                        "val_acc": 0.8328561683120133,
                        "val_ce_original": 0.4319665065035224
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 8.84945647418499,
                      "train_acc": 0.9955078846769756,
                      "train_loss": 0.10133139853132889,
                      "val_acc": 0.8897863946051168,
                      "val_ce_original": 0.35700783133506775
                    },
                    "selected_epoch_median": 41.0,
                    "spikes": {
                      "fit-Half-Zhou2016-seed1-outer2": {
                        "train_loss": [
                          81
                        ],
                        "val_ce_original": []
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 23.94899764060974,
                        "train_acc": 0.8662629768855747,
                        "train_loss": 1.281423736549914,
                        "val_acc": 0.5031439012096774,
                        "val_ce_original": 5.144368190318346
                      },
                      "11-20": {
                        "gradient_l2": 11.189110815525055,
                        "train_acc": 0.9877794025260531,
                        "train_loss": 0.28558739959262314,
                        "val_acc": 0.6470570599276974,
                        "val_ce_original": 1.6617818046361208
                      },
                      "21-30": {
                        "gradient_l2": 8.08855580687523,
                        "train_acc": 0.9951482247757403,
                        "train_loss": 0.1406360502820462,
                        "val_acc": 0.8327308120133481,
                        "val_ce_original": 0.39290716759860517
                      },
                      "81-90": {
                        "gradient_l2": 4.094877592474222,
                        "train_acc": 0.9990709277044616,
                        "train_loss": 0.032075160153908655,
                        "val_acc": 0.8306797048804226,
                        "val_ce_original": 0.43053295426070687
                      },
                      "91-100": {
                        "gradient_l2": 5.096013794839383,
                        "train_acc": 0.9988161102602426,
                        "train_loss": 0.0364547540404601,
                        "val_acc": 0.8345218645717463,
                        "val_ce_original": 0.43540412373840814
                      }
                    }
                  },
                  "Order": {
                    "selected": {
                      "gradient_l2": 7.9628473818302155,
                      "train_acc": 0.9979588650691325,
                      "train_loss": 0.09138773026643321,
                      "val_acc": 0.8894453038097887,
                      "val_ce_original": 0.3477071151137352
                    },
                    "selected_epoch_median": 50.5,
                    "spikes": {
                      "fit-Order-Zhou2016-seed1-outer2": {
                        "train_loss": [
                          81
                        ],
                        "val_ce_original": []
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 22.658498191833495,
                        "train_acc": 0.8758375540290106,
                        "train_loss": 1.2065919543616475,
                        "val_acc": 0.5086126512096774,
                        "val_ce_original": 4.884103312343359
                      },
                      "11-20": {
                        "gradient_l2": 9.697167938947677,
                        "train_acc": 0.9929931738331239,
                        "train_loss": 0.24644412088673562,
                        "val_acc": 0.6570116970244717,
                        "val_ce_original": 1.5368503410369156
                      },
                      "21-30": {
                        "gradient_l2": 6.650029984116554,
                        "train_acc": 0.997213948210165,
                        "train_loss": 0.11705611197976395,
                        "val_acc": 0.8343782588292548,
                        "val_ce_original": 0.3935735020786524
                      },
                      "81-90": {
                        "gradient_l2": 3.1476147197186948,
                        "train_acc": 0.9995900886705373,
                        "train_loss": 0.024645463054184802,
                        "val_acc": 0.8396160664627363,
                        "val_ce_original": 0.43135379571467636
                      },
                      "91-100": {
                        "gradient_l2": 3.8217272538691756,
                        "train_acc": 0.9992324689718132,
                        "train_loss": 0.027100769249955192,
                        "val_acc": 0.8391148585233592,
                        "val_ce_original": 0.4286295108497143
                      }
                    }
                  }
                }
              },
              "direction": false,
              "parameter_saving_pct": -9.590699927343183,
              "reversal": false,
              "risk_pass": true,
              "summary": {
                "Even": {
                  "accuracy_pp": 78.81209150326796,
                  "kappa": 0.5760170880286675,
                  "macro_f1": 0.7851575852273114,
                  "nll": 0.5960852936612492,
                  "parameters": 9050,
                  "recall": [
                    0.7795833333333334,
                    0.7961911487758946
                  ]
                },
                "Half": {
                  "accuracy_pp": 80.6125116713352,
                  "kappa": 0.6122742435858501,
                  "macro_f1": 0.8047196519629318,
                  "nll": 0.5565454278312798,
                  "parameters": 8258,
                  "recall": [
                    0.7848611111111112,
                    0.8274529190207156
                  ]
                },
                "Order": {
                  "accuracy_pp": 79.56384220354809,
                  "kappa": 0.5911726016325014,
                  "macro_f1": 0.794374572601912,
                  "nll": 0.5351204623470198,
                  "parameters": 9050,
                  "recall": [
                    0.79875,
                    0.7923069679849342
                  ]
                }
              },
              "support": false
            }
          },
          "disposition": "RISK_STOP",
          "equal_dataset_delta_pp": -1.245631371687551,
          "fit_count": 216,
          "fit_seal_sha256": "fe75081c4e26319a4ef2a8621e59af07918856bb270704bad43c8e0ae9b82fda",
          "hosts_sha256": "12dbf1eacebd6b348e753c8a8180c1a802207791cf34abeeb4fcf7272fa7d90e",
          "intake_proof": {
            "analysis_receipt_sha256": "27f621cd18de78b92140a7b8d5072f9cf539dc76e3c06dc2144f7cf48a2f42f8",
            "artifact_manifest_sha256": "2c1be822c5c12bb2c4615d59d796b8373214ca2a00c7b2201d15311868f7ea19",
            "contract_sha256": "6f144a60d4bf8d49723f36c083312a29d678a2537df04a963015377f8b54bcc1",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-27_mvcnet_order_lab10-full-w1",
            "transaction_id": "2026-12-27_mvcnet_order_lab10-tx",
            "transfer_bytes": 54280886,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "round_id": "mvcnet-md5-order-v1",
          "run_id": "2026-12-27_mvcnet_order_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "Half",
              "outer": 5,
              "primary_acc_ties": 3,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 24,
              "seed": 0,
              "source_only_shadow_epoch": 34,
              "task_id": "fit-Half-BNCI2014002-seed0-outer5"
            },
            {
              "arm": "Even",
              "outer": 2,
              "primary_acc_ties": 2,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 42,
              "seed": 0,
              "source_only_shadow_epoch": 46,
              "task_id": "fit-Even-BNCI2014004-seed0-outer2"
            },
            {
              "arm": "Half",
              "outer": 11,
              "primary_acc_ties": 3,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 78,
              "seed": 1,
              "source_only_shadow_epoch": 70,
              "task_id": "fit-Half-BNCI2014002-seed1-outer11"
            }
          ],
          "supporting_datasets": 0,
          "transaction_id": "2026-12-27_mvcnet_order_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "RISK_STOP",
        "round_id": "mvcnet-md5-order-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-order-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-order-v1",
      "round_id": "mvcnet-md5-order-v1",
      "run": {
        "bundle_id": "2026-12-27_mvcnet_order_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 4.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 444,
        "recorded_at": "2026-12-27T07:52:55.000211+00:00",
        "round_id": "mvcnet-md5-order-v1",
        "run_prefix": "2026-12-27_mvcnet_order_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-27T07:56:48.952610+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-27_mvcnet_order_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-27T07:57:39.241686+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-27_mvcnet_order_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T07:58:48.882454+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-27_mvcnet_order_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "6f144a60d4bf8d49723f36c083312a29d678a2537df04a963015377f8b54bcc1",
                "execution_seconds": 65.72417640686035,
                "queue_seconds": 0.8473904132843018,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_order_lab10-full-w1",
                "transaction_id": "2026-12-27_mvcnet_order_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 66.57156682014465
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T08:35:07.995455+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-27_mvcnet_order_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "6f144a60d4bf8d49723f36c083312a29d678a2537df04a963015377f8b54bcc1",
                "execution_seconds": 2243.3195712566376,
                "queue_seconds": 1.7779710292816162,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_order_lab10-full-w1",
                "transaction_id": "2026-12-27_mvcnet_order_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2245.097542285919
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T08:46:01.723419+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-27_mvcnet_order_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "6f144a60d4bf8d49723f36c083312a29d678a2537df04a963015377f8b54bcc1",
                "execution_seconds": 2896.896016597748,
                "queue_seconds": 2.5618770122528076,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_order_lab10-full-w1",
                "transaction_id": "2026-12-27_mvcnet_order_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2899.4578936100006
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T08:49:24.365025+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-27_mvcnet_order_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "6f144a60d4bf8d49723f36c083312a29d678a2537df04a963015377f8b54bcc1",
                "execution_seconds": 2948.982497692108,
                "queue_seconds": 2.5618770122528076,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_order_lab10-full-w1",
                "transaction_id": "2026-12-27_mvcnet_order_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2951.544374704361
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-27T08:59:06.316124+00:00",
            "result": {
              "analysis_receipt_sha256": "27f621cd18de78b92140a7b8d5072f9cf539dc76e3c06dc2144f7cf48a2f42f8",
              "artifact_manifest_sha256": "2c1be822c5c12bb2c4615d59d796b8373214ca2a00c7b2201d15311868f7ea19",
              "contract_sha256": "6f144a60d4bf8d49723f36c083312a29d678a2537df04a963015377f8b54bcc1",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-27_mvcnet_order_lab10-full-w1",
              "transaction_id": "2026-12-27_mvcnet_order_lab10-tx",
              "transfer_bytes": 54280886,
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
        "mvcnet_multidataset_v5_analysis": {
          "check_count": 144,
          "contract_sha256": "1f376764e4654ce992fdb601033dbf98af451af355a104ad63bd3374377c40f2",
          "datasets": {
            "BNCI2014001": {
              "candidate_reference": {
                "by_person_pp": [
                  -2.170138888888889,
                  -2.517361111111111,
                  -3.8194444444444446,
                  1.9097222222222223,
                  3.645833333333333,
                  -0.6076388888888888,
                  0.0,
                  -1.9965277777777777,
                  -0.6944444444444444
                ],
                "by_seed_pp": [
                  0.5015432098765432,
                  -1.8904320987654322
                ],
                "fixed_trial_seed": 707,
                "harmed": 0,
                "left": "Focus",
                "lost_trial_seed": 779,
                "mean_pp": -0.6944444444444444,
                "person_seed_pp": [
                  [
                    -3.9930555555555554,
                    -0.3472222222222222
                  ],
                  [
                    -1.9097222222222223,
                    -3.125
                  ],
                  [
                    -5.902777777777778,
                    -1.7361111111111112
                  ],
                  [
                    2.2569444444444446,
                    1.5625
                  ],
                  [
                    6.770833333333333,
                    0.5208333333333334
                  ],
                  [
                    3.8194444444444446,
                    -5.034722222222222
                  ],
                  [
                    1.5625,
                    -1.5625
                  ],
                  [
                    -1.0416666666666667,
                    -2.951388888888889
                  ],
                  [
                    2.951388888888889,
                    -4.340277777777778
                  ]
                ],
                "right": "Half",
                "risk_pass": true,
                "severe": 0,
                "wins": 2
              },
              "controls": {},
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Focus": {
                    "selected": {
                      "gradient_l2": 36.07986471388075,
                      "train_acc": 0.8163647342995168,
                      "train_loss": 1.936537564143367,
                      "val_acc": 0.7771192528735632,
                      "val_ce_original": 0.611382716121497
                    },
                    "selected_epoch_median": 69.0,
                    "spikes": {
                      "fit-Focus-BNCI2014001-seed0-outer0": {
                        "train_loss": [],
                        "val_ce_original": [
                          78
                        ]
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 45.59962191051906,
                        "train_acc": 0.6090489130434783,
                        "train_loss": 3.7853624689967242,
                        "val_acc": 0.61821719348659,
                        "val_ce_original": 0.9425442259620735
                      },
                      "11-20": {
                        "gradient_l2": 46.11667745378282,
                        "train_acc": 0.732157306763285,
                        "train_loss": 2.7536282816837576,
                        "val_acc": 0.7162535919540229,
                        "val_ce_original": 0.7267518037336844
                      },
                      "21-30": {
                        "gradient_l2": 44.68033044603136,
                        "train_acc": 0.7629770531400966,
                        "train_loss": 2.460391152373219,
                        "val_acc": 0.7325730363984674,
                        "val_ce_original": 0.6902024713379366
                      },
                      "81-90": {
                        "gradient_l2": 33.77741129133436,
                        "train_acc": 0.8237605676328502,
                        "train_loss": 1.8509638898559915,
                        "val_acc": 0.7126676245210728,
                        "val_ce_original": 0.8297304091740537
                      },
                      "91-100": {
                        "gradient_l2": 36.929607137044265,
                        "train_acc": 0.8269414251207728,
                        "train_loss": 1.8193591944787693,
                        "val_acc": 0.6991977969348658,
                        "val_ce_original": 0.8913583151389051
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 37.25376319885254,
                      "train_acc": 0.8260718599033816,
                      "train_loss": 1.8346545508423984,
                      "val_acc": 0.7747246168582377,
                      "val_ce_original": 0.6260049163191408
                    },
                    "selected_epoch_median": 73.5,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 45.03954439163208,
                        "train_acc": 0.6133484299516908,
                        "train_loss": 3.751425830306221,
                        "val_acc": 0.621264367816092,
                        "val_ce_original": 0.9399307081986356
                      },
                      "11-20": {
                        "gradient_l2": 45.544182766808404,
                        "train_acc": 0.738822463768116,
                        "train_loss": 2.6944327657135965,
                        "val_acc": 0.7139427681992336,
                        "val_ce_original": 0.729615737343276
                      },
                      "21-30": {
                        "gradient_l2": 44.556015502081976,
                        "train_acc": 0.7725558574879225,
                        "train_loss": 2.3717548885107953,
                        "val_acc": 0.7342313218390806,
                        "val_ce_original": 0.6880465057381877
                      },
                      "81-90": {
                        "gradient_l2": 36.18765081829494,
                        "train_acc": 0.8311065821256038,
                        "train_loss": 1.7799352779070996,
                        "val_acc": 0.7263290229885058,
                        "val_ce_original": 0.787674780294851
                      },
                      "91-100": {
                        "gradient_l2": 38.4392876095242,
                        "train_acc": 0.8339160628019324,
                        "train_loss": 1.7480945974873856,
                        "val_acc": 0.7160680076628352,
                        "val_ce_original": 0.8383627846837043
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
                "Focus": {
                  "accuracy_pp": 61.65123456790124,
                  "kappa": 0.48868312757201643,
                  "macro_f1": 0.603118208535036,
                  "nll": 1.1838115947888828,
                  "parameters": 11844,
                  "recall": [
                    0.59375,
                    0.636574074074074,
                    0.6010802469135803,
                    0.6346450617283952
                  ]
                },
                "Half": {
                  "accuracy_pp": 62.34567901234568,
                  "kappa": 0.4979423868312757,
                  "macro_f1": 0.610205494799996,
                  "nll": 1.198593784941459,
                  "parameters": 11844,
                  "recall": [
                    0.6234567901234568,
                    0.6589506172839507,
                    0.5837191358024691,
                    0.6277006172839507
                  ]
                }
              },
              "support": false
            },
            "BNCI2014002": {
              "candidate_reference": {
                "by_person_pp": [
                  -2.1875,
                  -1.25,
                  5.9375,
                  0.625,
                  1.875,
                  0.0,
                  -5.9375,
                  -3.4375,
                  -0.3125,
                  -2.8125,
                  -0.9375,
                  5.0,
                  -1.5625,
                  -3.4375
                ],
                "by_seed_pp": [
                  -0.9821428571428571,
                  -0.22321428571428573
                ],
                "fixed_trial_seed": 261,
                "harmed": 1,
                "left": "Focus",
                "lost_trial_seed": 288,
                "mean_pp": -0.6026785714285714,
                "person_seed_pp": [
                  [
                    -0.625,
                    -3.75
                  ],
                  [
                    -0.625,
                    -1.875
                  ],
                  [
                    7.5,
                    4.375
                  ],
                  [
                    4.375,
                    -3.125
                  ],
                  [
                    1.875,
                    1.875
                  ],
                  [
                    -3.125,
                    3.125
                  ],
                  [
                    -4.375,
                    -7.5
                  ],
                  [
                    -6.25,
                    -0.625
                  ],
                  [
                    1.875,
                    -2.5
                  ],
                  [
                    -3.75,
                    -1.875
                  ],
                  [
                    -2.5,
                    0.625
                  ],
                  [
                    1.875,
                    8.125
                  ],
                  [
                    -4.375,
                    1.25
                  ],
                  [
                    -5.625,
                    -1.25
                  ]
                ],
                "right": "Half",
                "risk_pass": true,
                "severe": 0,
                "wins": 4
              },
              "controls": {},
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Focus": {
                    "selected": {
                      "gradient_l2": 23.86823504311698,
                      "train_acc": 0.8685611263736265,
                      "train_loss": 1.2058013906845682,
                      "val_acc": 0.8064903846153845,
                      "val_ce_original": 0.5158552912501048
                    },
                    "selected_epoch_median": 64.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 28.12510209764753,
                        "train_acc": 0.7477206387362638,
                        "train_loss": 2.0448462225005524,
                        "val_acc": 0.670415521978022,
                        "val_ce_original": 1.4267821535087972
                      },
                      "11-20": {
                        "gradient_l2": 27.299554061889648,
                        "train_acc": 0.81361821771978,
                        "train_loss": 1.6232677300388993,
                        "val_acc": 0.743861607142857,
                        "val_ce_original": 0.5723370538378248
                      },
                      "21-30": {
                        "gradient_l2": 26.248649740219115,
                        "train_acc": 0.8340208619505495,
                        "train_loss": 1.4743573727843524,
                        "val_acc": 0.7587912087912089,
                        "val_ce_original": 0.5525818515721025
                      },
                      "81-90": {
                        "gradient_l2": 21.903306300299512,
                        "train_acc": 0.8859632554945055,
                        "train_loss": 1.0783108991990376,
                        "val_acc": 0.7664835164835164,
                        "val_ce_original": 0.6317490597578638
                      },
                      "91-100": {
                        "gradient_l2": 20.973915702956067,
                        "train_acc": 0.8914513221153845,
                        "train_loss": 1.0200842395138283,
                        "val_acc": 0.7649467719780221,
                        "val_ce_original": 0.6482032197204476
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 22.505739552634104,
                      "train_acc": 0.8762877747252747,
                      "train_loss": 1.1637023541216667,
                      "val_acc": 0.8045157967032966,
                      "val_ce_original": 0.5238200765179128
                    },
                    "selected_epoch_median": 60.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.741098935263494,
                        "train_acc": 0.7501523866758243,
                        "train_loss": 2.0230232944937194,
                        "val_acc": 0.6740985576923075,
                        "val_ce_original": 1.411787345937016
                      },
                      "11-20": {
                        "gradient_l2": 27.89811353002276,
                        "train_acc": 0.8182692307692305,
                        "train_loss": 1.5929100259483513,
                        "val_acc": 0.7422046703296703,
                        "val_ce_original": 0.5816083559196213
                      },
                      "21-30": {
                        "gradient_l2": 26.19614872932434,
                        "train_acc": 0.8402665693681318,
                        "train_loss": 1.431259904302411,
                        "val_acc": 0.759314903846154,
                        "val_ce_original": 0.5572423836862553
                      },
                      "81-90": {
                        "gradient_l2": 22.484664876120434,
                        "train_acc": 0.8922390109890111,
                        "train_loss": 1.0188719772662105,
                        "val_acc": 0.7672991071428571,
                        "val_ce_original": 0.6246154473448288
                      },
                      "91-100": {
                        "gradient_l2": 20.947620919772557,
                        "train_acc": 0.8984396462912088,
                        "train_loss": 0.9678859479029428,
                        "val_acc": 0.7648609203296705,
                        "val_ce_original": 0.6515319512928931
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
                "Focus": {
                  "accuracy_pp": 71.29464285714286,
                  "kappa": 0.42589285714285713,
                  "macro_f1": 0.6922084051249507,
                  "nll": 0.7914233080935796,
                  "parameters": 8322,
                  "recall": [
                    0.744642857142857,
                    0.6812500000000002
                  ]
                },
                "Half": {
                  "accuracy_pp": 71.89732142857143,
                  "kappa": 0.43794642857142857,
                  "macro_f1": 0.7019476461838066,
                  "nll": 0.7509438829795767,
                  "parameters": 8322,
                  "recall": [
                    0.7379464285714283,
                    0.7
                  ]
                }
              },
              "support": false
            },
            "BNCI2014004": {
              "candidate_reference": {
                "by_person_pp": [
                  2.083333333333333,
                  -1.1029411764705883,
                  1.25,
                  -0.33783783783783783,
                  0.7432432432432432,
                  0.2777777777777778,
                  0.7638888888888888,
                  -2.8289473684210527,
                  -0.1388888888888889
                ],
                "by_seed_pp": [
                  -0.27257908062861624,
                  0.4302741854341441
                ],
                "fixed_trial_seed": 765,
                "harmed": 0,
                "left": "Focus",
                "lost_trial_seed": 756,
                "mean_pp": 0.07884755240276393,
                "person_seed_pp": [
                  [
                    -0.6944444444444444,
                    4.861111111111111
                  ],
                  [
                    -1.3235294117647058,
                    -0.8823529411764706
                  ],
                  [
                    -0.2777777777777778,
                    2.7777777777777777
                  ],
                  [
                    -0.40540540540540543,
                    -0.2702702702702703
                  ],
                  [
                    0.8108108108108109,
                    0.6756756756756757
                  ],
                  [
                    -0.5555555555555556,
                    1.1111111111111112
                  ],
                  [
                    0.6944444444444444,
                    0.8333333333333334
                  ],
                  [
                    0.13157894736842105,
                    -5.7894736842105265
                  ],
                  [
                    -0.8333333333333334,
                    0.5555555555555556
                  ]
                ],
                "right": "Half",
                "risk_pass": true,
                "severe": 0,
                "wins": 5
              },
              "controls": {},
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Focus": {
                    "selected": {
                      "gradient_l2": 16.85194990370009,
                      "train_acc": 0.7636237009424686,
                      "train_loss": 1.951908540593657,
                      "val_acc": 0.761492710453184,
                      "val_ce_original": 0.5115944885341976
                    },
                    "selected_epoch_median": 68.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.848275597890222,
                        "train_acc": 0.7195441738089591,
                        "train_loss": 2.2313682070574337,
                        "val_acc": 0.723345927719119,
                        "val_ce_original": 0.5541818133053685
                      },
                      "11-20": {
                        "gradient_l2": 22.987787511613632,
                        "train_acc": 0.7446923174613238,
                        "train_loss": 2.094419729098761,
                        "val_acc": 0.7366140895002705,
                        "val_ce_original": 0.5351550300102718
                      },
                      "21-30": {
                        "gradient_l2": 22.324130227830675,
                        "train_acc": 0.7496501343460762,
                        "train_loss": 2.0637835769047346,
                        "val_acc": 0.7406866143893233,
                        "val_ce_original": 0.534277826467017
                      },
                      "81-90": {
                        "gradient_l2": 18.677285867267184,
                        "train_acc": 0.7672347565810709,
                        "train_loss": 1.9367656991906363,
                        "val_acc": 0.7338852659209286,
                        "val_ce_original": 0.549464761028629
                      },
                      "91-100": {
                        "gradient_l2": 17.254961511823865,
                        "train_acc": 0.7672864693965421,
                        "train_loss": 1.9331185154897819,
                        "val_acc": 0.735617823510832,
                        "val_ce_original": 0.5453048359559118
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 29.396864626142715,
                      "train_acc": 0.7635749296857466,
                      "train_loss": 1.9729207859461368,
                      "val_acc": 0.7629328327172782,
                      "val_ce_original": 0.5163021076076056
                    },
                    "selected_epoch_median": 63.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 27.747281016243832,
                        "train_acc": 0.7210142019958119,
                        "train_loss": 2.2225908607020206,
                        "val_acc": 0.7219030960321976,
                        "val_ce_original": 0.5562001990731698
                      },
                      "11-20": {
                        "gradient_l2": 22.898608907063803,
                        "train_acc": 0.7462291523610488,
                        "train_loss": 2.084005482442666,
                        "val_acc": 0.7369011335466182,
                        "val_ce_original": 0.5360590279044231
                      },
                      "21-30": {
                        "gradient_l2": 22.277649996015764,
                        "train_acc": 0.7522171057088556,
                        "train_loss": 2.0530790658358655,
                        "val_acc": 0.7399862211807139,
                        "val_ce_original": 0.5357812996510758
                      },
                      "81-90": {
                        "gradient_l2": 17.967496161990695,
                        "train_acc": 0.7687471626480322,
                        "train_loss": 1.9341952411359928,
                        "val_acc": 0.7362495607853923,
                        "val_ce_original": 0.546173781218507
                      },
                      "91-100": {
                        "gradient_l2": 17.389613019095528,
                        "train_acc": 0.7694763147398196,
                        "train_loss": 1.9278462369514715,
                        "val_acc": 0.7351610892982223,
                        "val_ce_original": 0.5514026012951829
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
                "Focus": {
                  "accuracy_pp": 72.1706432955143,
                  "kappa": 0.4434128659102859,
                  "macro_f1": 0.7186732936460456,
                  "nll": 0.5603871720361018,
                  "parameters": 7554,
                  "recall": [
                    0.7048021318532154,
                    0.7386107340570705
                  ]
                },
                "Half": {
                  "accuracy_pp": 72.09179574311153,
                  "kappa": 0.4418359148622306,
                  "macro_f1": 0.7184334746683184,
                  "nll": 0.5654629770722049,
                  "parameters": 7554,
                  "recall": [
                    0.6934505584015388,
                    0.7483853564606919
                  ]
                }
              },
              "support": false
            },
            "Zhou2016": {
              "candidate_reference": {
                "by_person_pp": [
                  -1.680672268907563,
                  -6.0,
                  0.0,
                  1.6666666666666667
                ],
                "by_seed_pp": [
                  -2.534780578898226,
                  -0.4722222222222222
                ],
                "fixed_trial_seed": 38,
                "harmed": 1,
                "left": "Focus",
                "lost_trial_seed": 51,
                "mean_pp": -1.503501400560224,
                "person_seed_pp": [
                  [
                    -3.361344537815126,
                    0.0
                  ],
                  [
                    -9.0,
                    -3.0
                  ],
                  [
                    0.0,
                    0.0
                  ],
                  [
                    2.2222222222222223,
                    1.1111111111111112
                  ]
                ],
                "right": "Half",
                "risk_pass": true,
                "severe": 0,
                "wins": 1
              },
              "controls": {},
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "Focus": {
                    "selected": {
                      "gradient_l2": 7.504901170730591,
                      "train_acc": 0.9969467193201447,
                      "train_loss": 0.08306391665246338,
                      "val_acc": 0.8818609218576196,
                      "val_ce_original": 0.3505511675029993
                    },
                    "selected_epoch_median": 56.0,
                    "spikes": {
                      "fit-Focus-Zhou2016-seed1-outer2": {
                        "train_loss": [
                          81
                        ],
                        "val_ce_original": []
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 25.57111394405365,
                        "train_acc": 0.8525361137230266,
                        "train_loss": 1.3463416056707502,
                        "val_acc": 0.5088646673387097,
                        "val_ce_original": 5.0347527951002125
                      },
                      "11-20": {
                        "gradient_l2": 13.35628419518471,
                        "train_acc": 0.9838146466181056,
                        "train_loss": 0.33542555212043224,
                        "val_acc": 0.6517482532675195,
                        "val_ce_original": 1.6908893700689076
                      },
                      "21-30": {
                        "gradient_l2": 9.345688149333,
                        "train_acc": 0.993636392798778,
                        "train_loss": 0.1644602785469033,
                        "val_acc": 0.8339135497775305,
                        "val_ce_original": 0.398153673671186
                      },
                      "81-90": {
                        "gradient_l2": 5.365533190220594,
                        "train_acc": 0.9981514781502437,
                        "train_loss": 0.04206676135654561,
                        "val_acc": 0.8410962267102335,
                        "val_ce_original": 0.43304507713764906
                      },
                      "91-100": {
                        "gradient_l2": 5.736595705896615,
                        "train_acc": 0.9987703626752948,
                        "train_loss": 0.042267565180372904,
                        "val_acc": 0.8315778382230256,
                        "val_ce_original": 0.4462070178240537
                      }
                    }
                  },
                  "Half": {
                    "selected": {
                      "gradient_l2": 8.84945647418499,
                      "train_acc": 0.9955078846769756,
                      "train_loss": 0.10133139853132889,
                      "val_acc": 0.8897863946051168,
                      "val_ce_original": 0.35700783133506775
                    },
                    "selected_epoch_median": 41.0,
                    "spikes": {
                      "fit-Half-Zhou2016-seed1-outer2": {
                        "train_loss": [
                          81
                        ],
                        "val_ce_original": []
                      }
                    },
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 23.94899764060974,
                        "train_acc": 0.8662629768855747,
                        "train_loss": 1.281423736549914,
                        "val_acc": 0.5031439012096774,
                        "val_ce_original": 5.144368190318346
                      },
                      "11-20": {
                        "gradient_l2": 11.189110815525055,
                        "train_acc": 0.9877794025260531,
                        "train_loss": 0.28558739959262314,
                        "val_acc": 0.6470570599276974,
                        "val_ce_original": 1.6617818046361208
                      },
                      "21-30": {
                        "gradient_l2": 8.08855580687523,
                        "train_acc": 0.9951482247757403,
                        "train_loss": 0.1406360502820462,
                        "val_acc": 0.8327308120133481,
                        "val_ce_original": 0.39290716759860517
                      },
                      "81-90": {
                        "gradient_l2": 4.094877592474222,
                        "train_acc": 0.9990709277044616,
                        "train_loss": 0.032075160153908655,
                        "val_acc": 0.8306797048804226,
                        "val_ce_original": 0.43053295426070687
                      },
                      "91-100": {
                        "gradient_l2": 5.096013794839383,
                        "train_acc": 0.9988161102602426,
                        "train_loss": 0.0364547540404601,
                        "val_acc": 0.8345218645717463,
                        "val_ce_original": 0.43540412373840814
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
                "Focus": {
                  "accuracy_pp": 79.10901027077497,
                  "kappa": 0.5820686117753994,
                  "macro_f1": 0.7889375651534669,
                  "nll": 0.6452406218722363,
                  "parameters": 8258,
                  "recall": [
                    0.7747222222222222,
                    0.8072033898305084
                  ]
                },
                "Half": {
                  "accuracy_pp": 80.6125116713352,
                  "kappa": 0.6122742435858501,
                  "macro_f1": 0.8047196519629318,
                  "nll": 0.5565454278312798,
                  "parameters": 8258,
                  "recall": [
                    0.7848611111111112,
                    0.8274529190207156
                  ]
                }
              },
              "support": false
            }
          },
          "disposition": "INSUFFICIENT_JOINT_SUPPORT",
          "equal_dataset_delta_pp": -0.680444216007619,
          "fit_count": 144,
          "fit_seal_sha256": "b0b7e93ceaea343f1b3332c0f8a633613aa66852a40b8d9b271878f45b226344",
          "hosts_sha256": "12dbf1eacebd6b348e753c8a8180c1a802207791cf34abeeb4fcf7272fa7d90e",
          "intake_proof": {
            "analysis_receipt_sha256": "2a75f6d8b02b06cbbf56e9063acd5071c5b063c845738563b7d57c68033568ee",
            "artifact_manifest_sha256": "31dca9f09696d3e31a9a658933221694e2e72941067c6d222ab755cf52c51593",
            "contract_sha256": "1f376764e4654ce992fdb601033dbf98af451af355a104ad63bd3374377c40f2",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-27_mvcnet_focus_lab10-full-w1",
            "transaction_id": "2026-12-27_mvcnet_focus_lab10-tx",
            "transfer_bytes": 36188621,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "round_id": "mvcnet-md5-focus-v1",
          "run_id": "2026-12-27_mvcnet_focus_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "Half",
              "outer": 5,
              "primary_acc_ties": 3,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 24,
              "seed": 0,
              "source_only_shadow_epoch": 34,
              "task_id": "fit-Half-BNCI2014002-seed0-outer5"
            },
            {
              "arm": "Half",
              "outer": 11,
              "primary_acc_ties": 3,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 78,
              "seed": 1,
              "source_only_shadow_epoch": 70,
              "task_id": "fit-Half-BNCI2014002-seed1-outer11"
            },
            {
              "arm": "Focus",
              "outer": 6,
              "primary_acc_ties": 1,
              "primary_ce_tiebreaks": 0,
              "primary_epoch": 45,
              "seed": 1,
              "source_only_shadow_epoch": 53,
              "task_id": "fit-Focus-BNCI2014004-seed1-outer6"
            }
          ],
          "supporting_datasets": 0,
          "transaction_id": "2026-12-27_mvcnet_focus_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "INSUFFICIENT_JOINT_SUPPORT",
        "round_id": "mvcnet-md5-focus-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-md5-focus-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-md5-focus-v1",
      "round_id": "mvcnet-md5-focus-v1",
      "run": {
        "bundle_id": "2026-12-27_mvcnet_focus_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 3.1,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 296,
        "recorded_at": "2026-12-27T09:28:07.475735+00:00",
        "round_id": "mvcnet-md5-focus-v1",
        "run_prefix": "2026-12-27_mvcnet_focus_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-27T09:33:16.391680+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-27_mvcnet_focus_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-27T09:34:07.431322+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-27_mvcnet_focus_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T09:35:09.895547+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-27_mvcnet_focus_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "1f376764e4654ce992fdb601033dbf98af451af355a104ad63bd3374377c40f2",
                "execution_seconds": 57.47130560874939,
                "queue_seconds": 2.0502467155456543,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_focus_lab10-full-w1",
                "transaction_id": "2026-12-27_mvcnet_focus_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 59.521552324295044
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T09:49:16.571790+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-27_mvcnet_focus_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "1f376764e4654ce992fdb601033dbf98af451af355a104ad63bd3374377c40f2",
                "execution_seconds": 904.1613595485687,
                "queue_seconds": 2.0502467155456543,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_focus_lab10-full-w1",
                "transaction_id": "2026-12-27_mvcnet_focus_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 906.2116062641144
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T10:08:53.277184+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-27_mvcnet_focus_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "1f376764e4654ce992fdb601033dbf98af451af355a104ad63bd3374377c40f2",
                "execution_seconds": 2080.0464746952057,
                "queue_seconds": 2.886005401611328,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_focus_lab10-full-w1",
                "transaction_id": "2026-12-27_mvcnet_focus_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2082.932480096817
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-27T10:10:40.143415+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-27_mvcnet_focus_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "1f376764e4654ce992fdb601033dbf98af451af355a104ad63bd3374377c40f2",
                "execution_seconds": 2126.2412939071655,
                "queue_seconds": 2.886005401611328,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-27_mvcnet_focus_lab10-full-w1",
                "transaction_id": "2026-12-27_mvcnet_focus_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2129.127299308777
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-27T10:18:25.006370+00:00",
            "result": {
              "analysis_receipt_sha256": "2a75f6d8b02b06cbbf56e9063acd5071c5b063c845738563b7d57c68033568ee",
              "artifact_manifest_sha256": "31dca9f09696d3e31a9a658933221694e2e72941067c6d222ab755cf52c51593",
              "contract_sha256": "1f376764e4654ce992fdb601033dbf98af451af355a104ad63bd3374377c40f2",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-27_mvcnet_focus_lab10-full-w1",
              "transaction_id": "2026-12-27_mvcnet_focus_lab10-tx",
              "transfer_bytes": 36188621,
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
        "mvcnet_multidataset_v5_analysis": {
          "check_count": 270,
          "contract_sha256": "019fe9b0c302c0be098ef6977359924d1cf3af7b5d721cf39191fe615465440c",
          "datasets": {
            "BNCI2014001": {
              "arm_means_pct": {
                "F": 60.74074074074074,
                "F4": 61.3966049382716,
                "F_E": 61.836419753086425,
                "Fa_E": 61.73996913580246,
                "M4": 59.84953703703704,
                "S": 61.994598765432094,
                "S4": 62.50385802469136,
                "S_E": 62.658179012345684
              },
              "beats_F": true,
              "bootstrap": {
                "meaning": "descriptive",
                "repeats": 10000,
                "seed": 20261223,
                "unit": "person"
              },
              "candidate_reference": {
                "by_class_net": [
                  107,
                  341,
                  98,
                  182
                ],
                "by_person_directions": [
                  [
                    -6,
                    -26
                  ],
                  [
                    60,
                    -108
                  ],
                  [
                    32,
                    7
                  ],
                  [
                    -100,
                    55
                  ],
                  [
                    2,
                    -87
                  ],
                  [
                    -153,
                    22
                  ],
                  [
                    -14,
                    -17
                  ],
                  [
                    -11,
                    53
                  ],
                  [
                    -76,
                    20
                  ]
                ],
                "by_person_net": [
                  96,
                  127,
                  10,
                  66,
                  116,
                  184,
                  73,
                  -14,
                  70
                ],
                "by_person_pp": [
                  3.3333333333333335,
                  4.409722222222222,
                  0.3472222222222222,
                  2.2916666666666665,
                  4.027777777777778,
                  6.388888888888889,
                  2.5347222222222223,
                  -0.4861111111111111,
                  2.4305555555555554
                ],
                "by_seed_directions": [
                  [
                    -76,
                    -5
                  ],
                  [
                    -68,
                    37
                  ],
                  [
                    -44,
                    -52
                  ],
                  [
                    -27,
                    -41
                  ],
                  [
                    -51,
                    -20
                  ]
                ],
                "by_seed_net": [
                  146,
                  113,
                  161,
                  116,
                  192
                ],
                "by_seed_pp": [
                  2.816358024691358,
                  2.179783950617284,
                  3.10570987654321,
                  2.2376543209876543,
                  3.7037037037037037
                ],
                "ci95_person_pp": [
                  1.539351851851852,
                  4.070216049382717
                ],
                "cross_delta": -347,
                "days_T_E": [
                  {
                    "directional_count_delta": [
                      -79,
                      -71
                    ],
                    "net": 299,
                    "pp": 2.307098765432099,
                    "right_to_wrong": 997,
                    "wrong_to_right": 1296
                  },
                  {
                    "directional_count_delta": [
                      -187,
                      -10
                    ],
                    "net": 429,
                    "pp": 3.3101851851851856,
                    "right_to_wrong": 996,
                    "wrong_to_right": 1425
                  }
                ],
                "direction_guard": true,
                "directional_count_delta": [
                  -266,
                  -81
                ],
                "directional_pp": [
                  -2.052469135802469,
                  -0.625
                ],
                "harmed_10": 0,
                "harmed_5": 0,
                "leave_one_min_net": 544,
                "leave_one_min_pp": 2.361111111111111,
                "mean_pp": 2.808641975308642,
                "net_correct": 728,
                "positive_people": 8,
                "positive_seeds": 5,
                "right_to_wrong": 1993,
                "wrong_to_right": 2721
              },
              "contrasts": {
                "F-M4": {
                  "by_class_net": [
                    -169,
                    207,
                    -17,
                    210
                  ],
                  "by_person_directions": [
                    [
                      12,
                      12
                    ],
                    [
                      27,
                      -109
                    ],
                    [
                      131,
                      14
                    ],
                    [
                      -52,
                      109
                    ],
                    [
                      0,
                      -77
                    ],
                    [
                      -125,
                      16
                    ],
                    [
                      32,
                      -96
                    ],
                    [
                      48,
                      75
                    ],
                    [
                      -68,
                      43
                    ]
                  ],
                  "by_person_net": [
                    41,
                    184,
                    -129,
                    -47,
                    73,
                    158,
                    110,
                    -168,
                    9
                  ],
                  "by_person_pp": [
                    1.4236111111111112,
                    6.388888888888889,
                    -4.479166666666667,
                    -1.6319444444444444,
                    2.5347222222222223,
                    5.486111111111111,
                    3.8194444444444446,
                    -5.833333333333333,
                    0.3125
                  ],
                  "by_seed_directions": [
                    [
                      -133,
                      114
                    ],
                    [
                      74,
                      -80
                    ],
                    [
                      34,
                      -36
                    ],
                    [
                      46,
                      -36
                    ],
                    [
                      -16,
                      25
                    ]
                  ],
                  "by_seed_net": [
                    24,
                    51,
                    45,
                    35,
                    76
                  ],
                  "by_seed_pp": [
                    0.46296296296296297,
                    0.9837962962962963,
                    0.8680555555555556,
                    0.6751543209876543,
                    1.4660493827160495
                  ],
                  "ci95_person_pp": [
                    -1.7632137345679013,
                    3.3989197530864197
                  ],
                  "cross_delta": -8,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        -36,
                        -13
                      ],
                      "net": 93,
                      "pp": 0.7175925925925926,
                      "right_to_wrong": 1244,
                      "wrong_to_right": 1337
                    },
                    {
                      "directional_count_delta": [
                        41,
                        0
                      ],
                      "net": 138,
                      "pp": 1.0648148148148149,
                      "right_to_wrong": 1271,
                      "wrong_to_right": 1409
                    }
                  ],
                  "direction_guard": true,
                  "directional_count_delta": [
                    5,
                    -13
                  ],
                  "directional_pp": [
                    0.038580246913580245,
                    -0.10030864197530864
                  ],
                  "harmed_10": 0,
                  "harmed_5": 1,
                  "leave_one_min_net": 47,
                  "leave_one_min_pp": 0.20399305555555555,
                  "mean_pp": 0.8912037037037037,
                  "net_correct": 231,
                  "positive_people": 6,
                  "positive_seeds": 5,
                  "right_to_wrong": 2515,
                  "wrong_to_right": 2746
                },
                "F4-F": {
                  "by_class_net": [
                    21,
                    22,
                    64,
                    63
                  ],
                  "by_person_directions": [
                    [
                      -7,
                      -23
                    ],
                    [
                      -8,
                      6
                    ],
                    [
                      10,
                      -8
                    ],
                    [
                      10,
                      -9
                    ],
                    [
                      -1,
                      -5
                    ],
                    [
                      22,
                      -9
                    ],
                    [
                      13,
                      -4
                    ],
                    [
                      -18,
                      20
                    ],
                    [
                      -10,
                      -6
                    ]
                  ],
                  "by_person_net": [
                    43,
                    18,
                    -4,
                    20,
                    10,
                    -14,
                    0,
                    55,
                    42
                  ],
                  "by_person_pp": [
                    1.4930555555555556,
                    0.625,
                    -0.1388888888888889,
                    0.6944444444444444,
                    0.3472222222222222,
                    -0.4861111111111111,
                    0.0,
                    1.9097222222222223,
                    1.4583333333333333
                  ],
                  "by_seed_directions": [
                    [
                      25,
                      -48
                    ],
                    [
                      -23,
                      8
                    ],
                    [
                      15,
                      10
                    ],
                    [
                      -10,
                      -1
                    ],
                    [
                      4,
                      -7
                    ]
                  ],
                  "by_seed_net": [
                    65,
                    44,
                    13,
                    39,
                    9
                  ],
                  "by_seed_pp": [
                    1.253858024691358,
                    0.8487654320987654,
                    0.2507716049382716,
                    0.7523148148148148,
                    0.1736111111111111
                  ],
                  "ci95_person_pp": [
                    0.16589506172839508,
                    1.169077932098764
                  ],
                  "cross_delta": -27,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        17,
                        -17
                      ],
                      "net": 74,
                      "pp": 0.5709876543209876,
                      "right_to_wrong": 408,
                      "wrong_to_right": 482
                    },
                    {
                      "directional_count_delta": [
                        -6,
                        -21
                      ],
                      "net": 96,
                      "pp": 0.7407407407407408,
                      "right_to_wrong": 407,
                      "wrong_to_right": 503
                    }
                  ],
                  "direction_guard": true,
                  "directional_count_delta": [
                    11,
                    -38
                  ],
                  "directional_pp": [
                    0.08487654320987655,
                    -0.2932098765432099
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": 115,
                  "leave_one_min_pp": 0.4991319444444444,
                  "mean_pp": 0.6558641975308642,
                  "net_correct": 170,
                  "positive_people": 6,
                  "positive_seeds": 5,
                  "right_to_wrong": 815,
                  "wrong_to_right": 985
                },
                "F4-M4": {
                  "by_class_net": [
                    -148,
                    229,
                    47,
                    273
                  ],
                  "by_person_directions": [
                    [
                      5,
                      -11
                    ],
                    [
                      19,
                      -103
                    ],
                    [
                      141,
                      6
                    ],
                    [
                      -42,
                      100
                    ],
                    [
                      -1,
                      -82
                    ],
                    [
                      -103,
                      7
                    ],
                    [
                      45,
                      -100
                    ],
                    [
                      30,
                      95
                    ],
                    [
                      -78,
                      37
                    ]
                  ],
                  "by_person_net": [
                    84,
                    202,
                    -133,
                    -27,
                    83,
                    144,
                    110,
                    -113,
                    51
                  ],
                  "by_person_pp": [
                    2.9166666666666665,
                    7.013888888888889,
                    -4.618055555555555,
                    -0.9375,
                    2.8819444444444446,
                    5.0,
                    3.8194444444444446,
                    -3.923611111111111,
                    1.7708333333333333
                  ],
                  "by_seed_directions": [
                    [
                      -108,
                      66
                    ],
                    [
                      51,
                      -72
                    ],
                    [
                      49,
                      -26
                    ],
                    [
                      36,
                      -37
                    ],
                    [
                      -12,
                      18
                    ]
                  ],
                  "by_seed_net": [
                    89,
                    95,
                    58,
                    74,
                    85
                  ],
                  "by_seed_pp": [
                    1.716820987654321,
                    1.8325617283950617,
                    1.1188271604938271,
                    1.4274691358024691,
                    1.6396604938271604
                  ],
                  "ci95_person_pp": [
                    -0.952932098765432,
                    3.881558641975303
                  ],
                  "cross_delta": -35,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        -19,
                        -30
                      ],
                      "net": 167,
                      "pp": 1.2885802469135803,
                      "right_to_wrong": 1120,
                      "wrong_to_right": 1287
                    },
                    {
                      "directional_count_delta": [
                        35,
                        -21
                      ],
                      "net": 234,
                      "pp": 1.8055555555555554,
                      "right_to_wrong": 1185,
                      "wrong_to_right": 1419
                    }
                  ],
                  "direction_guard": true,
                  "directional_count_delta": [
                    16,
                    -51
                  ],
                  "directional_pp": [
                    0.12345679012345678,
                    -0.39351851851851855
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": 199,
                  "leave_one_min_pp": 0.8637152777777778,
                  "mean_pp": 1.5470679012345678,
                  "net_correct": 401,
                  "positive_people": 6,
                  "positive_seeds": 5,
                  "right_to_wrong": 2305,
                  "wrong_to_right": 2706
                },
                "F_E-F": {
                  "by_class_net": [
                    61,
                    265,
                    -37,
                    -5
                  ],
                  "by_person_directions": [
                    [
                      22,
                      -39
                    ],
                    [
                      -30,
                      40
                    ],
                    [
                      21,
                      -7
                    ],
                    [
                      -102,
                      69
                    ],
                    [
                      2,
                      -6
                    ],
                    [
                      -4,
                      1
                    ],
                    [
                      -42,
                      68
                    ],
                    [
                      -14,
                      -4
                    ],
                    [
                      -19,
                      20
                    ]
                  ],
                  "by_person_net": [
                    52,
                    8,
                    9,
                    87,
                    17,
                    5,
                    -16,
                    99,
                    23
                  ],
                  "by_person_pp": [
                    1.8055555555555556,
                    0.2777777777777778,
                    0.3125,
                    3.0208333333333335,
                    0.5902777777777778,
                    0.1736111111111111,
                    -0.5555555555555556,
                    3.4375,
                    0.7986111111111112
                  ],
                  "by_seed_directions": [
                    [
                      91,
                      -104
                    ],
                    [
                      -164,
                      146
                    ],
                    [
                      31,
                      2
                    ],
                    [
                      -130,
                      97
                    ],
                    [
                      6,
                      1
                    ]
                  ],
                  "by_seed_net": [
                    112,
                    23,
                    21,
                    81,
                    47
                  ],
                  "by_seed_pp": [
                    2.1604938271604937,
                    0.44367283950617287,
                    0.4050925925925926,
                    1.5625,
                    0.9066358024691358
                  ],
                  "ci95_person_pp": [
                    0.33179012345679015,
                    1.9868827160493825
                  ],
                  "cross_delta": -24,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        -53,
                        42
                      ],
                      "net": 145,
                      "pp": 1.1188271604938271,
                      "right_to_wrong": 892,
                      "wrong_to_right": 1037
                    },
                    {
                      "directional_count_delta": [
                        -113,
                        100
                      ],
                      "net": 139,
                      "pp": 1.0725308641975309,
                      "right_to_wrong": 932,
                      "wrong_to_right": 1071
                    }
                  ],
                  "direction_guard": false,
                  "directional_count_delta": [
                    -166,
                    142
                  ],
                  "directional_pp": [
                    -1.2808641975308641,
                    1.095679012345679
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": 185,
                  "leave_one_min_pp": 0.8029513888888888,
                  "mean_pp": 1.095679012345679,
                  "net_correct": 284,
                  "positive_people": 8,
                  "positive_seeds": 5,
                  "right_to_wrong": 1824,
                  "wrong_to_right": 2108
                },
                "F_E-F4": {
                  "by_class_net": [
                    40,
                    243,
                    -101,
                    -68
                  ],
                  "by_person_directions": [
                    [
                      29,
                      -16
                    ],
                    [
                      -22,
                      34
                    ],
                    [
                      11,
                      1
                    ],
                    [
                      -112,
                      78
                    ],
                    [
                      3,
                      -1
                    ],
                    [
                      -26,
                      10
                    ],
                    [
                      -55,
                      72
                    ],
                    [
                      4,
                      -24
                    ],
                    [
                      -9,
                      26
                    ]
                  ],
                  "by_person_net": [
                    9,
                    -10,
                    13,
                    67,
                    7,
                    19,
                    -16,
                    44,
                    -19
                  ],
                  "by_person_pp": [
                    0.3125,
                    -0.3472222222222222,
                    0.4513888888888889,
                    2.326388888888889,
                    0.24305555555555555,
                    0.6597222222222222,
                    -0.5555555555555556,
                    1.5277777777777777,
                    -0.6597222222222222
                  ],
                  "by_seed_directions": [
                    [
                      66,
                      -56
                    ],
                    [
                      -141,
                      138
                    ],
                    [
                      16,
                      -8
                    ],
                    [
                      -120,
                      98
                    ],
                    [
                      2,
                      8
                    ]
                  ],
                  "by_seed_net": [
                    47,
                    -21,
                    8,
                    42,
                    38
                  ],
                  "by_seed_pp": [
                    0.9066358024691358,
                    -0.4050925925925926,
                    0.15432098765432098,
                    0.8101851851851852,
                    0.7330246913580247
                  ],
                  "ci95_person_pp": [
                    -0.1234567901234568,
                    1.084104938271605
                  ],
                  "cross_delta": 3,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        -70,
                        59
                      ],
                      "net": 71,
                      "pp": 0.5478395061728395,
                      "right_to_wrong": 828,
                      "wrong_to_right": 899
                    },
                    {
                      "directional_count_delta": [
                        -107,
                        121
                      ],
                      "net": 43,
                      "pp": 0.33179012345679015,
                      "right_to_wrong": 924,
                      "wrong_to_right": 967
                    }
                  ],
                  "direction_guard": false,
                  "directional_count_delta": [
                    -177,
                    180
                  ],
                  "directional_pp": [
                    -1.3657407407407407,
                    1.3888888888888888
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": 47,
                  "leave_one_min_pp": 0.20399305555555555,
                  "mean_pp": 0.4398148148148148,
                  "net_correct": 114,
                  "positive_people": 6,
                  "positive_seeds": 4,
                  "right_to_wrong": 1752,
                  "wrong_to_right": 1866
                },
                "F_E-M4": {
                  "by_class_net": [
                    -108,
                    472,
                    -54,
                    205
                  ],
                  "by_person_directions": [
                    [
                      34,
                      -27
                    ],
                    [
                      -3,
                      -69
                    ],
                    [
                      152,
                      7
                    ],
                    [
                      -154,
                      178
                    ],
                    [
                      2,
                      -83
                    ],
                    [
                      -129,
                      17
                    ],
                    [
                      -10,
                      -28
                    ],
                    [
                      34,
                      71
                    ],
                    [
                      -87,
                      63
                    ]
                  ],
                  "by_person_net": [
                    93,
                    192,
                    -120,
                    40,
                    90,
                    163,
                    94,
                    -69,
                    32
                  ],
                  "by_person_pp": [
                    3.2291666666666665,
                    6.666666666666667,
                    -4.166666666666667,
                    1.3888888888888888,
                    3.125,
                    5.659722222222222,
                    3.263888888888889,
                    -2.3958333333333335,
                    1.1111111111111112
                  ],
                  "by_seed_directions": [
                    [
                      -42,
                      10
                    ],
                    [
                      -90,
                      66
                    ],
                    [
                      65,
                      -34
                    ],
                    [
                      -84,
                      61
                    ],
                    [
                      -10,
                      26
                    ]
                  ],
                  "by_seed_net": [
                    136,
                    74,
                    66,
                    116,
                    123
                  ],
                  "by_seed_pp": [
                    2.623456790123457,
                    1.4274691358024691,
                    1.2731481481481481,
                    2.2376543209876543,
                    2.372685185185185
                  ],
                  "ci95_person_pp": [
                    -0.2126736111111109,
                    4.047164351851849
                  ],
                  "cross_delta": -32,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        -89,
                        29
                      ],
                      "net": 238,
                      "pp": 1.83641975308642,
                      "right_to_wrong": 1060,
                      "wrong_to_right": 1298
                    },
                    {
                      "directional_count_delta": [
                        -72,
                        100
                      ],
                      "net": 277,
                      "pp": 2.1373456790123457,
                      "right_to_wrong": 1145,
                      "wrong_to_right": 1422
                    }
                  ],
                  "direction_guard": true,
                  "directional_count_delta": [
                    -161,
                    129
                  ],
                  "directional_pp": [
                    -1.242283950617284,
                    0.9953703703703703
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": 323,
                  "leave_one_min_pp": 1.4019097222222223,
                  "mean_pp": 1.9868827160493827,
                  "net_correct": 515,
                  "positive_people": 7,
                  "positive_seeds": 5,
                  "right_to_wrong": 2205,
                  "wrong_to_right": 2720
                },
                "Fa_E-F": {
                  "by_class_net": [
                    66,
                    32,
                    95,
                    66
                  ],
                  "by_person_directions": [
                    [
                      28,
                      -42
                    ],
                    [
                      2,
                      4
                    ],
                    [
                      -38,
                      -19
                    ],
                    [
                      38,
                      -122
                    ],
                    [
                      4,
                      -15
                    ],
                    [
                      26,
                      -12
                    ],
                    [
                      -32,
                      44
                    ],
                    [
                      -61,
                      1
                    ],
                    [
                      9,
                      -25
                    ]
                  ],
                  "by_person_net": [
                    6,
                    -53,
                    63,
                    103,
                    23,
                    -32,
                    -3,
                    115,
                    37
                  ],
                  "by_person_pp": [
                    0.20833333333333334,
                    -1.8402777777777777,
                    2.1875,
                    3.576388888888889,
                    0.7986111111111112,
                    -1.1111111111111112,
                    -0.10416666666666667,
                    3.9930555555555554,
                    1.2847222222222223
                  ],
                  "by_seed_directions": [
                    [
                      112,
                      -102
                    ],
                    [
                      -18,
                      75
                    ],
                    [
                      -33,
                      -48
                    ],
                    [
                      -57,
                      -38
                    ],
                    [
                      -28,
                      -73
                    ]
                  ],
                  "by_seed_net": [
                    31,
                    -49,
                    78,
                    96,
                    103
                  ],
                  "by_seed_pp": [
                    0.5979938271604939,
                    -0.9452160493827161,
                    1.5046296296296295,
                    1.8518518518518519,
                    1.9868827160493827
                  ],
                  "ci95_person_pp": [
                    -0.20842978395061718,
                    2.2415123456790127
                  ],
                  "cross_delta": -210,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        49,
                        -102
                      ],
                      "net": 95,
                      "pp": 0.7330246913580246,
                      "right_to_wrong": 1040,
                      "wrong_to_right": 1135
                    },
                    {
                      "directional_count_delta": [
                        -73,
                        -84
                      ],
                      "net": 164,
                      "pp": 1.2654320987654322,
                      "right_to_wrong": 1026,
                      "wrong_to_right": 1190
                    }
                  ],
                  "direction_guard": true,
                  "directional_count_delta": [
                    -24,
                    -186
                  ],
                  "directional_pp": [
                    -0.18518518518518517,
                    -1.4351851851851851
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": 144,
                  "leave_one_min_pp": 0.625,
                  "mean_pp": 0.9992283950617284,
                  "net_correct": 259,
                  "positive_people": 6,
                  "positive_seeds": 4,
                  "right_to_wrong": 2066,
                  "wrong_to_right": 2325
                },
                "Fa_E-F_E": {
                  "by_class_net": [
                    5,
                    -233,
                    132,
                    71
                  ],
                  "by_person_directions": [
                    [
                      6,
                      -3
                    ],
                    [
                      32,
                      -36
                    ],
                    [
                      -59,
                      -12
                    ],
                    [
                      140,
                      -191
                    ],
                    [
                      2,
                      -9
                    ],
                    [
                      30,
                      -13
                    ],
                    [
                      10,
                      -24
                    ],
                    [
                      -47,
                      5
                    ],
                    [
                      28,
                      -45
                    ]
                  ],
                  "by_person_net": [
                    -46,
                    -61,
                    54,
                    16,
                    6,
                    -37,
                    13,
                    16,
                    14
                  ],
                  "by_person_pp": [
                    -1.5972222222222223,
                    -2.1180555555555554,
                    1.875,
                    0.5555555555555556,
                    0.20833333333333334,
                    -1.2847222222222223,
                    0.4513888888888889,
                    0.5555555555555556,
                    0.4861111111111111
                  ],
                  "by_seed_directions": [
                    [
                      21,
                      2
                    ],
                    [
                      146,
                      -71
                    ],
                    [
                      -64,
                      -50
                    ],
                    [
                      73,
                      -135
                    ],
                    [
                      -34,
                      -74
                    ]
                  ],
                  "by_seed_net": [
                    -81,
                    -72,
                    57,
                    15,
                    56
                  ],
                  "by_seed_pp": [
                    -1.5625,
                    -1.3888888888888888,
                    1.099537037037037,
                    0.28935185185185186,
                    1.0802469135802468
                  ],
                  "ci95_person_pp": [
                    -0.9066358024691357,
                    0.6713927469135789
                  ],
                  "cross_delta": -186,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        102,
                        -144
                      ],
                      "net": -50,
                      "pp": -0.38580246913580246,
                      "right_to_wrong": 969,
                      "wrong_to_right": 919
                    },
                    {
                      "directional_count_delta": [
                        40,
                        -184
                      ],
                      "net": 25,
                      "pp": 0.19290123456790123,
                      "right_to_wrong": 972,
                      "wrong_to_right": 997
                    }
                  ],
                  "direction_guard": false,
                  "directional_count_delta": [
                    142,
                    -328
                  ],
                  "directional_pp": [
                    1.095679012345679,
                    -2.5308641975308643
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": -79,
                  "leave_one_min_pp": -0.3428819444444444,
                  "mean_pp": -0.09645061728395062,
                  "net_correct": -25,
                  "positive_people": 6,
                  "positive_seeds": 3,
                  "right_to_wrong": 1941,
                  "wrong_to_right": 1916
                },
                "Fa_E-M4": {
                  "by_class_net": [
                    -103,
                    239,
                    78,
                    276
                  ],
                  "by_person_directions": [
                    [
                      40,
                      -30
                    ],
                    [
                      29,
                      -105
                    ],
                    [
                      93,
                      -5
                    ],
                    [
                      -14,
                      -13
                    ],
                    [
                      4,
                      -92
                    ],
                    [
                      -99,
                      4
                    ],
                    [
                      0,
                      -52
                    ],
                    [
                      -13,
                      76
                    ],
                    [
                      -59,
                      18
                    ]
                  ],
                  "by_person_net": [
                    47,
                    131,
                    -66,
                    56,
                    96,
                    126,
                    107,
                    -53,
                    46
                  ],
                  "by_person_pp": [
                    1.6319444444444444,
                    4.548611111111111,
                    -2.2916666666666665,
                    1.9444444444444444,
                    3.3333333333333335,
                    4.375,
                    3.7152777777777777,
                    -1.8402777777777777,
                    1.5972222222222223
                  ],
                  "by_seed_directions": [
                    [
                      -21,
                      12
                    ],
                    [
                      56,
                      -5
                    ],
                    [
                      1,
                      -84
                    ],
                    [
                      -11,
                      -74
                    ],
                    [
                      -44,
                      -48
                    ]
                  ],
                  "by_seed_net": [
                    55,
                    2,
                    123,
                    131,
                    179
                  ],
                  "by_seed_pp": [
                    1.060956790123457,
                    0.038580246913580245,
                    2.372685185185185,
                    2.5270061728395063,
                    3.452932098765432
                  ],
                  "ci95_person_pp": [
                    0.29706790123456794,
                    3.3217592592592595
                  ],
                  "cross_delta": -218,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        13,
                        -115
                      ],
                      "net": 188,
                      "pp": 1.4506172839506173,
                      "right_to_wrong": 919,
                      "wrong_to_right": 1107
                    },
                    {
                      "directional_count_delta": [
                        -32,
                        -84
                      ],
                      "net": 302,
                      "pp": 2.330246913580247,
                      "right_to_wrong": 895,
                      "wrong_to_right": 1197
                    }
                  ],
                  "direction_guard": true,
                  "directional_count_delta": [
                    -19,
                    -199
                  ],
                  "directional_pp": [
                    -0.14660493827160495,
                    -1.5354938271604939
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": 359,
                  "leave_one_min_pp": 1.5581597222222223,
                  "mean_pp": 1.8904320987654322,
                  "net_correct": 490,
                  "positive_people": 7,
                  "positive_seeds": 5,
                  "right_to_wrong": 1814,
                  "wrong_to_right": 2304
                },
                "S-F": {
                  "by_class_net": [
                    186,
                    -6,
                    162,
                    -17
                  ],
                  "by_person_directions": [
                    [
                      -1,
                      -29
                    ],
                    [
                      69,
                      -57
                    ],
                    [
                      -68,
                      -15
                    ],
                    [
                      -64,
                      -44
                    ],
                    [
                      9,
                      -84
                    ],
                    [
                      23,
                      -15
                    ],
                    [
                      -19,
                      56
                    ],
                    [
                      11,
                      -49
                    ],
                    [
                      39,
                      -38
                    ]
                  ],
                  "by_person_net": [
                    30,
                    -10,
                    131,
                    98,
                    102,
                    -24,
                    -66,
                    68,
                    -4
                  ],
                  "by_person_pp": [
                    1.0416666666666667,
                    -0.3472222222222222,
                    4.548611111111111,
                    3.4027777777777777,
                    3.5416666666666665,
                    -0.8333333333333334,
                    -2.2916666666666665,
                    2.361111111111111,
                    -0.1388888888888889
                  ],
                  "by_seed_directions": [
                    [
                      59,
                      -141
                    ],
                    [
                      -32,
                      5
                    ],
                    [
                      -3,
                      -46
                    ],
                    [
                      -33,
                      -60
                    ],
                    [
                      8,
                      -33
                    ]
                  ],
                  "by_seed_net": [
                    126,
                    25,
                    76,
                    82,
                    16
                  ],
                  "by_seed_pp": [
                    2.4305555555555554,
                    0.48225308641975306,
                    1.4660493827160495,
                    1.5817901234567902,
                    0.30864197530864196
                  ],
                  "ci95_person_pp": [
                    -0.1851851851851852,
                    2.689139660493826
                  ],
                  "cross_delta": -276,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        84,
                        -146
                      ],
                      "net": 71,
                      "pp": 0.5478395061728395,
                      "right_to_wrong": 1016,
                      "wrong_to_right": 1087
                    },
                    {
                      "directional_count_delta": [
                        -85,
                        -129
                      ],
                      "net": 254,
                      "pp": 1.9598765432098768,
                      "right_to_wrong": 982,
                      "wrong_to_right": 1236
                    }
                  ],
                  "direction_guard": true,
                  "directional_count_delta": [
                    -1,
                    -275
                  ],
                  "directional_pp": [
                    -0.007716049382716049,
                    -2.121913580246914
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": 194,
                  "leave_one_min_pp": 0.8420138888888888,
                  "mean_pp": 1.253858024691358,
                  "net_correct": 325,
                  "positive_people": 5,
                  "positive_seeds": 5,
                  "right_to_wrong": 1998,
                  "wrong_to_right": 2323
                },
                "S-Fa_E": {
                  "by_class_net": [
                    120,
                    -38,
                    67,
                    -83
                  ],
                  "by_person_directions": [
                    [
                      -29,
                      13
                    ],
                    [
                      67,
                      -61
                    ],
                    [
                      -30,
                      4
                    ],
                    [
                      -102,
                      78
                    ],
                    [
                      5,
                      -69
                    ],
                    [
                      -3,
                      -3
                    ],
                    [
                      13,
                      12
                    ],
                    [
                      72,
                      -50
                    ],
                    [
                      30,
                      -13
                    ]
                  ],
                  "by_person_net": [
                    24,
                    43,
                    68,
                    -5,
                    79,
                    8,
                    -63,
                    -47,
                    -41
                  ],
                  "by_person_pp": [
                    0.8333333333333334,
                    1.4930555555555556,
                    2.361111111111111,
                    -0.1736111111111111,
                    2.7430555555555554,
                    0.2777777777777778,
                    -2.1875,
                    -1.6319444444444444,
                    -1.4236111111111112
                  ],
                  "by_seed_directions": [
                    [
                      -53,
                      -39
                    ],
                    [
                      -14,
                      -70
                    ],
                    [
                      30,
                      2
                    ],
                    [
                      24,
                      -22
                    ],
                    [
                      36,
                      40
                    ]
                  ],
                  "by_seed_net": [
                    95,
                    74,
                    -2,
                    -14,
                    -87
                  ],
                  "by_seed_pp": [
                    1.8325617283950617,
                    1.4274691358024691,
                    -0.038580246913580245,
                    -0.2700617283950617,
                    -1.6782407407407407
                  ],
                  "ci95_person_pp": [
                    -0.8526234567901234,
                    1.3348765432098766
                  ],
                  "cross_delta": -66,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        35,
                        -44
                      ],
                      "net": -24,
                      "pp": -0.1851851851851852,
                      "right_to_wrong": 1074,
                      "wrong_to_right": 1050
                    },
                    {
                      "directional_count_delta": [
                        -12,
                        -45
                      ],
                      "net": 90,
                      "pp": 0.6944444444444444,
                      "right_to_wrong": 1094,
                      "wrong_to_right": 1184
                    }
                  ],
                  "direction_guard": true,
                  "directional_count_delta": [
                    23,
                    -89
                  ],
                  "directional_pp": [
                    0.17746913580246915,
                    -0.6867283950617284
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": -13,
                  "leave_one_min_pp": -0.05642361111111111,
                  "mean_pp": 0.25462962962962965,
                  "net_correct": 66,
                  "positive_people": 5,
                  "positive_seeds": 2,
                  "right_to_wrong": 2168,
                  "wrong_to_right": 2234
                },
                "S-M4": {
                  "by_class_net": [
                    17,
                    201,
                    145,
                    193
                  ],
                  "by_person_directions": [
                    [
                      11,
                      -17
                    ],
                    [
                      96,
                      -166
                    ],
                    [
                      63,
                      -1
                    ],
                    [
                      -116,
                      65
                    ],
                    [
                      9,
                      -161
                    ],
                    [
                      -102,
                      1
                    ],
                    [
                      13,
                      -40
                    ],
                    [
                      59,
                      26
                    ],
                    [
                      -29,
                      5
                    ]
                  ],
                  "by_person_net": [
                    71,
                    174,
                    2,
                    51,
                    175,
                    134,
                    44,
                    -100,
                    5
                  ],
                  "by_person_pp": [
                    2.4652777777777777,
                    6.041666666666667,
                    0.06944444444444445,
                    1.7708333333333333,
                    6.076388888888889,
                    4.652777777777778,
                    1.5277777777777777,
                    -3.4722222222222223,
                    0.1736111111111111
                  ],
                  "by_seed_directions": [
                    [
                      -74,
                      -27
                    ],
                    [
                      42,
                      -75
                    ],
                    [
                      31,
                      -82
                    ],
                    [
                      13,
                      -96
                    ],
                    [
                      -8,
                      -8
                    ]
                  ],
                  "by_seed_net": [
                    150,
                    76,
                    121,
                    117,
                    92
                  ],
                  "by_seed_pp": [
                    2.8935185185185186,
                    1.4660493827160495,
                    2.334104938271605,
                    2.2569444444444446,
                    1.7746913580246915
                  ],
                  "ci95_person_pp": [
                    0.20823688271604948,
                    4.024016203703702
                  ],
                  "cross_delta": -284,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        48,
                        -159
                      ],
                      "net": 164,
                      "pp": 1.2654320987654322,
                      "right_to_wrong": 1114,
                      "wrong_to_right": 1278
                    },
                    {
                      "directional_count_delta": [
                        -44,
                        -129
                      ],
                      "net": 392,
                      "pp": 3.0246913580246915,
                      "right_to_wrong": 1040,
                      "wrong_to_right": 1432
                    }
                  ],
                  "direction_guard": true,
                  "directional_count_delta": [
                    4,
                    -288
                  ],
                  "directional_pp": [
                    0.030864197530864196,
                    -2.2222222222222223
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": 381,
                  "leave_one_min_pp": 1.6536458333333333,
                  "mean_pp": 2.1450617283950617,
                  "net_correct": 556,
                  "positive_people": 8,
                  "positive_seeds": 5,
                  "right_to_wrong": 2154,
                  "wrong_to_right": 2710
                },
                "S4-F4": {
                  "by_class_net": [
                    225,
                    8,
                    142,
                    -88
                  ],
                  "by_person_directions": [
                    [
                      -3,
                      -14
                    ],
                    [
                      65,
                      -45
                    ],
                    [
                      -79,
                      -10
                    ],
                    [
                      -89,
                      -4
                    ],
                    [
                      6,
                      -59
                    ],
                    [
                      -7,
                      -5
                    ],
                    [
                      -36,
                      46
                    ],
                    [
                      8,
                      -76
                    ],
                    [
                      38,
                      -40
                    ]
                  ],
                  "by_person_net": [
                    9,
                    -44,
                    137,
                    86,
                    84,
                    -2,
                    -23,
                    58,
                    -18
                  ],
                  "by_person_pp": [
                    0.3125,
                    -1.5277777777777777,
                    4.756944444444445,
                    2.986111111111111,
                    2.9166666666666665,
                    -0.06944444444444445,
                    -0.7986111111111112,
                    2.013888888888889,
                    -0.625
                  ],
                  "by_seed_directions": [
                    [
                      27,
                      -82
                    ],
                    [
                      -33,
                      -2
                    ],
                    [
                      -16,
                      -58
                    ],
                    [
                      -50,
                      -57
                    ],
                    [
                      -25,
                      -8
                    ]
                  ],
                  "by_seed_net": [
                    80,
                    29,
                    72,
                    77,
                    29
                  ],
                  "by_seed_pp": [
                    1.5432098765432098,
                    0.5594135802469136,
                    1.3888888888888888,
                    1.4853395061728396,
                    0.5594135802469136
                  ],
                  "ci95_person_pp": [
                    -0.158179012345679,
                    2.4652777777777777
                  ],
                  "cross_delta": -304,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        31,
                        -129
                      ],
                      "net": 79,
                      "pp": 0.6095679012345678,
                      "right_to_wrong": 916,
                      "wrong_to_right": 995
                    },
                    {
                      "directional_count_delta": [
                        -128,
                        -78
                      ],
                      "net": 208,
                      "pp": 1.6049382716049383,
                      "right_to_wrong": 955,
                      "wrong_to_right": 1163
                    }
                  ],
                  "direction_guard": true,
                  "directional_count_delta": [
                    -97,
                    -207
                  ],
                  "directional_pp": [
                    -0.7484567901234568,
                    -1.5972222222222223
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": 150,
                  "leave_one_min_pp": 0.6510416666666666,
                  "mean_pp": 1.1072530864197532,
                  "net_correct": 287,
                  "positive_people": 5,
                  "positive_seeds": 5,
                  "right_to_wrong": 1871,
                  "wrong_to_right": 2158
                },
                "S4-M4": {
                  "by_class_net": [
                    77,
                    237,
                    189,
                    185
                  ],
                  "by_person_directions": [
                    [
                      2,
                      -25
                    ],
                    [
                      84,
                      -148
                    ],
                    [
                      62,
                      -4
                    ],
                    [
                      -131,
                      96
                    ],
                    [
                      5,
                      -141
                    ],
                    [
                      -110,
                      2
                    ],
                    [
                      9,
                      -54
                    ],
                    [
                      38,
                      19
                    ],
                    [
                      -40,
                      -3
                    ]
                  ],
                  "by_person_net": [
                    93,
                    158,
                    4,
                    59,
                    167,
                    142,
                    87,
                    -55,
                    33
                  ],
                  "by_person_pp": [
                    3.2291666666666665,
                    5.486111111111111,
                    0.1388888888888889,
                    2.048611111111111,
                    5.798611111111111,
                    4.930555555555555,
                    3.0208333333333335,
                    -1.9097222222222223,
                    1.1458333333333333
                  ],
                  "by_seed_directions": [
                    [
                      -81,
                      -16
                    ],
                    [
                      18,
                      -74
                    ],
                    [
                      33,
                      -84
                    ],
                    [
                      -14,
                      -94
                    ],
                    [
                      -37,
                      10
                    ]
                  ],
                  "by_seed_net": [
                    169,
                    124,
                    130,
                    151,
                    114
                  ],
                  "by_seed_pp": [
                    3.260030864197531,
                    2.3919753086419755,
                    2.507716049382716,
                    2.9128086419753085,
                    2.199074074074074
                  ],
                  "ci95_person_pp": [
                    1.041570216049383,
                    4.193672839506172
                  ],
                  "cross_delta": -339,
                  "days_T_E": [
                    {
                      "directional_count_delta": [
                        12,
                        -159
                      ],
                      "net": 246,
                      "pp": 1.8981481481481481,
                      "right_to_wrong": 1037,
                      "wrong_to_right": 1283
                    },
                    {
                      "directional_count_delta": [
                        -93,
                        -99
                      ],
                      "net": 442,
                      "pp": 3.410493827160494,
                      "right_to_wrong": 1015,
                      "wrong_to_right": 1457
                    }
                  ],
                  "direction_guard": true,
                  "directional_count_delta": [
                    -81,
                    -258
                  ],
                  "directional_pp": [
                    -0.625,
                    -1.9907407407407407
                  ],
                  "harmed_10": 0,
                  "harmed_5": 0,
                  "leave_one_min_net": 521,
                  "leave_one_min_pp": 2.2612847222222223,
                  "mean_pp": 2.654320987654321,
                  "net_correct": 688,
                  "positive_people": 8,
                  "positive_seeds": 5,
                  "right_to_wrong": 2052,
                  "wrong_to_right": 2740
                },
                "S4-S": {
                  "by_class_net": [
                    60,
                    36,
                    44,
                    -8
                  ],
                  "by_person_directions": [
                    [
                      -9,
                      -8
                    ],
                    [
                      -12,
                      18
                    ],
                    [
                      -1,
                      -3
                    ],
                    [
                      -15,
                      31
                    ],
                    [
                      -4,
                      20
                    ],
                    [
                      -8,
                      1
                    ],
                    [
                      -4,
                      -14
                    ],
                    [
                      -21,
                      -7
                    ],
                    [
                      -11,
                      -8
                    ]
                  ],
                  "by_person_net": [
                    22,
                    -16,
                    2,
                    8,
                    -8,
                    8,
                    43,
                    45,
                    28
                  ],
                  "by_person_pp": [
                    0.7638888888888888,
                    -0.5555555555555556,
                    0.06944444444444445,
                    0.2777777777777778,
                    -0.2777777777777778,
                    0.2777777777777778,
                    1.4930555555555556,
                    1.5625,
                    0.9722222222222222
                  ],
                  "by_seed_direc
```
