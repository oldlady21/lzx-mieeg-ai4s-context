# State 阅读分段 36

完整脱敏文件：`ai4s/programs/mvcnet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`db2dfa1378078f9dcf39c50493f137fc6647613552c933a5163cde6a3645ff96`。UTF-8 字节范围：[17500000, 18000000) / 31639365。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
             "val_ce_sample_weighted": 0.8364814427392236
                      },
                      "81-90": {
                        "gradient_l2": 15.062122821807861,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7070923913043478,
                        "train_loss": 3.1992522802846186,
                        "val_acc": 0.7506465517241379,
                        "val_ce_original": 0.706524869799614,
                        "val_ce_sample_weighted": 0.7088003627185164
                      },
                      "91-100": {
                        "gradient_l2": 15.339281463623047,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7163858695652174,
                        "train_loss": 3.160934167072691,
                        "val_acc": 0.7614224137931034,
                        "val_ce_original": 0.6906120991706849,
                        "val_ce_sample_weighted": 0.6930494407127643
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.307076454162598,
                      "learning_rate": 0.001,
                      "train_acc": 0.716304347826087,
                      "train_loss": 3.1236261211592575,
                      "val_acc": 0.7758620689655172,
                      "val_ce_original": 0.6906647702058156,
                      "val_ce_sample_weighted": 0.692807845000563
                    },
                    "selected_epoch": 99,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed1-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.469855690002442,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4973369565217392,
                        "train_loss": 4.653204539726521,
                        "val_acc": 0.5741379310344827,
                        "val_ce_original": 1.0855211333433785,
                        "val_ce_sample_weighted": 1.088996885357232
                      },
                      "11-20": {
                        "gradient_l2": 14.037762641906738,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.619945652173913,
                        "train_loss": 3.9074973866857334,
                        "val_acc": 0.6872844827586206,
                        "val_ce_original": 0.8663466199239094,
                        "val_ce_sample_weighted": 0.8710350125000395
                      },
                      "21-30": {
                        "gradient_l2": 13.72006721496582,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6546195652173914,
                        "train_loss": 3.633124039090913,
                        "val_acc": 0.7216594827586207,
                        "val_ce_original": 0.7849579749504726,
                        "val_ce_sample_weighted": 0.7911008680688923
                      },
                      "81-90": {
                        "gradient_l2": 18.509520530700684,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7224456521739131,
                        "train_loss": 3.0841260161893116,
                        "val_acc": 0.7648706896551724,
                        "val_ce_original": 0.6651760805646578,
                        "val_ce_sample_weighted": 0.6661235526717942
                      },
                      "91-100": {
                        "gradient_l2": 16.555936908721925,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7277173913043478,
                        "train_loss": 3.0455920601713244,
                        "val_acc": 0.7727370689655172,
                        "val_ce_original": 0.6535553487141927,
                        "val_ce_sample_weighted": 0.654481340276784
                      }
                    },
                    "selected": {
                      "gradient_l2": 11.902987480163574,
                      "learning_rate": 0.001,
                      "train_acc": 0.7266304347826087,
                      "train_loss": 3.0281627301512093,
                      "val_acc": 0.7877155172413793,
                      "val_ce_original": 0.653101791938146,
                      "val_ce_sample_weighted": 0.6541634674729973
                    },
                    "selected_epoch": 94,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed1-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.71967635154724,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4864945652173914,
                        "train_loss": 4.722681098559807,
                        "val_acc": 0.5535560344827586,
                        "val_ce_original": 1.1086944826443992,
                        "val_ce_sample_weighted": 1.1117197482750334
                      },
                      "11-20": {
                        "gradient_l2": 12.193098068237305,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5927173913043478,
                        "train_loss": 4.093573450220043,
                        "val_acc": 0.6437499999999999,
                        "val_ce_original": 0.9248529833555221,
                        "val_ce_sample_weighted": 0.9304296092740421
                      },
                      "21-30": {
                        "gradient_l2": 13.174395751953124,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6278260869565218,
                        "train_loss": 3.843904882052849,
                        "val_acc": 0.6808189655172414,
                        "val_ce_original": 0.8531920886039733,
                        "val_ce_sample_weighted": 0.8586518591847913
                      },
                      "81-90": {
                        "gradient_l2": 15.133535003662109,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6940217391304349,
                        "train_loss": 3.306624687129054,
                        "val_acc": 0.7331896551724137,
                        "val_ce_original": 0.7427564207712809,
                        "val_ce_sample_weighted": 0.7459395478511679
                      },
                      "91-100": {
                        "gradient_l2": 15.623093509674073,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6969565217391304,
                        "train_loss": 3.2768412466706898,
                        "val_acc": 0.7438577586206897,
                        "val_ce_original": 0.7306527237097422,
                        "val_ce_sample_weighted": 0.7342110861992014
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.586841583251953,
                      "learning_rate": 0.001,
                      "train_acc": 0.7016304347826087,
                      "train_loss": 3.266686410739504,
                      "val_acc": 0.7575431034482759,
                      "val_ce_original": 0.7212233126163483,
                      "val_ce_sample_weighted": 0.7250136404201902
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed1-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.90935230255127,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.47375,
                        "train_loss": 4.823499800418985,
                        "val_acc": 0.5357758620689655,
                        "val_ce_original": 1.1412963918844858,
                        "val_ce_sample_weighted": 1.144706630706787
                      },
                      "11-20": {
                        "gradient_l2": 12.984362411499024,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5804347826086957,
                        "train_loss": 4.210412427063646,
                        "val_acc": 0.6399784482758621,
                        "val_ce_original": 0.9635147698720296,
                        "val_ce_sample_weighted": 0.9688118634552791
                      },
                      "21-30": {
                        "gradient_l2": 13.605525302886964,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6158695652173913,
                        "train_loss": 3.9596689483215073,
                        "val_acc": 0.6730603448275863,
                        "val_ce_original": 0.8873397890726725,
                        "val_ce_sample_weighted": 0.8933506320262776
                      },
                      "81-90": {
                        "gradient_l2": 15.733227920532226,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6876630434782609,
                        "train_loss": 3.4046275130633648,
                        "val_acc": 0.7241379310344828,
                        "val_ce_original": 0.7607734193404515,
                        "val_ce_sample_weighted": 0.767179869988869
                      },
                      "91-100": {
                        "gradient_l2": 13.566936683654784,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6920652173913042,
                        "train_loss": 3.3660808937302953,
                        "val_acc": 0.7234913793103448,
                        "val_ce_original": 0.7526207472880682,
                        "val_ce_sample_weighted": 0.7586892343800643
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.592456817626953,
                      "learning_rate": 0.001,
                      "train_acc": 0.7002717391304348,
                      "train_loss": 3.354114733893296,
                      "val_acc": 0.7349137931034483,
                      "val_ce_original": 0.7457040707270305,
                      "val_ce_sample_weighted": 0.7508082800898058
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed1-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.430901050567627,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.48326086956521747,
                        "train_loss": 4.781007619972887,
                        "val_acc": 0.5553879310344827,
                        "val_ce_original": 1.1181130095322929,
                        "val_ce_sample_weighted": 1.1221736883294995
                      },
                      "11-20": {
                        "gradient_l2": 13.66278953552246,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5855978260869564,
                        "train_loss": 4.14376690017766,
                        "val_acc": 0.6398706896551725,
                        "val_ce_original": 0.9483503540356952,
                        "val_ce_sample_weighted": 0.9533104261447644
                      },
                      "21-30": {
                        "gradient_l2": 14.592830657958984,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6241304347826087,
                        "train_loss": 3.904802202356273,
                        "val_acc": 0.6716594827586208,
                        "val_ce_original": 0.8806845557689666,
                        "val_ce_sample_weighted": 0.8868160954837141
                      },
                      "81-90": {
                        "gradient_l2": 15.251729011535645,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6869565217391305,
                        "train_loss": 3.3478321597493923,
                        "val_acc": 0.7288793103448276,
                        "val_ce_original": 0.7516337198019029,
                        "val_ce_sample_weighted": 0.7599321023143571
                      },
                      "91-100": {
                        "gradient_l2": 14.701261138916015,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6871195652173914,
                        "train_loss": 3.3273459635931872,
                        "val_acc": 0.734698275862069,
                        "val_ce_original": 0.7479597105582554,
                        "val_ce_sample_weighted": 0.7563360190597074
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.835454940795898,
                      "learning_rate": 0.001,
                      "train_acc": 0.6885869565217392,
                      "train_loss": 3.302424060887304,
                      "val_acc": 0.7435344827586207,
                      "val_ce_original": 0.7393746674060822,
                      "val_ce_sample_weighted": 0.7470864139754196
                    },
                    "selected_epoch": 100,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed2-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.98062219619751,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4949184782608695,
                        "train_loss": 4.718195532519242,
                        "val_acc": 0.534051724137931,
                        "val_ce_original": 1.113954765399297,
                        "val_ce_sample_weighted": 1.124423219006637
                      },
                      "11-20": {
                        "gradient_l2": 13.316605758666991,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5983967391304349,
                        "train_loss": 4.097075603337123,
                        "val_acc": 0.6432112068965518,
                        "val_ce_original": 0.9293251985311508,
                        "val_ce_sample_weighted": 0.9452595393205512
                      },
                      "21-30": {
                        "gradient_l2": 13.463283061981201,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6299728260869566,
                        "train_loss": 3.8502517597428687,
                        "val_acc": 0.6685344827586208,
                        "val_ce_original": 0.8617838335037231,
                        "val_ce_sample_weighted": 0.8794138709018972
                      },
                      "81-90": {
                        "gradient_l2": 13.984842014312743,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6932608695652174,
                        "train_loss": 3.3459657155234233,
                        "val_acc": 0.7185344827586208,
                        "val_ce_original": 0.7455746784806252,
                        "val_ce_sample_weighted": 0.7633014106031123
                      },
                      "91-100": {
                        "gradient_l2": 15.630948066711426,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6961684782608695,
                        "train_loss": 3.327439219787203,
                        "val_acc": 0.7240301724137932,
                        "val_ce_original": 0.7400002120931944,
                        "val_ce_sample_weighted": 0.7579029702420893
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.632355690002441,
                      "learning_rate": 0.001,
                      "train_acc": 0.696195652173913,
                      "train_loss": 3.343849547978105,
                      "val_acc": 0.7413793103448276,
                      "val_ce_original": 0.7447737117608388,
                      "val_ce_sample_weighted": 0.7613001404137447
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed2-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.519194173812867,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.51625,
                        "train_loss": 4.590409232830179,
                        "val_acc": 0.5723060344827586,
                        "val_ce_original": 1.0756687311331432,
                        "val_ce_sample_weighted": 1.0828613455953269
                      },
                      "11-20": {
                        "gradient_l2": 13.432882118225098,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6226902173913044,
                        "train_loss": 3.9058659545306496,
                        "val_acc": 0.675,
                        "val_ce_original": 0.8811364098389944,
                        "val_ce_sample_weighted": 0.8918273640090021
                      },
                      "21-30": {
                        "gradient_l2": 13.991458129882812,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6588858695652173,
                        "train_loss": 3.632274280745407,
                        "val_acc": 0.6965517241379311,
                        "val_ce_original": 0.8138788294792174,
                        "val_ce_sample_weighted": 0.8271749917803138
                      },
                      "81-90": {
                        "gradient_l2": 15.41814546585083,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7271739130434783,
                        "train_loss": 3.0884110545289927,
                        "val_acc": 0.7584051724137931,
                        "val_ce_original": 0.6874966847896576,
                        "val_ce_sample_weighted": 0.7012941938022087
                      },
                      "91-100": {
                        "gradient_l2": 14.645201396942138,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7301086956521738,
                        "train_loss": 3.0572019934654238,
                        "val_acc": 0.7639008620689656,
                        "val_ce_original": 0.6806047386924426,
                        "val_ce_sample_weighted": 0.6944085280956893
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.395772933959961,
                      "learning_rate": 0.001,
                      "train_acc": 0.7260869565217392,
                      "train_loss": 3.082030103124421,
                      "val_acc": 0.7780172413793104,
                      "val_ce_original": 0.6619293491045634,
                      "val_ce_sample_weighted": 0.6752431700969564
                    },
                    "selected_epoch": 99,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed2-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.820797634124755,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4768206521739131,
                        "train_loss": 4.798479901922161,
                        "val_acc": 0.5211206896551724,
                        "val_ce_original": 1.1347371510664623,
                        "val_ce_sample_weighted": 1.144028566418023
                      },
                      "11-20": {
                        "gradient_l2": 13.606401729583741,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5798913043478262,
                        "train_loss": 4.1942634541412875,
                        "val_acc": 0.6217672413793103,
                        "val_ce_original": 0.9566778198877971,
                        "val_ce_sample_weighted": 0.9719157745098246
                      },
                      "21-30": {
                        "gradient_l2": 13.661552238464356,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6139402173913043,
                        "train_loss": 3.9420990783592744,
                        "val_acc": 0.6579741379310345,
                        "val_ce_original": 0.8859940447409947,
                        "val_ce_sample_weighted": 0.9027495928879441
                      },
                      "81-90": {
                        "gradient_l2": 14.903040981292724,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6829891304347826,
                        "train_loss": 3.43408046220911,
                        "val_acc": 0.7134698275862068,
                        "val_ce_original": 0.7589177478353183,
                        "val_ce_sample_weighted": 0.7766091184883281
                      },
                      "91-100": {
                        "gradient_l2": 14.788256740570068,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6865217391304348,
                        "train_loss": 3.4011098705489062,
                        "val_acc": 0.721551724137931,
                        "val_ce_original": 0.7547579287489256,
                        "val_ce_sample_weighted": 0.7724304903683991
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.176361083984375,
                      "learning_rate": 0.001,
                      "train_acc": 0.678804347826087,
                      "train_loss": 3.3979522729742118,
                      "val_acc": 0.7338362068965517,
                      "val_ce_original": 0.7530214538176855,
                      "val_ce_sample_weighted": 0.7707722932100296
                    },
                    "selected_epoch": 92,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed2-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.499757194519043,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5063858695652174,
                        "train_loss": 4.628360214726678,
                        "val_acc": 0.5581896551724138,
                        "val_ce_original": 1.0902476521333058,
                        "val_ce_sample_weighted": 1.098225634468013
                      },
                      "11-20": {
                        "gradient_l2": 14.400776386260986,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6163858695652173,
                        "train_loss": 3.968294617636451,
                        "val_acc": 0.6665948275862069,
                        "val_ce_original": 0.9001951255400977,
                        "val_ce_sample_weighted": 0.9120752269851751
                      },
                      "21-30": {
                        "gradient_l2": 12.452049732208252,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6471739130434783,
                        "train_loss": 3.7136572143127173,
                        "val_acc": 0.6921336206896552,
                        "val_ce_original": 0.8309463618199031,
                        "val_ce_sample_weighted": 0.8442045818115103
                      },
                      "81-90": {
                        "gradient_l2": 15.722840595245362,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7127989130434782,
                        "train_loss": 3.200064717490098,
                        "val_acc": 0.7491379310344828,
                        "val_ce_original": 0.7058343509833017,
                        "val_ce_sample_weighted": 0.7200427839468265
                      },
                      "91-100": {
                        "gradient_l2": 14.98675012588501,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7128532608695652,
                        "train_loss": 3.174063132960221,
                        "val_acc": 0.7483836206896551,
                        "val_ce_original": 0.7038051372766494,
                        "val_ce_sample_weighted": 0.7181392999558613
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.714887619018555,
                      "learning_rate": 0.001,
                      "train_acc": 0.7160326086956522,
                      "train_loss": 3.1798828264762617,
                      "val_acc": 0.7575431034482759,
                      "val_ce_original": 0.6942067980766297,
                      "val_ce_sample_weighted": 0.708998690391409
                    },
                    "selected_epoch": 85,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed2-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.318591451644897,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.507391304347826,
                        "train_loss": 4.605928903201531,
                        "val_acc": 0.5461206896551725,
                        "val_ce_original": 1.0935836410522461,
                        "val_ce_sample_weighted": 1.1010871580962476
                      },
                      "11-20": {
                        "gradient_l2": 13.643395614624023,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6109239130434783,
                        "train_loss": 3.940610994552743,
                        "val_acc": 0.6497844827586207,
                        "val_ce_original": 0.905274385213852,
                        "val_ce_sample_weighted": 0.9166635844214209
                      },
                      "21-30": {
                        "gradient_l2": 12.989274787902833,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6475815217391304,
                        "train_loss": 3.7020638379557376,
                        "val_acc": 0.6788793103448276,
                        "val_ce_original": 0.8458303376038868,
                        "val_ce_sample_weighted": 0.8591665646125529
                      },
                      "81-90": {
                        "gradient_l2": 15.015137767791748,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7100815217391304,
                        "train_loss": 3.162871828161437,
                        "val_acc": 0.743426724137931,
                        "val_ce_original": 0.7154116700092952,
                        "val_ce_sample_weighted": 0.7307743674722211
                      },
                      "91-100": {
                        "gradient_l2": 15.418032360076904,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.714945652173913,
                        "train_loss": 3.1331271245561796,
                        "val_acc": 0.7389008620689654,
                        "val_ce_original": 0.7137434767683347,
                        "val_ce_sample_weighted": 0.7292644601957552
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.585548400878906,
                      "learning_rate": 0.001,
                      "train_acc": 0.7048913043478261,
                      "train_loss": 3.1492114724784064,
                      "val_acc": 0.7607758620689655,
                      "val_ce_original": 0.7022340307633083,
                      "val_ce_sample_weighted": 0.7183335202521292
                    },
                    "selected_epoch": 85,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed2-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.221729755401611,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5115760869565217,
                        "train_loss": 4.598008915062609,
                        "val_acc": 0.5557112068965517,
                        "val_ce_original": 1.0825887954235078,
                        "val_ce_sample_weighted": 1.0909898291374076
                      },
                      "11-20": {
                        "gradient_l2": 13.001802539825439,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.618641304347826,
                        "train_loss": 3.90328496077965,
                        "val_acc": 0.6747844827586207,
                        "val_ce_original": 0.8726161942879358,
                        "val_ce_sample_weighted": 0.8864782369342343
                      },
                      "21-30": {
                        "gradient_l2": 13.648402881622314,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6531521739130436,
                        "train_loss": 3.627178293261035,
                        "val_acc": 0.7056034482758621,
                        "val_ce_original": 0.7922421373923619,
                        "val_ce_sample_weighted": 0.8074654706593218
                      },
                      "81-90": {
                        "gradient_l2": 17.792088413238524,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7224184782608696,
                        "train_loss": 3.079199799586987,
                        "val_acc": 0.7633620689655173,
                        "val_ce_original": 0.6562379199266435,
                        "val_ce_sample_weighted": 0.671732989056357
                      },
                      "91-100": {
                        "gradient_l2": 18.96769561767578,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7230434782608697,
                        "train_loss": 3.056793824968667,
                        "val_acc": 0.7620689655172415,
                        "val_ce_original": 0.6522196924686432,
                        "val_ce_sample_weighted": 0.6680375604793942
                      }
                    },
                    "selected": {
                      "gradient_l2": 23.154605865478516,
                      "learning_rate": 0.001,
                      "train_acc": 0.7228260869565217,
                      "train_loss": 3.1075432958274054,
                      "val_acc": 0.78125,
                      "val_ce_original": 0.6445413986841838,
                      "val_ce_sample_weighted": 0.660269441275761
                    },
                    "selected_epoch": 85,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed2-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.442570209503174,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5004891304347827,
                        "train_loss": 4.642202921571403,
                        "val_acc": 0.5359913793103448,
                        "val_ce_original": 1.105939970413844,
                        "val_ce_sample_weighted": 1.1138386019344988
                      },
                      "11-20": {
                        "gradient_l2": 10.3592041015625,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5942934782608695,
                        "train_loss": 4.040442926308204,
                        "val_acc": 0.6314655172413792,
                        "val_ce_original": 0.9383086709181466,
                        "val_ce_sample_weighted": 0.9506165592834867
                      },
                      "21-30": {
                        "gradient_l2": 11.571383953094482,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6248913043478261,
                        "train_loss": 3.8168002038166433,
                        "val_acc": 0.6615301724137932,
                        "val_ce_original": 0.8788940801223118,
                        "val_ce_sample_weighted": 0.8931161147767102
                      },
                      "81-90": {
                        "gradient_l2": 14.696222400665283,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6921739130434783,
                        "train_loss": 3.3177902616303543,
                        "val_acc": 0.7275862068965517,
                        "val_ce_original": 0.7527674499154091,
                        "val_ce_sample_weighted": 0.76952964360344
                      },
                      "91-100": {
                        "gradient_l2": 14.568789005279541,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6937228260869566,
                        "train_loss": 3.2729461336957995,
                        "val_acc": 0.7216594827586207,
                        "val_ce_original": 0.7426874340573947,
                        "val_ce_sample_weighted": 0.7600569497408538
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.478469848632812,
                      "learning_rate": 0.001,
                      "train_acc": 0.6951086956521739,
                      "train_loss": 3.3343991205610077,
                      "val_acc": 0.7413793103448276,
                      "val_ce_original": 0.7382678141196569,
                      "val_ce_sample_weighted": 0.7563628518375857
                    },
                    "selected_epoch": 85,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed2-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 8.357594013214111,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4775815217391305,
                        "train_loss": 4.80007808989492,
                        "val_acc": 0.512823275862069,
                        "val_ce_original": 1.1464188667138417,
                        "val_ce_sample_weighted": 1.1529874452229205
                      },
                      "11-20": {
                        "gradient_l2": 10.990390872955322,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5787500000000001,
                        "train_loss": 4.219992513903256,
                        "val_acc": 0.6237068965517241,
                        "val_ce_original": 0.9785988036791485,
                        "val_ce_sample_weighted": 0.9887937015500563
                      },
                      "21-30": {
                        "gradient_l2": 12.258096981048585,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6187771739130434,
                        "train_loss": 3.9466362805202087,
                        "val_acc": 0.6587284482758621,
                        "val_ce_original": 0.8983401757478713,
                        "val_ce_sample_weighted": 0.9109441168349365
                      },
                      "81-90": {
                        "gradient_l2": 15.608735466003418,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6882608695652175,
                        "train_loss": 3.412074449966694,
                        "val_acc": 0.7193965517241379,
                        "val_ce_original": 0.7598148626089095,
                        "val_ce_sample_weighted": 0.7750745228652296
                      },
                      "91-100": {
                        "gradient_l2": 14.093114852905273,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.688641304347826,
                        "train_loss": 3.3712997674942016,
                        "val_acc": 0.7235991379310345,
                        "val_ce_original": 0.7532978083690007,
                        "val_ce_sample_weighted": 0.7681548517325829
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.084976196289062,
                      "learning_rate": 0.001,
                      "train_acc": 0.69375,
                      "train_loss": 3.381355149992581,
                      "val_acc": 0.7446120689655172,
                      "val_ce_original": 0.7384641389052073,
                      "val_ce_sample_weighted": 0.7531271987947924
                    },
                    "selected_epoch": 99,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed2-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.399607515335083,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.48834239130434787,
                        "train_loss": 4.74459973902538,
                        "val_acc": 0.5255387931034483,
                        "val_ce_original": 1.1444415771961212,
                        "val_ce_sample_weighted": 1.1483331341167975
                      },
                      "11-20": {
                        "gradient_l2": 12.983745193481445,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5922554347826087,
                        "train_loss": 4.0898962732019095,
                        "val_acc": 0.6220905172413793,
                        "val_ce_original": 0.9762282105286916,
                        "val_ce_sample_weighted": 0.9800329263868004
                      },
                      "21-30": {
                        "gradient_l2": 13.668800926208496,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6271195652173913,
                        "train_loss": 3.823104273039719,
                        "val_acc": 0.6609913793103448,
                        "val_ce_original": 0.9040504610538482,
                        "val_ce_sample_weighted": 0.9072811239752274
                      },
                      "81-90": {
                        "gradient_l2": 15.82548713684082,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6883695652173912,
                        "train_loss": 3.3068198495897754,
                        "val_acc": 0.7171336206896551,
                        "val_ce_original": 0.7816840738058091,
                        "val_ce_sample_weighted": 0.7832575247205538
                      },
                      "91-100": {
                        "gradient_l2": 13.799012184143066,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6998369565217392,
                        "train_loss": 3.24930100440979,
                        "val_acc": 0.7181034482758621,
                        "val_ce_original": 0.7749099630117415,
                        "val_ce_sample_weighted": 0.7766999559155826
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.709870338439941,
                      "learning_rate": 0.001,
                      "train_acc": 0.7024456521739131,
                      "train_loss": 3.25158389272361,
                      "val_acc": 0.7359913793103449,
                      "val_ce_original": 0.7670401076475779,
                      "val_ce_sample_weighted": 0.7686142921447754
                    },
                    "selected_epoch": 100,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R1-BNCI2014001-seed1-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.237043476104738,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5043206521739131,
                        "train_loss": 4.597346393404336,
                        "val_acc": 0.5629310344827586,
                        "val_ce_original": 1.0889710772037504,
                        "val_ce_sample_weighted": 1.09014239927818
                      },
                      "11-20": {
                        "gradient_l2": 23.699676513671875,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6122282608695653,
                        "train_loss": 3.8736639096819125,
                        "val_acc": 0.6574353448275861,
                        "val_ce_original": 0.9052679610252381,
                        "val_ce_sample_weighted": 0.9090391709886749
                      },
                      "21-30": {
                        "gradient_l2": 23.522946929931642,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6459239130434782,
                        "train_loss": 3.5809130146585657,
                        "val_acc": 0.6796336206896552,
                        "val_ce_original": 0.8422346462806065,
                        "val_ce_sample_weighted": 0.8490361238348072
                      },
                      "81-90": {
                        "gradient_l2": 20.66509656906128,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7085597826086956,
                        "train_loss": 3.0524527159230463,
                        "val_acc": 0.7227370689655171,
                        "val_ce_original": 0.7498970723152161,
                        "val_ce_sample_weighted": 0.7559925638396164
                      },
                      "91-100": {
                        "gradient_l2": 21.314333152770995,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7117119565217391,
                        "train_loss": 3.029268020802531,
                        "val_acc": 0.7198275862068966,
                        "val_ce_original": 0.7461948599418005,
                        "val_ce_sample_weighted": 0.7520297604388204
                      }
                    },
                    "selected": {
                      "gradient_l2": 23.008581161499023,
                      "learning_rate": 0.001,
                      "train_acc": 0.7152173913043478,
                      "train_loss": 3.0348769467452477,
                      "val_acc": 0.7456896551724138,
                      "val_ce_original": 0.7389531016349793,
                      "val_ce_sample_weighted": 0.7446079788536861
                    },
                    "selected_epoch": 85,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R1-BNCI2014001-seed1-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.175100135803223,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5177989130434782,
                        "train_loss": 4.494020544660502,
                        "val_acc": 0.5823275862068966,
                        "val_ce_original": 1.0597346460819246,
                        "val_ce_sample_weighted": 1.0604296213593976
                      },
                      "11-20": {
                        "gradient_l2": 23.339969062805174,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6360326086956521,
                        "train_loss": 3.6813382247398643,
                        "val_acc": 0.6851293103448276,
                        "val_ce_original": 0.8545976018905639,
                        "val_ce_sample_weighted": 0.8559122241776566
                      },
                      "21-30": {
                        "gradient_l2": 23.529960060119627,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6688858695652173,
                        "train_loss": 3.3802869344579762,
                        "val_acc": 0.715948275862069,
                        "val_ce_original": 0.7826489863793055,
                        "val_ce_sample_weighted": 0.7868717672496006
                      },
                      "81-90": {
                        "gradient_l2": 21.853095722198486,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.731195652173913,
                        "train_loss": 2.851504421439664,
                        "val_acc": 0.7665948275862069,
                        "val_ce_original": 0.6784310509761176,
                        "val_ce_sample_weighted": 0.6819136153007376
                      },
                      "91-100": {
                        "gradient_l2": 20.8506778717041,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7367934782608696,
                        "train_loss": 2.8157621455603636,
                        "val_acc": 0.7731681034482759,
                        "val_ce_original": 0.670768561164538,
                        "val_ce_sample_weighted": 0.6734469491859962
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.225149154663086,
                      "learning_rate": 0.001,
                      "train_acc": 0.7355978260869566,
                      "train_loss": 2.8186935063066154,
                      "val_acc": 0.7823275862068966,
                      "val_ce_original": 0.665717895825704,
                      "val_ce_sample_weighted": 0.6679635068465923
                    },
                    "selected_epoch": 86,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R1-BNCI2014001-seed1-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.666642379760741,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4923641304347826,
                        "train_loss": 4.633383406030721,
                        "val_acc": 0.5411637931034483,
                        "val_ce_original": 1.1151734169324237,
                        "val_ce_sample_weighted": 1.1166673929526887
                      },
                      "11-20": {
                        "gradient_l2": 19.836003303527832,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6011684782608697,
                        "train_loss": 3.9436722027844398,
                        "val_acc": 0.6387931034482759,
                        "val_ce_original": 0.9415125248829523,
                        "val_ce_sample_weighted": 0.9448001094933213
                      },
                      "21-30": {
                        "gradient_l2": 21.761647987365723,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.635,
                        "train_loss": 3.663535876931815,
                        "val_acc": 0.6660560344827586,
                        "val_ce_original": 0.8796871268749236,
                        "val_ce_sample_weighted": 0.8858592600658023
                      },
                      "81-90": {
                        "gradient_l2": 19.00731964111328,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6931793478260869,
                        "train_loss": 3.1479475876380656,
                        "val_acc": 0.711206896551724,
                        "val_ce_original": 0.7847292753060658,
                        "val_ce_sample_weighted": 0.7921642722754643
                      },
                      "91-100": {
                        "gradient_l2": 21.58450803756714,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7011956521739131,
                        "train_loss": 3.0922601416193203,
                        "val_acc": 0.7110991379310343,
                        "val_ce_original": 0.7821510428190231,
                        "val_ce_sample_weighted": 0.7888399677029972
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.92432403564453,
                      "learning_rate": 0.001,
                      "train_acc": 0.6942934782608695,
                      "train_loss": 3.156804388967054,
                      "val_acc": 0.7241379310344828,
                      "val_ce_original": 0.7622751553853353,
                      "val_ce_sample_weighted": 0.7701551235955337
                    },
                    "selected_epoch": 86,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R1-BNCI2014001-seed1-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.94355173110962,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5091847826086957,
                        "train_loss": 4.55810670030528,
                        "val_acc": 0.5608836206896551,
                        "val_ce_original": 1.0828008457024894,
                        "val_ce_sample_weighted": 1.0843492542875226
                      },
                      "11-20": {
                        "gradient_l2": 21.622395324707032,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6275271739130435,
                        "train_loss": 3.7530036552199,
                        "val_acc": 0.6709051724137931,
                        "val_ce_original": 0.8803097605705261,
                        "val_ce_sample_weighted": 0.8834165805372699
                      },
                      "21-30": {
                        "gradient_l2": 23.52211093902588,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6610054347826088,
                        "train_loss": 3.4740373475798245,
                        "val_acc": 0.691271551724138,
                        "val_ce_original": 0.8173203454415005,
                        "val_ce_sample_weighted": 0.8228915270032553
                      },
                      "81-90": {
                        "gradient_l2": 22.620314598083496,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7205706521739131,
                        "train_loss": 2.955502134150472,
                        "val_acc": 0.7377155172413793,
                        "val_ce_original": 0.721963134209315,
                        "val_ce_sample_weighted": 0.7259232048330635
                      },
                      "91-100": {
                        "gradient_l2": 22.168305015563966,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7286141304347826,
                        "train_loss": 2.8769221982051585,
                        "val_acc": 0.7375,
                        "val_ce_original": 0.7135756313800812,
                        "val_ce_sample_weighted": 0.7180572176801747
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.588668823242188,
                      "learning_rate": 0.001,
                      "train_acc": 0.7244565217391304,
                      "train_loss": 2.910540847942747,
                      "val_acc": 0.7532327586206896,
                      "val_ce_original": 0.7019476473331452,
                      "val_ce_sample_weighted": 0.7082916333757597
                    },
                    "selected_epoch": 94,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R1-BNCI2014001-seed1-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.866812992095948,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5021467391304348,
                        "train_loss": 4.5796783130744405,
                        "val_acc": 0.5566810344827585,
                        "val_ce_original": 1.0863329664866128,
                        "val_ce_sample_weighted": 1.089801969815945
                      },
                      "11-20": {
                        "gradient_l2": 18.95201416015625,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6176902173913044,
                        "train_loss": 3.805642112781262,
                        "val_acc": 0.6775862068965517,
                        "val_ce_original": 0.8863424122333526,
                        "val_ce_sample_weighted": 0.8907995201390365
                      },
                      "21-30": {
                        "gradient_l2": 20.10222759246826,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.652445652173913,
                        "train_loss": 3.509164734544425,
                        "val_acc": 0.7044181034482759,
                        "val_ce_original": 0.8214152538776398,
                        "val_ce_sample_weighted": 0.8272153796820805
                      },
                      "81-90": {
                        "gradient_l2": 20.769120693206787,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7185597826086957,
                        "train_loss": 2.9518756346455937,
                        "val_acc": 0.7476293103448277,
                        "val_ce_original": 0.704483629266421,
                        "val_ce_sample_weighted": 0.7097366910556266
                      },
                      "91-100": {
                        "gradient_l2": 22.078697681427002,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7224184782608696,
                        "train_loss": 2.9152315717318964,
                        "val_acc": 0.751616379310345,
                        "val_ce_original": 0.6983768399556478,
                        "val_ce_sample_weighted": 0.7035683481857695
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.63719654083252,
                      "learning_rate": 0.001,
                      "train_acc": 0.7127717391304348,
                      "train_loss": 2.9569770837652274,
                      "val_acc": 0.7607758620689655,
                      "val_ce_original": 0.6999128520488739,
                      "val_ce_sample_weighted": 0.7035954759038728
                    },
                    "selected_epoch": 82,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R1-BNCI2014001-seed1-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.32265157699585,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5082065217391304,
                        "train_loss": 4.536464459320594,
                        "val_acc": 0.5668103448275862,
                        "val_ce_original": 1.0713735981782277,
                        "val_ce_sample_weighted": 1.0735026232127487
                      },
                      "11-20": {
                        "gradient_l2": 19.427552032470704,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6220923913043477,
                        "train_loss": 3.7492296893021155,
                        "val_acc": 0.6809267241379311,
                        "val_ce_original": 0.86473763803641,
                        "val_ce_sample_weighted": 0.8689357350612508
                      },
                      "21-30": {
                        "gradient_l2": 21.359061431884765,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6611684782608697,
                        "train_loss": 3.4412530286558742,
                        "val_acc": 0.7090517241379309,
                        "val_ce_original": 0.7946180411179861,
                        "val_ce_sample_weighted": 0.8012106926276766
                      },
                      "81-90": {
                        "gradient_l2": 23.84708547592163,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7319565217391305,
                        "train_loss": 2.8230987413176174,
                        "val_acc": 0.7514008620689655,
                        "val_ce_original": 0.6690612278381983,
                        "val_ce_sample_weighted": 0.6746478558614337
                      },
                      "91-100": {
                        "gradient_l2": 22.12320327758789,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7327717391304348,
                        "train_loss": 2.8024456714761667,
                        "val_acc": 0.7592672413793105,
                        "val_ce_original": 0.659501593609651,
                        "val_ce_sample_weighted": 0.6648251344417704
                      }
                    },
                    "selected": {
                      "gradient_l2": 23.373010635375977,
                      "learning_rate": 0.001,
                      "train_acc": 0.7377717391304348,
                      "train_loss": 2.83239000008024,
                      "val_acc": 0.771551724137931,
                      "val_ce_original": 0.6514083554347356,
                      "val_ce_sample_weighted": 0.6571191765111069
                    },
                    "selected_epoch": 96,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R1-BNCI2014001-seed1-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.51226634979248,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.496820652173913,
                        "train_loss": 4.60714282167369,
                        "val_acc": 0.5566810344827586,
                        "val_ce_original": 1.0925589664777122,
                        "val_ce_sample_weighted": 1.095696608773593
                      },
                      "11-20": {
                        "gradient_l2": 20.543135833740234,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6136956521739131,
                        "train_loss": 3.8470952325853807,
                        "val_acc": 0.6575431034482758,
                        "val_ce_original": 0.9045900297164916,
                        "val_ce_sample_weighted": 0.9109872976253772
                      },
                      "21-30": {
                        "gradient_l2": 19.004262447357178,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6459782608695652,
                        "train_loss": 3.5640374323417396,
                        "val_acc": 0.6793103448275863,
                        "val_ce_original": 0.8435279442866642,
                        "val_ce_sample_weighted": 0.8514667486322336
                      },
                      "81-90": {
                        "gradient_l2": 25.15284366607666,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7028260869565217,
                        "train_loss": 3.071343523058398,
                        "val_acc": 0.7242456896551724,
                        "val_ce_original": 0.7506970211863517,
                        "val_ce_sample_weighted": 0.7570150962163662
                      },
                      "91-100": {
                        "gradient_l2": 20.79046974182129,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7082608695652174,
                        "train_loss": 3.045710118063565,
                        "val_acc": 0.7245689655172415,
                        "val_ce_original": 0.7504621960719426,
                        "val_ce_sample_weighted": 0.7564708590507507
                      }
                    },
                    "selected": {
                      "gradient_l2": 21.873329162597656,
                      "learning_rate": 0.001,
                      "train_acc": 0.70625,
                      "train_loss": 3.035618613506186,
                      "val_acc": 0.7413793103448276,
                      "val_ce_original": 0.7292673846085866,
                      "val_ce_sample_weighted": 0.736566619626407
                    },
                    "selected_epoch": 97,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R1-BNCI2014001-seed1-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.107716751098632,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.49114130434782605,
                        "train_loss": 4.652131133655022,
                        "val_acc": 0.5364224137931034,
                        "val_ce_original": 1.1180794330437978,
                        "val_ce_sample_weighted": 1.1203955157049772
                      },
                      "11-20": {
                        "gradient_l2": 23.333734703063964,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6018749999999999,
                        "train_loss": 3.9446308732032778,
                        "val_acc": 0.6370689655172413,
                        "val_ce_original": 0.9458683121204376,
                        "val_ce_sample_weighted": 0.9509127244867127
                      },
                      "21-30": {
                        "gradient_l2": 20.534948348999023,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6380706521739132,
                        "train_loss": 3.6552431250440662,
                        "val_acc": 0.663793103448276,
                        "val_ce_original": 0.8854098790884016,
                        "val_ce_sample_weighted": 0.8917734433864725
                      },
                      "81-90": {
                        "gradient_l2": 23.612644577026366,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7021195652173913,
                        "train_loss": 3.1340613324066693,
                        "val_acc": 0.7113146551724138,
                        "val_ce_original": 0.7790600810448328,
                        "val_ce_sample_weighted": 0.7857836075897875
                      },
                      "91-100": {
                        "gradient_l2": 18.338453578948975,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7035597826086957,
                        "train_loss": 3.09603955046884,
                        "val_acc": 0.7115301724137931,
                        "val_ce_original": 0.7738340330123902,
                        "val_ce_sample_weighted": 0.780943236782633
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.6256103515625,
                      "learning_rate": 0.001,
                      "train_acc": 0.6986413043478261,
                      "train_loss": 3.1158443730452965,
                      "val_acc": 0.7252155172413793,
                      "val_ce_original": 0.7646298031012217,
                      "val_ce_sample_weighted": 0.7725056656475725
                    },
                    "selected_epoch": 82,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R1-BNCI2014001-seed1-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 19.982316493988037,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5014945652173913,
                        "train_loss": 4.601455464445311,
                        "val_acc": 0.558728448275862,
                        "val_ce_original": 1.0899437459309895,
                        "val_ce_sample_weighted": 1.0969210371888916
                      },
                      "11-20": {
                        "gradient_l2": 24.819624519348146,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6072010869565216,
                        "train_loss": 3.9037214694351987,
                        "val_acc": 0.6422413793103449,
                        "val_ce_original": 0.9206605700651804,
                        "val_ce_sample_weighted": 0.9296739537140418
                      },
                      "21-30": {
                        "gradient_l2": 22.096990203857423,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6414130434782609,
                        "train_loss": 3.6357758246619127,
                        "val_acc": 0.6669181034482758,
                        "val_ce_original": 0.87062890569369,
                        "val_ce_sample_weighted": 0.8806468114770691
                      },
                      "81-90": {
                        "gradient_l2": 21.767599296569824,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.703858695652174,
                        "train_loss": 3.116810880447256,
                        "val_acc": 0.7094827586206897,
                        "val_ce_original": 0.7727703658739726,
                        "val_ce_sample_weighted": 0.7838594604155114
                      },
                      "91-100": {
                        "gradient_l2": 20.897622680664064,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7101086956521738,
                        "train_loss": 3.066996199714726,
                        "val_acc": 0.7105603448275862,
                        "val_ce_original": 0.7655205871661505,
                        "val_ce_sample_weighted": 0.7765560532438345
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.40102767944336,
                      "learning_rate": 0.001,
                      "train_acc": 0.6910326086956522,
                      "train_loss": 3.1024905648724785,
                      "val_acc": 0.7241379310344828,
                      "val_ce_original": 0.7753571073214213,
                      "val_ce_sample_weighted": 0.7848411695710544
                    },
                    "selected_epoch": 79,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R1-BNCI2014001-seed2-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 18.86885061264038,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5084510869565217,
                        "train_loss": 4.560667906136349,
                        "val_acc": 0.5292025862068966,
                        "val_ce_original": 1.1203710536162057,
                        "val_ce_sample_weighted": 1.1279757914872006
                      },
                      "11-20": {
                        "gradient_l2": 21.128190994262695,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6134510869565217,
                        "train_loss": 3.828980651806141,
                        "val_acc": 0.6317887931034484,
                        "val_ce_original": 0.9303912997245789,
                        "val_ce_sample_weighted": 0.9433952230831671
                      },
                      "21-30": {
                        "gradient_l2": 20.08806447982788,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6488315217391305,
                        "train_loss": 3.576346726253115,
                        "val_acc": 0.6590517241379311,
                        "val_ce_original": 0.8684145681063334,
                        "val_ce_sample_weighted": 0.8837963796895126
                      },
                      "81-90": {
                        "gradient_l2": 18.936716175079347,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7088315217391304,
                        "train_loss": 3.024634875305768,
                        "val_acc": 0.7174568965517242,
                        "val_ce_original": 0.7606459875901539,
                        "val_ce_sample_weighted": 0.7765329640487145
                      },
                      "91-100": {
                        "gradient_l2": 22.848692321777342,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7107065217391305,
                        "train_loss": 3.0131653105390486,
                        "val_acc": 0.7226293103448276,
                        "val_ce_original": 0.7536957858006159,
                        "val_ce_sample_weighted": 0.7685944135846763
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.582059860229492,
                      "learning_rate": 0.001,
                      "train_acc": 0.7138586956521739,
                      "train_loss": 3.021340921007354,
                      "val_acc": 0.7316810344827587,
                      "val_ce_original": 0.7593621989091237,
                      "val_ce_sample_weighted": 0.774388654478665
                    },
                    "selected_epoch": 84,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R1-BNCI2014001-seed2-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 19.036228275299074,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5240217391304347,
                        "train_loss": 4.438064599448237,
                        "val_acc": 0.5598060344827587,
                        "val_ce_original": 1.0801411624749502,
                        "val_ce_sample_weighted": 1.0887428082268813
                      },
                      "11-20": {
                        "gradient_l2": 24.275397109985352,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6444565217391304,
                        "train_loss": 3.6383080190625683,
                        "val_acc": 0.6648706896551724,
                        "val_ce_original": 0.8773928451538084,
                        "val_ce_sample_weighted": 0.8892155343088609
                      },
                      "21-30": {
                        "gradient_l2": 21.06129035949707,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6717663043478261,
                        "train_loss": 3.371487598172549,
                        "val_acc": 0.6878232758620689,
                        "val_ce_original": 0.8188347568114598,
                        "val_ce_sample_weighted": 0.8319880944901501
                      },
                      "81-90": {
                        "gradient_l2": 20.12101831436157,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7366304347826086,
                        "train_loss": 2.8088686423055056,
                        "val_acc": 0.7398706896551726,
                        "val_ce_original": 0.710978781580925,
                        "val_ce_sample_weighted": 0.7261887027271862
                      },
                      "91-100": {
                        "gradient_l2": 23.03369884490967,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7403260869565218,
                        "train_loss": 2.7852178127601226,
                        "val_acc": 0.7421336206896552,
                        "val_ce_original": 0.7075744976600011,
                        "val_ce_sample_weighted": 0.72224567604476
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.870370864868164,
                      "learning_rate": 0.001,
                      "train_acc": 0.7358695652173913,
                      "train_loss": 2.8091655065273415,
                      "val_acc": 0.7521551724137931,
                      "val_ce_original": 0.7053706506888072,
                      "val_ce_sample_weighted": 0.7201483095514363
                    },
                    "selected_epoch": 92,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R1-BNCI2014001-seed2-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.13589572906494,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4908695652173913,
                        "train_loss": 4.641229101707195,
                        "val_acc": 0.5315732758620689,
                        "val_ce_original": 1.1172518726189933,
                        "val_ce_sample_weighted": 1.1260152656456521
                      },
                      "11-20": {
                        "gradient_l2": 23.275136947631836,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6023641304347827,
                        "train_loss": 3.93620993721074,
                        "val_acc": 0.6413793103448275,
                        "val_ce_original": 0.9315684111913045,
                        "val_ce_sample_weighted": 0.946319819935437
                      },
                      "21-30": {
                        "gradient_l2": 21.059358406066895,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6318206521739131,
                        "train_loss": 3.6858491860587024,
                        "val_acc": 0.6586206896551725,
                        "val_ce_original": 0.8737767452001572,
                        "val_ce_sample_weighted": 0.8903494285098438
                      },
                      "81-90": {
                        "gradient_l2": 21.256645965576173,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6958423913043479,
                        "train_loss": 3.1405390690112935,
                        "val_acc": 0.7089439655172415,
                        "val_ce_original": 0.7685106585423152,
                        "val_ce_sample_weighted": 0.7873267205624744
                      },
                      "91-100": {
                        "gradient_l2": 22.151101112365723,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7010326086956522,
                        "train_loss": 3.111745845654915,
                        "val_acc": 0.7054956896551724,
                        "val_ce_original": 0.7683035079638163,
                        "val_ce_sample_weighted": 0.7869664086350079
                      }
                    },
                    "selected": {
                      "gradient_l2": 25.188520431518555,
                      "learning_rate": 0.001,
                      "train_acc": 0.69375,
                      "train_loss": 3.145660708690512,
                      "val_acc": 0.7209051724137931,
                      "val_ce_original": 0.7597328503926595,
                      "val_ce_sample_weighted": 0.778069584534086
                    },
                    "selected_epoch": 92,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R1-BNCI2014001-seed2-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.211048316955566,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5182065217391304,
                        "train_loss": 4.4967959477983666,
                        "val_acc": 0.5576508620689655,
                        "val_ce_original": 1.0796142506599424,
                        "val_ce_sample_weighted": 1.0872720636170488
                      },
                      "11-20": {
                        "gradient_l2": 25.301692962646484,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6352445652173913,
                        "train_loss": 3.69197855776754,
                        "val_acc": 0.677478448275862,
                        "val_ce_original": 0.8699329763650894,
                        "val_ce_sample_weighted": 0.8820320617536017
                      },
                      "21-30": {
                        "gradient_l2": 21.63313045501709,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6625,
                        "train_loss": 3.4521712196284335,
                        "val_acc": 0.6961206896551724,
                        "val_ce_original": 0.8175626397132874,
                        "val_ce_sample_weighted": 0.8313239134591202
                      },
                      "81-90": {
                        "gradient_l2": 22.185639572143554,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7248097826086958,
                        "train_loss": 2.911070273045836,
                        "val_acc": 0.7355603448275863,
                        "val_ce_original": 0.7254015232125918,
                        "val_ce_sample_weighted": 0.7421145384167802
                      },
                      "91-100": {
                        "gradient_l2": 22.49370002746582,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7243478260869566,
                        "train_loss": 2.8930403448384383,
                        "val_acc": 0.7396551724137931,
                        "val_ce_original": 0.7185411789019904,
                        "val_ce_sample_weighted": 0.7349669311580987
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.886945724487305,
                      "learning_rate": 0.001,
                      "train_acc": 0.7154891304347826,
                      "train_loss": 2.9482029059837602,
                      "val_acc": 0.7489224137931034,
                      "val_ce_original": 0.7140318463246028,
                      "val_ce_sample_weighted": 0.7310343420711057
                    },
                    "selected_epoch": 80,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R1-BNCI2014001-seed2-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.162197494506835,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5148097826086957,
                        "train_loss": 4.5163029498067395,
                        "val_acc": 0.5478448275862069,
                        "val_ce_original": 1.0854730768998462,
                        "val_ce_sample_weighted": 1.093454794431555
                      },
                      "11-20": {
                        "gradient_l2": 22.406682205200195,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6270652173913043,
                        "train_loss": 3.7475925396228655,
                        "val_acc": 0.6619612068965517,
                        "val_ce_original": 0.8915000063180922,
                        "val_ce_sample_weighted": 0.9040311557465586
                      },
                      "21-30": {
                        "gradient_l2": 20.68774633407593,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6561684782608694,
                        "train_loss": 3.491964248131061,
                        "val_acc": 0.6893318965517241,
                        "val_ce_original": 0.8350918396313987,
                        "val_ce_sample_weighted": 0.8491634726524353
                      },
                      "81-90": {
                        "gradient_l2": 21.590284442901613,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7247010869565216,
                        "train_loss": 2.9069078472153893,
                        "val_acc": 0.7344827586206896,
                        "val_ce_original": 0.7120479919513066,
                        "val_ce_sample_weighted": 0.7272045558896558
                      },
                      "91-100": {
                        "gradient_l2": 21.957592296600343,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.730516304347826,
                        "train_loss": 2.853184069436172,
                        "val_acc": 0.7344827586206897,
                        "val_ce_original": 0.7179586738348007,
                        "val_ce_sample_weighted": 0.7326257346005276
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.039716720581055,
                      "learning_rate": 0.001,
                      "train_acc": 0.7339673913043478,
                      "train_loss": 2.8447164091570625,
                      "val_acc": 0.7510775862068966,
                      "val_ce_original": 0.7170842230319977,
                      "val_ce_sample_weighted": 0.731960561768762
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R1-BNCI2014001-seed2-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.21697778701782,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5165489130434783,
                        "train_loss": 4.474529652759946,
                        "val_acc": 0.5438577586206897,
                        "val_ce_original": 1.0842190456390381,
                        "val_ce_sample_weighted": 1.092539957474018
                      },
                      "11-20": {
                        "gradient_l2": 21.24131088256836,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6349184782608696,
                        "train_loss": 3.6483340357912,
                        "val_acc": 0.6603448275862069,
                        "val_ce_original": 0.8691035505135855,
                        "val_ce_sample_weighted": 0.8825015026947549
                      },
                      "21-30": {
                        "gradient_l2": 21.94452896118164,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6674728260869565,
                        "train_loss": 3.366269264138978,
                        "val_acc": 0.6894396551724137,
                        "val_ce_original": 0.8039816045761109,
                        "val_ce_sample_weighted": 0.8188954916493646
                      },
                      "81-90": {
                        "gradient_l2": 19.735461044311524,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.734266304347826,
                        "train_loss": 2.791427927592705,
                        "val_acc": 0.7414870689655173,
                        "val_ce_original": 0.6793998749057452,
                        "val_ce_sample_weighted": 0.6944807689251571
                      },
                      "91-100": {
                        "gradient_l2": 22.789042472839355,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7347010869565217,
                        "train_loss": 2.763524567053236,
                        "val_acc": 0.7461206896551724,
                        "val_ce_original": 0.679532882074515,
                        "val_ce_sample_weighted": 0.694150029225596
                      }
                    },
                    "selected": {
                      "gradient_l2": 22.573789596557617,
                      "learning_rate": 0.001,
                      "train_acc": 0.7339673913043478,
                      "train_loss": 2.784975824684932,
                      "val_acc": 0.759698275862069,
                      "val_ce_original": 0.6637585699558258,
                      "val_ce_sample_weighted": 0.6758236936454115
                    },
                    "selected_epoch": 99,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R1-BNCI2014001-seed2-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.584283065795898,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5027989130434782,
                        "train_loss": 4.584836322274701,
                        "val_acc": 0.5275862068965517,
                        "val_ce_original": 1.1113469366232556,
                        "val_ce_sample_weighted": 1.1200990835140492
                      },
                      "11-20": {
                        "gradient_l2": 17.622768306732176,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6171739130434782,
                        "train_loss": 3.7982243694108107,
                        "val_acc": 0.6373922413793104,
                        "val_ce_original": 0.9188405927022298,
                        "val_ce_sample_weighted": 0.9322772683768438
                      },
                      "21-30": {
                        "gradient_l2": 20.53634910583496,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6514130434782608,
                        "train_loss": 3.5477228090680883,
                        "val_acc": 0.6695043103448276,
                        "val_ce_original": 0.8603920916716257,
                        "val_ce_sample_weighted": 0.8757147040860407
                      },
                      "81-90": {
                        "gradient_l2": 23.0378436088562,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7089673913043477,
                        "train_loss": 3.0254128045049207,
                        "val_acc": 0.7089439655172414,
                        "val_ce_original": 0.7709826636314393,
                        "val_ce_sample_weighted": 0.788484419317081
                      },
                      "91-100": {
                        "gradient_l2": 21.57642345428467,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7134239130434782,
                        "train_loss": 2.9898027872217114,
                        "val_acc": 0.715301724137931,
                        "val_ce_original": 0.7624421034256617,
                        "val_ce_sample_weighted": 0.7793281910748316
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.39196014404297,
                      "learning_rate": 0.001,
                      "train_acc": 0.7084239130434783,
                      "train_loss": 2.9877626772584587,
                      "val_acc": 0.7327586206896551,
                      "val_ce_original": 0.7463801741600037,
                      "val_ce_sample_weighted": 0.7626149017235329
                    },
                    "selected_epoch": 99,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R1-BNCI2014001-seed2-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.569357776641844,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.49399456521739127,
                        "train_loss": 4.64420560063987,
                        "val_acc": 0.5345905172413794,
                        "val_ce_original": 1.1259239423274994,
                        "val_ce_sample_weighted": 1.133030562154178
                      },
                      "11-20": {
                        "gradient_l2": 19.928615188598634,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6046467391304348,
                        "train_loss": 3.913155108484729,
                        "val_acc": 0.6290948275862067,
                        "val_ce_original": 0.9458006731669109,
                        "val_ce_sample_weighted": 0.95732463577698
                      },
                      "21-30": {
                        "gradient_l2": 22.53986873626709,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6380434782608695,
                        "train_loss": 3.653040307143639,
                        "val_acc": 0.6591594827586207,
                        "val_ce_original": 0.8879423687855402,
                        "val_ce_sample_weighted": 0.9009072520609559
                      },
                      "81-90": {
                        "gradient_l2": 21.94297037124634,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7075815217391304,
                        "train_loss": 3.055259756384225,
                        "val_acc": 0.7150862068965517,
                        "val_ce_original": 0.7728143123785653,
                        "val_ce_sample_weighted": 0.7880495322161709
                      },
                      "91-100": {
                        "gradient_l2": 21.086614990234374,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.713913043478261,
                        "train_loss": 3.023610463841208,
                        "val_acc": 0.7169181034482759,
                        "val_ce_original": 0.7697335741917293,
                        "val_ce_sample_weighted": 0.7845247693102936
                      }
                    },
                    "selected": {
                      "gradient_l2": 22.368423461914062,
                      "learning_rate": 0.001,
                      "train_acc": 0.7057065217391304,
                      "train_loss": 3.0265390256355547,
                      "val_acc": 0.728448275862069,
                      "val_ce_original": 0.7661555647850037,
                      "val_ce_sample_weighted": 0.7822368011392397
                    },
                    "selected_epoch": 81,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-R1-BNCI2014001-seed2-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 18.2782639503479,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5046195652173913,
                        "train_loss": 4.593271754116848,
                        "val_acc": 0.5338362068965516,
                        "val_ce_original": 1.1231353970368703,
                        "val_ce_sample_weighted": 1.1229075298227111
                      },
                      "11-20": {
                        "gradient_l2": 19.832524585723878,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6175815217391303,
                        "train_loss": 3.8404146083470048,
                        "val_acc": 0.6404094827586206,
                        "val_ce_original": 0.9383062883218128,
                        "val_ce_sample_weighted": 0.9405222228888809
                      },
                      "21-30": {
                        "gradient_l2": 21.15035457611084,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6486413043478261,
                        "train_loss": 3.581580573114856,
                        "val_acc": 0.6587284482758621,
                        "val_ce_original": 0.8813678721586863,
                        "val_ce_sample_weighted": 0.8831475958741943
                      },
                      "81-90": {
                        "gradient_l2": 24.913660526275635,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7095108695652174,
                        "train_loss": 3.053050629023848,
                        "val_acc": 0.7010775862068966,
                        "val_ce_original": 0.8054761966069538,
                        "val_ce_sample_weighted": 0.8061679527677338
                      },
                      "91-100": {
                        "gradient_l2": 18.051415348052977,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.715461956521739,
                        "train_loss": 2.996063347109433,
                        "val_acc": 0.7072198275862068,
                        "val_ce_original": 0.7944951772689819,
                        "val_ce_sample_weighted": 0.7954239224565439
                      }
                    },
                    "selected": {
                      "gradient_l2": 22.096548080444336,
                      "learning_rate": 0.001,
                      "train_acc": 0.7184782608695652,
                      "train_loss": 2.9807429478086274,
                      "val_acc": 0.7165948275862069,
                      "val_ce_original": 0.7997117976347605,
                      "val_ce_sample_weighted": 0.8011097866913368
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  }
                }
              },
              "disposition": "NO_CONJUNCTION_PASSED",
              "fold_metrics": {
                "seed1-outer0": {
                  "C": {
                    "brier": 0.49730505667502783,
                    "confusion": [
                      [
                        88,
                        24,
                        26,
                        6
                      ],
                      [
                        35,
                        93,
                        14,
                        2
                      ],
                      [
                        5,
                        8,
                        108,
                        23
                      ],
                      [
                        7,
                        1,
                        57,
                        79
                      ]
                    ],
                    "correct": 368,
                    "counts": [
                      135,
                      126,
                      205,
                      110
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 64.01679201320836,
                    "minimum_count_errors": 61,
                    "nll": 0.9095420060490752,
                    "pairwise_auc": {
                      "0-1": 0.8168885030864198,
                      "0-2": 0.9524980709876543,
                      "0-3": 0.933545524691358,
                      "1-2": 0.9579475308641975,
                      "1-3": 0.9704378858024691,
                      "2-3": 0.7933063271604939
                    },
                    "recall_pct": {
                      "0": 61.111111111111114,
                      "1": 64.58333333333333,
                      "2": 75.0,
                      "3": 54.861111111111114
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.5069417844775418,
                    "confusion": [
                      [
                        90,
                        24,
                        22,
                        8
                      ],
                      [
                        35,
                        94,
                        12,
                        3
                      ],
                      [
                        9,
                        11,
                        102,
                        22
                      ],
                      [
                        6,
                        3,
                        55,
                        80
                      ]
                    ],
                    "correct": 366,
                    "counts": [
                      140,
                      132,
                      191,
                      113
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 63.66213886142687,
                    "minimum_count_errors": 47,
                    "nll": 0.925958802843803,
                    "pairwise_auc": {
                      "0-1": 0.7996720679012346,
                      "0-2": 0.9456500771604939,
                      "0-3": 0.9278549382716049,
                      "1-2": 0.9569347993827161,
                      "1-3": 0.9660976080246914,
                      "2-3": 0.7899787808641975
                    },
                    "recall_pct": {
                      "0": 62.5,
                      "1": 65.27777777777777,
                      "2": 70.83333333333333,
                      "3": 55.55555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.47350866335147374,
                    "confusion": [
                      [
                        110,
                        16,
                        15,
                        3
                      ],
                      [
                        42,
                        94,
                        7,
                        1
                      ],
                      [
                        11,
                        9,
                        100,
                        24
                      ],
                      [
                        16,
                        3,
                        50,
                        75
                      ]
                    ],
                    "correct": 379,
                    "counts": [
                      179,
                      122,
                      172,
                      103
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 65.70200775436501,
                    "minimum_count_errors": 63,
                    "nll": 0.8705205607832551,
                    "pairwise_auc": {
                      "0-1": 0.8777006172839507,
                      "0-2": 0.9574652777777778,
                      "0-3": 0.9418402777777778,
                      "1-2": 0.9581886574074074,
                      "1-3": 0.9714988425925926,
                      "2-3": 0.7970679012345679
                    },
                    "recall_pct": {
                      "0": 76.38888888888889,
                      "1": 65.27777777777777,
                      "2": 69.44444444444444,
                      "3": 52.083333333333336
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R1": {
                    "brier": 0.49892428987870957,
                    "confusion": [
                      [
                        79,
                        32,
                        23,
                        10
                      ],
                      [
                        28,
                        101,
                        13,
                        2
                      ],
                      [
                        6,
                        9,
                        103,
                        26
                      ],
                      [
                        9,
                        1,
                        47,
                        87
                      ]
                    ],
                    "correct": 370,
                    "counts": [
                      122,
                      143,
                      186,
                      125
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 64.22250719901412,
                    "minimum_count_errors": 42,
                    "nll": 0.9360287893600076,
                    "pairwise_auc": {
                      "0-1": 0.8012635030864198,
                      "0-2": 0.9458429783950617,
                      "0-3": 0.9255883487654321,
                      "1-2": 0.9479166666666666,
                      "1-3": 0.9722704475308642,
                      "2-3": 0.7928240740740741
                    },
                    "recall_pct": {
                      "0": 54.861111111111114,
                      "1": 70.13888888888889,
                      "2": 71.52777777777777,
                      "3": 60.416666666666664
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed1-outer1": {
                  "C": {
                    "brier": 0.6496030345371321,
                    "confusion": [
                      [
                        46,
                        28,
                        41,
                        29
                      ],
                      [
                        11,
                        71,
                        38,
                        24
                      ],
                      [
                        6,
                        20,
                        92,
                        26
                      ],
                      [
                        6,
                        44,
                        24,
                        70
                      ]
                    ],
                    "correct": 279,
                    "counts": [
                      69,
                      163,
                      195,
                      149
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 47.87635400642802,
                    "minimum_count_errors": 75,
                    "nll": 1.2160753398441713,
                    "pairwise_auc": {
                      "0-1": 0.7493730709876543,
                      "0-2": 0.7811053240740741,
                      "0-3": 0.7642746913580247,
                      "1-2": 0.8004918981481481,
                      "1-3": 0.7288290895061729,
                      "2-3": 0.8302951388888888
                    },
                    "recall_pct": {
                      "0": 31.944444444444443,
                      "1": 49.30555555555556,
                      "2": 63.888888888888886,
                      "3": 48.611111111111114
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.6439850240203966,
                    "confusion": [
                      [
                        41,
                        36,
                        41,
                        26
                      ],
                      [
                        10,
                        79,
                        35,
                        20
                      ],
                      [
                        8,
                        23,
                        92,
                        21
                      ],
                      [
                        8,
                        45,
                        23,
                        68
                      ]
                    ],
                    "correct": 280,
                    "counts": [
                      67,
                      183,
                      191,
                      135
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 47.71287372568796,
                    "minimum_count_errors": 86,
                    "nll": 1.2063945789715476,
                    "pairwise_auc": {
                      "0-1": 0.7544849537037037,
                      "0-2": 0.7829378858024691,
                      "0-3": 0.7687596450617284,
                      "1-2": 0.8063271604938271,
                      "1-3": 0.7321566358024691,
                      "2-3": 0.849633487654321
                    },
                    "recall_pct": {
                      "0": 28.47222222222222,
                      "1": 54.861111111111114,
                      "2": 63.888888888888886,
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
                    "brier": 0.663477387662852,
                    "confusion": [
                      [
                        38,
                        18,
                        51,
                        37
                      ],
                      [
                        12,
                        48,
                        41,
                        43
                      ],
                      [
                        11,
                        16,
                        86,
                        31
                      ],
                      [
                        21,
                        21,
                        17,
                        85
                      ]
                    ],
                    "correct": 257,
                    "counts": [
                      82,
                      103,
                      195,
                      196
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 43.30804461801201,
                    "minimum_count_errors": 103,
                    "nll": 1.2298131425901755,
                    "pairwise_auc": {
                      "0-1": 0.7589699074074074,
                      "0-2": 0.7405960648148148,
                      "0-3": 0.7241512345679012,
                      "1-2": 0.7873263888888888,
                      "1-3": 0.7278645833333334,
                      "2-3": 0.8468846450617284
                    },
                    "recall_pct": {
                      "0": 26.38888888888889,
                      "1": 33.333333333333336,
                      "2": 59.72222222222222,
                      "3": 59.02777777777778
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R1": {
                    "brier": 0.6434870596946918,
                    "confusion": [
                      [
                        55,
                        17,
                        40,
                        32
                      ],
                      [
                        21,
                        51,
                        42,
                        30
                      ],
                      [
                        9,
                        9,
                        100,
                        26
                      ],
                      [
                        13,
                        22,
                        26,
                        83
                      ]
                    ],
                    "correct": 289,
                    "counts": [
                      98,
                      99,
                      208,
                      171
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 49.23661215327881,
                    "minimum_count_errors": 91,
                    "nll": 1.1991245658462257,
                    "pairwise_auc": {
                      "0-1": 0.7566068672839507,
                      "0-2": 0.7850115740740741,
                      "0-3": 0.7885802469135802,
                      "1-2": 0.8068576388888888,
                      "1-3": 0.7250192901234568,
                      "2-3": 0.8290412808641975
                    },
                    "recall_pct": {
                      "0": 38.19444444444444,
                      "1": 35.416666666666664,
                      "2": 69.44444444444444,
                      "3": 57.638888888888886
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed1-outer2": {
                  "C": {
                    "brier": 0.3345460295118673,
                    "confusion": [
                      [
                        121,
                        4,
                        10,
                        9
                      ],
                      [
                        37,
                        77,
                        22,
                        8
                      ],
                      [
                        12,
                        2,
                        120,
                        10
                      ],
                      [
                        4,
                        4,
                        11,
                        125
                      ]
                    ],
                    "correct": 443,
                    "counts": [
                      174,
                      87,
                      163,
                      152
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 76.35066270560401,
                    "minimum_count_errors": 57,
                    "nll": 0.6342067324674798,
                    "pairwise_auc": {
                      "0-1": 0.9366319444444444,
                      "0-2": 0.9755979938271605,
                      "0-3": 0.9799382716049383,
                      "1-2": 0.9787326388888888,
                      "1-3": 0.9724633487654321,
                      "2-3": 0.972608024691358
                    },
                    "recall_pct": {
                      "0": 84.02777777777777,
                      "1": 53.47222222222222,
                      "2": 83.33333333333333,
                      "3": 86.80555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.33570318686658435,
                    "confusion": [
                      [
                        122,
                        4,
                        11,
                        7
                      ],
                      [
                        37,
                        74,
                        25,
                        8
                      ],
                      [
                        11,
                        2,
                        122,
                        9
                      ],
                      [
                        4,
                        4,
                        15,
                        121
                      ]
                    ],
                    "correct": 439,
                    "counts": [
                      174,
                      84,
                      173,
                      145
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 75.58761837611073,
                    "minimum_count_errors": 60,
                    "nll": 0.6362653266775795,
                    "pairwise_auc": {
                      "0-1": 0.9400559413580247,
                      "0-2": 0.9753086419753086,
                      "0-3": 0.978491512345679,
                      "1-2": 0.9793113425925926,
                      "1-3": 0.9753568672839507,
                      "2-3": 0.9728973765432098
                    },
                    "recall_pct": {
                      "0": 84.72222222222223,
                      "1": 51.388888888888886,
                      "2": 84.72222222222223,
                      "3": 84.02777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.3227835388072179,
                    "confusion": [
                      [
                        125,
                        7,
                        7,
                        5
                      ],
                      [
                        22,
                        108,
                        10,
                        4
                      ],
                      [
                        11,
                        7,
                        120,
                        6
                      ],
                      [
                        10,
                        5,
                        13,
                        116
                      ]
                    ],
                    "correct": 469,
                    "counts": [
                      168,
                      127,
                      150,
                      131
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 81.45732290025911,
                    "minimum_count_errors": 30,
                    "nll": 0.6229941380217223,
                    "pairwise_auc": {
                      "0-1": 0.9667245370370371,
                      "0-2": 0.9781057098765432,
                      "0-3": 0.9702449845679012,
                      "1-2": 0.9878954475308642,
                      "1-3": 0.9817708333333334,
                      "2-3": 0.9649402006172839
                    },
                    "recall_pct": {
                      "0": 86.80555555555556,
                      "1": 75.0,
                      "2": 83.33333333333333,
                      "3": 80.55555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R1": {
                    "brier": 0.3318267297370138,
                    "confusion": [
                      [
                        126,
                        5,
                        8,
                        5
                      ],
                      [
                        36,
                        85,
                        18,
                        5
                      ],
                      [
                        11,
                        2,
                        123,
                        8
                      ],
                      [
                        5,
                        7,
                        15,
                        117
                      ]
                    ],
                    "correct": 451,
                    "counts": [
                      178,
                      99,
                      164,
                      135
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 77.99020372847707,
                    "minimum_count_errors": 54,
                    "nll": 0.6321836033971162,
                    "pairwise_auc": {
                      "0-1": 0.9361496913580247,
                      "0-2": 0.9809992283950617,
                      "0-3": 0.9782503858024691,
                      "1-2": 0.9749228395061729,
                      "1-3": 0.9694251543209876,
                      "2-3": 0.9677372685185185
                    },
                    "recall_pct": {
                      "0": 87.5,
                      "1": 59.02777777777778,
                      "2": 85.41666666666667,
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
                "seed1-outer3": {
                  "C": {
                    "brier": 0.5974344867397269,
                    "confusion": [
                      [
                        66,
                        21,
                        55,
                        2
                      ],
                      [
                        18,
                        70,
                        51,
                        5
                      ],
                      [
                        16,
                        20,
                        100,
                        8
                      ],
                      [
                        12,
                        29,
                        43,
                        60
                      ]
                    ],
                    "correct": 296,
                    "counts": [
                      112,
                      140,
                      249,
                      75
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 51.6358451093907,
                    "minimum_count_errors": 105,
                    "nll": 1.0754752038758624,
                    "pairwise_auc": {
                      "0-1": 0.8491030092592593,
                      "0-2": 0.8134645061728395,
                      "0-3": 0.9305073302469136,
                      "1-2": 0.8227237654320988,
                      "1-3": 0.8678626543209876,
                      "2-3": 0.8582658179012346
                    },
                    "recall_pct": {
                      "0": 45.833333333333336,
                      "1": 48.611111111111114,
                      "2": 69.44444444444444,
                      "3": 41.666666666666664
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.6103118954988455,
                    "confusion": [
                      [
                        53,
                        35,
                        54,
                        2
                      ],
                      [
                        10,
                        82,
                        48,
                        4
                      ],
                      [
                        7,
                        25,
                        104,
                        8
                      ],
                      [
                        6,
                        38,
                        47,
                        53
                      ]
                    ],
                    "correct": 292,
                    "counts": [
                      76,
                      180,
                      253,
                      67
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 50.35725401508865,
                    "minimum_count_errors": 145,
                    "nll": 1.098403595071542,
                    "pairwise_auc": {
                      "0-1": 0.8392650462962963,
                      "0-2": 0.8167920524691358,
                      "0-3": 0.9318094135802469,
                      "1-2": 0.8255690586419753,
                      "1-3": 0.8578800154320988,
                      "2-3": 0.8639081790123457
                    },
                    "recall_pct": {
                      "0": 36.80555555555556,
                      "1": 56.94444444444444,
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
                  "P": {
                    "brier": 0.624744079002145,
                    "confusion": [
                      [
                        36,
                        18,
                        82,
                        8
                      ],
                      [
                        6,
                        74,
                        59,
                        5
                      ],
                      [
                        7,
                        7,
                        118,
                        12
                      ],
                      [
                        0,
                        22,
                        51,
                        71
                      ]
                    ],
                    "correct": 299,
                    "counts": [
                      49,
                      121,
                      310,
                      96
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 51.075950401732776,
                    "minimum_count_errors": 166,
                    "nll": 1.1282872683876657,
                    "pairwise_auc": {
                      "0-1": 0.8376253858024691,
                      "0-2": 0.7958622685185185,
                      "0-3": 0.9339795524691358,
                      "1-2": 0.8462094907407407,
                      "1-3": 0.9011381172839507,
                      "2-3": 0.8446180555555556
                    },
                    "recall_pct": {
                      "0": 25.0,
                      "1": 51.388888888888886,
                      "2": 81.94444444444444,
                      "3": 49.30555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R1": {
                    "brier": 0.6037371021188559,
                    "confusion": [
                      [
                        72,
                        23,
                        48,
                        1
                      ],
                      [
                        21,
                        74,
                        46,
                        3
                      ],
                      [
                        19,
                        20,
                        98,
                        7
                      ],
                      [
                        13,
                        28,
                        42,
                        61
                      ]
                    ],
                    "correct": 305,
                    "counts": [
                      125,
                      145,
                      234,
                      72
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 53.269001127676084,
                    "minimum_count_errors": 91,
                    "nll": 1.0880077416455483,
                    "pairwise_auc": {
                      "0-1": 0.8305362654320988,
                      "0-2": 0.8049286265432098,
                      "0-3": 0.9284818672839507,
                      "1-2": 0.8169849537037037,
                      "1-3": 0.8715277777777778,
                      "2-3": 0.8729745370370371
                    },
                    "recall_pct": {
                      "0": 50.0,
                      "1": 51.388888888888886,
                      "2": 68.05555555555556,
                      "3": 42.361111111111114
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed1-outer4": {
                  "C": {
                    "brier": 0.6234234963405809,
                    "confusion": [
                      [
                        130,
                        14,
                        0,
                        0
                      ],
                      [
                        9,
                        133,
                        1,
                        1
                      ],
                      [
                        49,
                        63,
                        31,
                        1
                      ],
                      [
                        56,
                        83,
                        1,
                        4
                      ]
                    ],
                    "correct": 298,
                    "counts": [
                      244,
                      293,
                      33,
                      6
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 42.060364104161444,
                    "minimum_count_errors": 249,
                    "nll": 1.2126781857759183,
                    "pairwise_auc": {
                      "0-1": 0.9557773919753086,
                      "0-2": 0.9338348765432098,
                      "0-3": 0.8564814814814815,
                      "1-2": 0.9166666666666666,
                      "1-3": 0.8104745370370371,
                      "2-3": 0.9035011574074074
                    },
                    "recall_pct": {
                      "0": 90.27777777777777,
                      "1": 92.36111111111111,
                      "2": 21.52777777777778,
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
                    "brier": 0.6188332410692791,
                    "confusion": [
                      [
                        127,
                        14,
                        2,
                        1
                      ],
                      [
                        9,
                        133,
                        1,
                        1
                      ],
                      [
                        49,
                        65,
                        29,
                        1
                      ],
                      [
                        50,
                        90,
                        1,
                        3
                      ]
                    ],
                    "correct": 292,
                    "counts": [
                      235,
                      302,
                      33,
                      6
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 40.857021711073536,
                    "minimum_count_errors": 249,
                    "nll": 1.2105366413446628,
                    "pairwise_auc": {
                      "0-1": 0.9630111882716049,
                      "0-2": 0.935522762345679,
                      "0-3": 0.8611111111111112,
                      "1-2": 0.9148823302469136,
                      "1-3": 0.802758487654321,
                      "2-3": 0.9041763117283951
                    },
                    "recall_pct": {
                      "0": 88.19444444444444,
                      "1": 92.36111111111111,
                      "2": 20.13888888888889,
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
                    "brier": 0.6586495124265591,
                    "confusion": [
                      [
                        134,
                        9,
                        1,
                        0
                      ],
                      [
                        31,
                        112,
                        0,
                        1
                      ],
                      [
                        80,
                        42,
                        22,
                        0
                      ],
                      [
                        101,
                        42,
                        0,
                        1
                      ]
                    ],
                    "correct": 269,
                    "counts": [
                      346,
                      205,
                      23,
                      2
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 36.64860676069146,
                    "minimum_count_errors": 263,
                    "nll": 1.258929245625646,
                    "pairwise_auc": {
                      "0-1": 0.9445408950617284,
                      "0-2": 0.9298804012345679,
                      "0-3": 0.8244116512345679,
                      "1-2": 0.9106385030864198,
                      "1-3": 0.8056520061728395,
                      "2-3": 0.9157503858024691
                    },
                    "recall_pct": {
                      "0": 93.05555555555556,
                      "1": 77.77777777777777,
                      "2": 15.277777777777779,
                      "3": 0.6944444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R1": {
                    "brier": 0.6220334798493088,
                    "confusion": [
                      [
                        126,
                        16,
                        0,
                        2
                      ],
                      [
                        8,
                        134,
                        0,
                        2
                      ],
                      [
                        48,
                        68,
                        26,
                        2
                      ],
                      [
                        46,
                        91,
                        0,
                        7
                      ]
                    ],
                    "correct": 293,
                    "counts": [
                      228,
                      309,
                      26,
                      13
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 41.602129033271915,
                    "minimum_count_errors": 249,
                    "nll": 1.1843091794609946,
                    "pairwise_auc": {
                      "0-1": 0.9565972222222222,
                      "0-2": 0.9465663580246914,
                      "0-3": 0.8481385030864198,
                      "1-2": 0.9151234567901234,
                      "1-3": 0.7959104938271605,
                      "2-3": 0.9125675154320988
                    },
                    "recall_pct": {
                      "0": 87.5,
                      "1": 93.05555555555556,
                      "2": 18.055555555555557,
                      "3": 4.861111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed1-outer5": {
                  "C": {
                    "brier": 0.7921209701488805,
                    "confusion": [
                      [
                        46,
                        9,
                        38,
                        51
                      ],
                      [
                        7,
                        30,
                        48,
                        59
                      ],
                      [
                        6,
                        5,
                        105,
                        28
                      ],
                      [
                        8,
                        2,
                        34,
                        100
                      ]
                    ],
                    "correct": 281,
                    "counts": [
                      67,
                      46,
                      225,
                      238
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 46.111858287779405,
                    "minimum_count_errors": 175,
                    "nll": 2.1132151849436607,
                    "pairwise_auc": {
                      "0-1": 0.8558545524691358,
                      "0-2": 0.8628472222222222,
                      "0-3": 0.8361786265432098,
                      "1-2": 0.8089313271604939,
                      "1-3": 0.7813946759259259,
                      "2-3": 0.8243634259259259
                    },
                    "recall_pct": {
                      "0": 31.944444444444443,
                      "1": 20.833333333333332,
                      "2": 72.91666666666667,
                      "3": 69.44444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.7826323276460377,
                    "confusion": [
                      [
                        45,
                        9,
                        39,
                        51
                      ],
                      [
                        7,
                        33,
                        45,
                        59
                      ],
                      [
                        7,
                        3,
                        105,
                        29
                      ],
                      [
                        8,
                        3,
                        27,
                        106
                      ]
                    ],
                    "correct": 289,
                    "counts": [
                      67,
                      48,
                      216,
                      245
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 47.46526910557714,
                    "minimum_count_errors": 173,
                    "nll": 2.112667693378496,
                    "pairwise_auc": {
                      "0-1": 0.8497781635802469,
                      "0-2": 0.8619309413580247,
                      "0-3": 0.8364679783950617,
                      "1-2": 0.8059413580246914,
                      "1-3": 0.7853009259259259,
                      "2-3": 0.8255208333333334
                    },
                    "recall_pct": {
                      "0": 31.25,
                      "1": 22.916666666666668,
                      "2": 72.91666666666667,
                      "3": 73.61111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.820510537369694,
                    "confusion": [
                      [
                        24,
                        7,
                        40,
                        73
                      ],
                      [
                        4,
                        29,
                        42,
                        69
                      ],
                      [
                        3,
                        2,
                        95,
                        44
                      ],
                      [
                        4,
                        3,
                        26,
                        111
                      ]
                    ],
                    "correct": 259,
                    "counts": [
                      35,
                      41,
                      203,
                      297
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 40.815543272884845,
                    "minimum_count_errors": 212,
                    "nll": 2.0141550961264887,
                    "pairwise_auc": {
                      "0-1": 0.8780864197530864,
                      "0-2": 0.9025848765432098,
                      "0-3": 0.8427372685185185,
                      "1-2": 0.8655478395061729,
                      "1-3": 0.8188657407407407,
                      "2-3": 0.8095100308641975
                    },
                    "recall_pct": {
                      "0": 16.666666666666668,
                      "1": 20.13888888888889,
                      "2": 65.97222222222223,
                      "3": 77.08333333333333
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R1": {
                    "brier": 0.8004868415010136,
                    "confusion": [
                      [
                        35,
                        11,
                        37,
                        61
                      ],
                      [
                        9,
                        33,
                        41,
                        61
                      ],
                      [
                        4,
                        8,
                        91,
                        41
                      ],
                      [
                        8,
                        5,
                        26,
                        105
                      ]
                    ],
                    "correct": 264,
                    "counts": [
                      56,
                      57,
                      195,
                      268
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 43.12350257903711,
                    "minimum_count_errors": 175,
                    "nll": 1.922338778455577,
                    "pairwise_auc": {
                      "0-1": 0.8693094135802469,
                      "0-2": 0.8573495370370371,
                      "0-3": 0.8296682098765432,
                      "1-2": 0.8086902006172839,
                      "1-3": 0.7961033950617284,
                      "2-3": 0.8153452932098766
                    },
                    "recall_pct": {
                      "0": 24.305555555555557,
                      "1": 22.916666666666668,
                      "2": 63.19444444444444,
                      "3": 72.91666666666667
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed1-outer6": {
                  "C": {
                    "brier": 0.43516612716117703,
                    "confusion": [
                      [
                        116,
                        14,
                        8,
                        6
                      ],
                      [
                        15,
                        112,
                        4,
                        13
                      ],
                      [
                        36,
                        24,
                        77,
                        7
                      ],
                      [
                        18,
                        29,
                        3,
                        94
                      ]
                    ],
                    "correct": 399,
                    "counts": [
                      185,
                      179,
                      92,
                      120
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 69.08323025668079,
                    "minimum_count_errors": 76,
                    "nll": 0.818173380932595,
                    "pairwise_auc": {
                      "0-1": 0.9468074845679012,
                      "0-2": 0.90625,
                      "0-3": 0.9410204475308642,
                      "1-2": 0.9541377314814815,
                      "1-3": 0.9112654320987654,
                      "2-3": 0.951147762345679
                    },
                    "recall_pct": {
                      "0": 80.55555555555556,
                      "1": 77.77777777777777,
                      "2": 53.47222222222222,
                      "3": 65.27777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.4402313958069435,
                    "confusion": [
                      [
                        115,
                        12,
                        10,
                        7
                      ],
                      [
                        13,
                        104,
                        5,
                        22
                      ],
                      [
                        33,
                        20,
                        83,
                        8
                      ],
                      [
                        20,
                        23,
                        5,
                        96
                      ]
                    ],
                    "correct": 398,
                    "counts": [
                      181,
                      159,
                      103,
                      133
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 68.9841631527189,
                    "minimum_count_errors": 52,
                    "nll": 0.8236382689421687,
                    "pairwise_auc": {
                      "0-1": 0.941454475308642,
                      "0-2": 0.8874903549382716,
                      "0-3": 0.9349922839506173,
                      "1-2": 0.9325810185185185,
                      "1-3": 0.8941936728395061,
                      "2-3": 0.9585262345679012
                    },
                    "recall_pct": {
                      "0": 79.86111111111111,
                      "1": 72.22222222222223,
                      "2": 57.638888888888886,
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
                    "brier": 0.4986261641982394,
                    "confusion": [
                      [
                        121,
                        13,
                        7,
                        3
                      ],
                      [
                        15,
                        122,
                        2,
                        5
                      ],
                      [
                        51,
                        27,
                        65,
                        1
                      ],
                      [
                        46,
                        40,
                        4,
                        54
                      ]
                    ],
                    "correct": 362,
                    "counts": [
                      233,
                      202,
                      78,
                      63
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 61.3609210620676,
                    "minimum_count_errors": 147,
                    "nll": 0.9250323846980523,
                    "pairwise_auc": {
                      "0-1": 0.9578510802469136,
                      "0-2": 0.8757716049382716,
                      "0-3": 0.9160879629629629,
                      "1-2": 0.927710262345679,
                      "1-3": 0.9303626543209876,
                      "2-3": 0.9475308641975309
                    },
                    "recall_pct": {
                      "0": 84.02777777777777,
                      "1": 84.72222222222223,
                      "2": 45.138888888888886,
                      "3": 37.5
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R1": {
                    "brier": 0.4457219989604913,
                    "confusion": [
                      [
                        120,
                        7,
                        10,
                        7
                      ],
                      [
                        26,
                        92,
                        4,
                        22
                      ],
                      [
                        37,
                        15,
                        85,
                        7
                      ],
                      [
                        25,
                        16,
                        5,
                        98
                      ]
                    ],
                    "correct": 395,
                    "counts": [
                      208,
                      130,
                      104,
                      134
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 68.59677176810685,
                    "minimum_count_errors": 64,
                    "nll": 0.840690337552204,
                    "pairwise_auc": {
                      "0-1": 0.9347029320987654,
                      "0-2": 0.8937114197530864,
                      "0-3": 0.9315682870370371,
                      "1-2": 0.9267939814814815,
                      "1-3": 0.8807388117283951,
                      "2-3": 0.9599247685185185
                    },
                    "recall_pct": {
                      "0": 83.33333333333333,
                      "1": 63.888888888888886,
                      "2": 59.02777777777778,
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
                "seed1-outer7": {
                  "C": {
                    "brier": 0.4075291836782272,
                    "confusion": [
                      [
                        84,
                        11,
                        18,
                        31
                      ],
                      [
                        1,
                        122,
                        6,
                        15
                      ],
                      [
                        6,
                        40,
                        69,
                        29
                      ],
                      [
                        1,
                        10,
                        11,
                        122
                      ]
                    ],
                    "correct": 397,
                    "counts": [
                      92,
                      183,
                      104,
                      197
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 68.25089779269007,
                    "minimum_count_errors": 92,
                    "nll": 0.7590503867390315,
                    "pairwise_auc": {
                      "0-1": 0.9821566358024691,
                      "0-2": 0.9271797839506173,
                      "0-3": 0.9780092592592593,
                      "1-2": 0.9446855709876543,
                      "1-3": 0.9626253858024691,
                      "2-3": 0.917920524691358
                    },
                    "recall_pct": {
                      "0": 58.333333333333336,
                      "1": 84.72222222222223,
                      "2": 47.916666666666664,
                      "3": 84.72222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.4197845992028537,
                    "confusion": [
                      [
                        83,
                        12,
                        19,
                        30
                      ],
                      [
                        1,
                        120,
                        5,
                        18
                      ],
                      [
                        7,
                        38,
                        67,
                        32
                      ],
                      [
                        1,
                        10,
                        11,
                        122
                      ]
                    ],
                    "correct": 392,
                    "counts": [
                      92,
                      180,
                      102,
                      202
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 67.35120826356038,
                    "minimum_count_errors": 94,
                    "nll": 0.780125616694224,
                    "pairwise_auc": {
                      "0-1": 0.9827353395061729,
                      "0-2": 0.9221161265432098,
                      "0-3": 0.978491512345679,
                      "1-2": 0.9419849537037037,
                      "1-3": 0.9599247685185185,
                      "2-3": 0.9073591820987654
                    },
                    "recall_pct": {
                      "0": 57.638888888888886,
                      "1": 83.33333333333333,
                      "2": 46.52777777777778,
                      "3": 84.72222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.35693226242394416,
                    "confusion": [
                      [
                        111,
                        10,
                        6,
                        17
                      ],
                      [
                        2,
                        129,
                        2,
                        11
                      ],
                      [
                        8,
                        44,
                        69,
                        23
                      ],
                      [
                        0,
                        13,
                        7,
                        124
                      ]
                    ],
                    "correct": 433,
                    "counts": [
                      121,
                      196,
                      84,
                      175
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 74.48130008619363,
                    "minimum_count_errors": 83,
                    "nll": 0.6711208360692947,
                    "pairwise_auc": {
                      "0-1": 0.9841338734567902,
                      "0-2": 0.9438175154320988,
                      "0-3": 0.9735725308641975,
                      "1-2": 0.9431423611111112,
                      "1-3": 0.9613233024691358,
                      "2-3": 0.9417438271604939
                    },
                    "recall_pct": {
                      "0": 77.08333333333333,
                      "1": 89.58333333333333,
                      "2": 47.916666666666664,
                      "3": 86.11111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R1": {
                    "brier": 0.39860259059237935,
                    "confusion": [
                      [
                        87,
                        12,
                        20,
                        25
                      ],
                      [
                        1,
                        116,
                        7,
                        20
                      ],
                      [
                        4,
                        33,
                        82,
                        25
                      ],
                      [
                        0,
                        10,
                        14,
                        120
                      ]
                    ],
                    "correct": 405,
                    "counts": [
                      92,
                      171,
                      123,
                      190
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 70.16477890226204,
                    "minimum_count_errors": 73,
                    "nll": 0.748978706195596,
                    "pairwise_auc": {
                      "0-1": 0.9771412037037037,
                      "0-2": 0.9287229938271605,
                      "0-3": 0.9723186728395061,
                      "1-2": 0.9310860339506173,
                      "1-3": 0.9556327160493827,
                      "2-3": 0.9200424382716049
                    },
                    "recall_pct": {
                      "0": 60.416666666666664,
                      "1": 80.55555555555556,
                      "2": 56.94444444444444,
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
                "seed1-outer8": {
                  "C": {
                    "brier": 0.5233840682808917,
                    "confusion": [
                      [
                        85,
                        49,
                        9,
                        1
                      ],
                      [
                        2,
                        87,
                        41,
                        14
                      ],
                      [
                        12,
                        25,
                        85,
                        22
                      ],
                      [
                        2,
                        3,
                        26,
                        113
                      ]
                    ],
                    "correct": 370,
                    "counts": [
                      101,
                      164,
                      161,
                      150
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 64.62242870322495,
                    "minimum_count_errors": 43,
                    "nll": 1.1436691445339138,
                    "pairwise_auc": {
                      "0-1": 0.9032118055555556,
                      "0-2": 0.9526909722222222,
                      "0-3": 0.9958043981481481,
                      "1-2": 0.8197820216049383,
                      "1-3": 0.945360725308642,
                      "2-3": 0.8932291666666666
                    },
                    "recall_pct": {
                      "0": 59.02777777777778,
                      "1": 60.416666666666664,
                      "2": 59.02777777777778,
                      "3": 78.47222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.5360011785357783,
                    "confusion": [
                      [
                        80,
                        55,
                        8,
                        1
                      ],
                      [
                        2,
                        88,
                        38,
                        16
                      ],
                      [
                        11,
                        24,
                        85,
                        24
                      ],
                      [
                        2,
                        3,
                        26,
                        113
                      ]
                    ],
                    "correct": 366,
                    "counts": [
                      95,
                      170,
                      157,
                      154
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 63.82847339967116,
                    "minimum_count_errors": 49,
                    "nll": 1.1687705104976516,
                    "pairwise_auc": {
                      "0-1": 0.9091435185185185,
                      "0-2": 0.9515817901234568,
                      "0-3": 0.9956114969135802,
                      "1-2": 0.8182870370370371,
                      "1-3": 0.9462770061728395,
                      "2-3": 0.8822820216049383
                    },
                    "recall_pct": {
                      "0": 55.55555555555556,
                      "1": 61.111111111111114,
                      "2": 59.02777777777778,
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
                    "brier": 0.4673269156138881,
                    "confusion": [
                      [
                        97,
                        41,
                        5,
                        1
                      ],
                      [
                        3,
                        92,
                        33,
                        16
                      ],
                      [
                        9,
                        25,
                        84,
                        26
                      ],
                      [
                        4,
                        2,
                        13,
                        125
                      ]
                    ],
                    "correct": 398,
                    "counts": [
                      113,
                      160,
                      135,
                      168
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 69.0889890010192,
                    "minimum_count_errors": 40,
                    "nll": 1.01752782746132,
                    "pairwise_auc": {
                      "0-1": 0.917920524691358,
                      "0-2": 0.9633969907407407,
                      "0-3": 0.9948398919753086,
                      "1-2": 0.8482831790123457,
                      "1-3": 0.9525462962962963,
                      "2-3": 0.9201871141975309
                    },
                    "recall_pct": {
                      "0": 67.36111111111111,
                      "1": 63.888888888888886,
                      "2": 58.333333333333336,
                      "3": 86.80555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R1": {
                    "brier": 0.5978652566074101,
                    "confusion": [
                      [
                        72,
                        63,
                        7,
                        2
                      ],
                      [
                        1,
                        90,
                        30,
                        23
                      ],
                      [
                        10,
                        33,
                        59,
                        42
                      ],
                      [
                        2,
                        6,
                        20,
                        116
                      ]
                    ],
                    "correct": 337,
                    "counts": [
                      85,
                      192,
                      116,
                      183
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 58.196538064582214,
                    "minimum_count_errors": 87,
                    "nll": 1.2219402239401809,
                    "pairwise_auc": {
                      "0-1": 0.9106867283950617,
                      "0-2": 0.9465663580246914,
                      "0-3": 0.9966724537037037,
                      "1-2": 0.7937403549382716,
                      "1-3": 0.9386574074074074,
                      "2-3": 0.8479456018518519
                    },
                    "recall_pct": {
                      "0": 50.0,
                      "1": 62.5,
                      "2": 40.97222222222222,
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
                "seed2-outer0": {
                  "C": {
                    "brier": 0.5069483783382835,
                    "confusion": [
                      [
                        100,
                        9,
                        24,
                        11
                      ],
                      [
                        47,
                        73,
                        15,
                        9
                      ],
                      [
                        9,
                        6,
                        105,
                        24
                      ],
                      [
                        16,
                        1,
                        49,
                        78
                      ]
                    ],
                    "correct": 356,
                    "counts": [
                      172,
                      89,
                      193,
                      122
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 61.72831001180386,
                    "minimum_count_errors": 77,
                    "nll": 0.9114299052408489,
                    "pairwise_auc": {
                      "0-1": 0.8423514660493827,
                      "0-2": 0.9504243827160493,
                      "0-3": 0.9264564043209876,
                      "1-2": 0.9575135030864198,
                      "1-3": 0.9762249228395061,
                      "2-3": 0.7845293209876543
                    },
                    "recall_pct": {
                      "0": 69.44444444444444,
                      "1": 50.69444444444444,
                      "2": 72.91666666666667,
                      "3": 54.166666666666664
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.507366919113111,
                    "confusion": [
                      [
                        104,
                        14,
                        19,
                        7
                      ],
                      [
                        49,
                        76,
                        13,
                        6
                      ],
                      [
                        10,
                        9,
                        102,
                        23
                      ],
                      [
                        22,
                        2,
                        48,
                        72
                      ]
                    ],
                    "correct": 354,
                    "counts": [
                      185,
                      101,
                      182,
                      108
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 61.245561271108095,
                    "minimum_count_errors": 79,
                    "nll": 0.91278341917992,
                    "pairwise_auc": {
                      "0-1": 0.8390721450617284,
                      "0-2": 0.9504243827160493,
                      "0-3": 0.9220196759259259,
                      "1-2": 0.9509548611111112,
                      "1-3": 0.9736689814814815,
                      "2-3": 0.7841917438271605
                    },
                    "recall_pct": {
                      "0": 72.22222222222223,
                      "1": 52.77777777777778,
                      "2": 70.83333333333333,
                      "3": 50.0
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.4868174249944945,
                    "confusion": [
                      [
                        108,
                        18,
                        16,
                        2
                      ],
                      [
                        32,
                        104,
                        6,
                        2
                      ],
                      [
                        6,
                        12,
                        105,
                        21
                      ],
                      [
                        20,
                        5,
                        57,
                        62
                      ]
                    ],
                    "correct": 379,
                    "counts": [
                      166,
                      139,
                      184,
                      87
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 65.21992412348563,
                    "minimum_count_errors": 62,
                    "nll": 0.8955573726907229,
                    "pairwise_auc": {
                      "0-1": 0.9024884259259259,
                      "0-2": 0.9558738425925926,
                      "0-3": 0.9385609567901234,
                      "1-2": 0.9535108024691358,
                      "1-3": 0.9722704475308642,
                      "2-3": 0.7797067901234568
                    },
                    "recall_pct": {
                      "0": 75.0,
                      "1": 72.22222222222223,
                      "2": 72.91666666666667,
                      "3": 43.05555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R1": {
                    "brier": 0.5121868228157455,
                    "confusion": [
                      [
                        97,
                        15,
                        24,
                        8
                      ],
                      [
                        51,
                        72,
                        17,
                        4
                      ],
                      [
                        11,
                        4,
                        105,
                        24
                      ],
                      [
                        18,
                        2,
                        47,
                        77
                      ]
                    ],
                    "correct": 351,
                    "counts": [
                      177,
                      93,
                      193,
                      113
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 60.8580874475528,
                    "minimum_count_errors": 82,
                    "nll": 0.9240502277671409,
                    "pairwise_auc": {
                      "0-1": 0.8268711419753086,
                      "0-2": 0.9369695216049383,
                      "0-3": 0.9285783179012346,
                      "1-2": 0.9577546296296297,
                      "1-3": 0.9673996913580247,
                      "2-3": 0.7862172067901234
                    },
                    "recall_pct": {
                      "0": 67.36111111111111,
                      "1": 50.0,
                      "2": 72.91666666666667,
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
                "seed2-outer1": {
                  "C": {
                    "brier": 0.7065898352288583,
                    "confusion": [
                      [
                        22,
                        19,
                        70,
                        33
                      ],
                      [
                        7,
                        50,
                        60,
                        27
                      ],
                      [
                        4,
                        10,
                        110,
                        20
                      ],
                      [
                        6,
                        30,
                        35,
                        73
                      ]
                    ],
                    "correct": 255,
                    "counts": [
                      39,
                      109,
                      275,
                      153
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 41.30840582299015,
                    "minimum_count_errors": 140,
                    "nll": 1.3517942840972899,
                    "pairwise_auc": {
                      "0-1": 0.7195216049382716,
                      "0-2": 0.7562692901234568,
                      "0-3": 0.7486014660493827,
                      "1-2": 0.7541956018518519,
                      "1-3": 0.6949266975308642,
                      "2-3": 0.8370949074074074
                    },
                    "recall_pct": {
                      "0": 15.277777777777779,
                      "1": 34.72222222222222,
                      "2": 76.38888888888889,
                      "3": 50.69444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.6673294987171212,
                    "confusion": [
                      [
                        43,
                        17,
                        46,
                        38
                      ],
                      [
                        18,
                        54,
                        44,
                        28
                      ],
                      [
                        12,
                        18,
                        87,
                        27
                      ],
                      [
                        16,
                        29,
                        23,
                        76
                      ]
                    ],
                    "correct": 260,
                    "counts": [
                      89,
                      118,
                      200,
                      169
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 44.31873523969069,
                    "minimum_count_errors": 81,
                    "nll": 1.2497669596789098,
                    "pairwise_auc": {
                      "0-1": 0.7428626543209876,
                      "0-2": 0.7472511574074074,
                      "0-3": 0.7493730709876543,
                      "1-2": 0.7719425154320988,
                      "1-3": 0.7039930555555556,
                      "2-3": 0.8152006172839507
                    },
                    "recall_pct": {
                      "0": 29.86111111111111,
                      "1": 37.5,
                      "2": 60.416666666666664,
                      "3": 52.77777777777778
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.6942451460714795,
                    "confusion": [
                      [
                        19,
                        25,
                        61,
                        39
                      ],
                      [
                        3,
                        46,
                        44,
                        51
                      ],
                      [
                        3,
                        15,
                        93,
                        33
                      ],
                      [
                        9,
                        30,
                        21,
                        84
                      ]
                    ],
                    "correct": 242,
                    "counts": [
                      34,
                      116,
                      219,
                      207
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 38.95896181902311,
                    "minimum_count_errors": 138,
                    "nll": 1.3054314402014144,
                    "pairwise_auc": {
                      "0-1": 0.7503858024691358,
                      "0-2": 0.7242959104938271,
                      "0-3": 0.6854745370370371,
                      "1-2": 0.7908468364197531,
                      "1-3": 0.6986400462962963,
                      "2-3": 0.8369984567901234
                    },
                    "recall_pct": {
                      "0": 13.194444444444445,
                      "1": 31.944444444444443,
                      "2": 64.58333333333333,
                      "3": 58.333333333333336
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R1": {
                    "brier": 0.6695088524194703,
                    "confusion": [
                      [
                        36,
                        18,
                        57,
                        33
                      ],
                      [
                        14,
                        41,
                        50,
                        39
                      ],
                      [
                        9,
                        11,
                        101,
                        23
                      ],
                      [
                        7,
                        30,
                        25,
                        82
                      ]
                    ],
                    "correct": 260,
                    "counts": [
                      66,
                      100,
                      233,
                      177
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 43.14087904966378,
                    "minimum_count_errors": 122,
                    "nll": 1.255823310597643,
                    "pairwise_auc": {
                      "0-1": 0.7437307098765432,
                      "0-2": 0.7562210648148148,
                      "0-3": 0.7731481481481481,
                      "1-2": 0.7803819444444444,
                      "1-3": 0.7110339506172839,
                      "2-3": 0.8482349537037037
                    },
                    "recall_pct": {
                      "0": 25.0,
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
                  }
                },
                "seed2-outer2": {
                  "C": {
                    "brier": 0.32825386101407555,
                    "confusion": [
                      [
                        124,
                        5,
                        6,
                        9
                      ],
                      [
                        25,
                        93,
                        22,
                        4
                      ],
                      [
                        13,
                        3,
                        120,
                        8
                      ],
                      [
                        4,
                        8,
                        11,
                        121
                      ]
                    ],
                    "correct": 458,
                    "counts": [
                      166,
                      109,
                      159,
                      142
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 79.33527299218215,
                    "minimum_count_errors": 37,
                    "nll": 0.6326936262929538,
                    "pairwise_auc": {
                      "0-1": 0.9364872685185185,
                      "0-2": 0.9733796296296297,
                      "0-3": 0.9747781635802469,
                      "1-2": 0.9697627314814815,
                      "1-3": 0.970679012345679,
                      "2-3": 0.968798225308642
                    },
                    "recall_pct": {
                      "0": 86.11111111111111,
                      "1": 64.58333333333333,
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
                  "M4": {
                    "brier": 0.3341402581153695,
                    "confusion": [
                      [
                        130,
                        4,
                        4,
                        6
                      ],
                      [
                        34,
                        83,
                        20,
                        7
                      ],
                      [
                        17,
                        3,
                        118,
                        6
                      ],
                      [
                        6,
                        6,
                        11,
                        121
                      ]
                    ],
                    "correct": 452,
                    "counts": [
                      187,
                      96,
                      153,
                      140
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 78.09726566904452,
                    "minimum_count_errors": 52,
                    "nll": 0.6351072406250301,
                    "pairwise_auc": {
                      "0-1": 0.9430459104938271,
                      "0-2": 0.9789255401234568,
                      "0-3": 0.9791666666666666,
                      "1-2": 0.9733314043209876,
                      "1-3": 0.9744405864197531,
                      "2-3": 0.9717881944444444
                    },
                    "recall_pct": {
                      "0": 90.27777777777777,
                      "1": 57.638888888888886,
                      "2": 81.94444444444444,
                      "3": 84.02777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.3215170315786759,
                    "confusion": [
                      [
                        104,
                        6,
                        26,
                        8
                      ],
                      [
                        19,
                        91,
                        21,
                        13
                      ],
                      [
                        6,
                        1,
                        131,
                        6
                      ],
                      [
                        5,
                        2,
                        16,
                        121
                      ]
                    ],
                    "correct": 447,
                    "counts": [
                      134,
                      100,
                      194,
                      148
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 77.45045326187343,
                    "minimum_count_errors": 54,
                    "nll": 0.6072296254542285,
                    "pairwise_auc": {
                      "0-1": 0.97265625,
                      "0-2": 0.9722222222222222,
                      "0-3": 0.9739101080246914,
                      "1-2": 0.9904996141975309,
                      "1-3": 0.9817226080246914,
                      "2-3": 0.9731867283950617
                    },
                    "recall_pct": {
                      "0": 72.22222222222223,
                      "1": 63.19444444444444,
                      "2": 90.97222222222223,
                      "3": 84.02777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R1": {
                    "brier": 0.34702276209557836,
                    "confusion": [
                      [
                        123,
                        4,
                        6,
                        11
                      ],
                      [
                        37,
                        84,
                        16,
                        7
                      ],
                      [
                        14,
                        3,
                        117,
                        10
                      ],
                      [
                        7,
                        6,
                        12,
                        119
                      ]
                    ],
                    "correct": 443,
                    "counts": [
                      181,
                      97,
                      151,
                      147
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 76.62770668495837,
                    "minimum_count_errors": 47,
                    "nll": 0.6535254454075528,
                    "pairwise_auc": {
                      "0-1": 0.9406828703703703,
                      "0-2": 0.9764660493827161,
                      "0-3": 0.9692322530864198,
                      "1-2": 0.9814814814814815,
                      "1-3": 0.9618055555555556,
                      "2-3": 0.9650848765432098
                    },
                    "recall_pct": {
                      "0": 85.41666666666667,
                      "1": 58.333333333333336,
                      "2": 81.25,
                      "3": 82.63888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed2-outer3": {
                  "C": {
                    "brier": 0.6086317780262251,
                    "confusion": [
                      [
                        72,
                        39,
                        32,
                        1
                      ],
                      [
                        15,
                        102,
                        26,
                        1
                      ],
                      [
                        15,
                        37,
                        85,
                        7
                      ],
                      [
                        9,
                        65,
                        29,
                        41
                      ]
                    ],
                    "correct": 300,
                    "counts": [
                      111,
                      243,
                      172,
                      50
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 51.31231903035288,
                    "minimum_count_errors": 127,
                    "nll": 1.107285478364397,
                    "pairwise_auc": {
                      "0-1": 0.8422550154320988,
                      "0-2": 0.8250868055555556,
                      "0-3": 0.9299286265432098,
                      "1-2": 0.8268229166666666,
                      "1-3": 0.8722993827160493,
                      "2-3": 0.8676215277777778
                    },
                    "recall_pct": {
                      "0": 50.0,
                      "1": 70.83333333333333,
                      "2": 59.02777777777778,
                      "3": 28.47222222222222
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.6174273749465722,
                    "confusion": [
                      [
                        64,
                        38,
                        41,
                        1
                      ],
                      [
                        12,
                        97,
                        34,
                        1
                      ],
                      [
                        15,
                        33,
                        89,
                        7
                      ],
                      [
                        10,
                        57,
                        34,
                        43
                      ]
                    ],
                    "correct": 293,
                    "counts": [
                      101,
                      225,
                      198,
                      52
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 50.18593958764508,
                    "minimum_count_errors": 135,
                    "nll": 1.1256003519238769,
                    "pairwise_auc": {
                      "0-1": 0.837866512345679,
                      "0-2": 0.8256655092592593,
                      "0-3": 0.9210069444444444,
                      "1-2": 0.8184799382716049,
                      "1-3": 0.8709008487654321,
                      "2-3": 0.8662229938271605
                    },
                    "recall_pct": {
                      "0": 44.44444444444444,
                      "1": 67.36111111111111,
                      "2": 61.80555555555556,
                      "3": 29.86111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.6215072307134275,
                    "confusion": [
                      [
                        43,
                        30,
                        66,
                        5
                      ],
                      [
                        8,
                        95,
                        39,
                        2
                      ],
                      [
                        11,
                        21,
                        101,
                        11
                      ],
                      [
                        6,
                        40,
                        49,
                        49
                      ]
                    ],
                    "correct": 288,
                    "counts": [
                      68,
                      186,
                      255,
                      67
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 48.80346483949462,
                    "minimum_count_errors": 153,
                    "nll": 1.123110162159958,
                    "pairwise_auc": {
                      "0-1": 0.8626543209876543,
                      "0-2": 0.7723765432098766,
                      "0-3": 0.9165702160493827,
                      "1-2": 0.8329957561728395,
                      "1-3": 0.8890817901234568,
                      "2-3": 0.8353587962962963
                    },
                    "recall_pct": {
                      "0": 29.86111111111111,
                      "1": 65.97222222222223,
                      "2": 70.13888888888889,
                      "3": 34.02777777777778
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R1": {
                    "brier": 0.6142907742600785,
                    "confusion": [
                      [
                        70,
                        28,
                        46,
                        0
                      ],
                      [
                        17,
                        85,
                        39,
                        3
                      ],
                      [
                        21,
                        22,
                        94,
                        7
                      ],
                      [
                        10,
                        43,
                        39,
                        52
                      ]
                    ],
                    "correct": 301,
                    "counts": [
                      118,
                      178,
                      218,
                      62
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 52.16232102759497,
                    "minimum_count_errors": 108,
                    "nll": 1.1136218645155387,
                    "pairwise_auc": {
                      "0-1": 0.8212770061728395,
                      "0-2": 0.7932581018518519,
                      "0-3": 0.9290123456790124,
                      "1-2": 0.8162615740740741,
                      "1-3": 0.8545524691358025,
                      "2-3": 0.8579764660493827
                    },
                    "recall_pct": {
                      "0": 48.611111111111114,
                      "1": 59.02777777777778,
                      "2": 65.27777777777777,
                      "3": 36.111111111111114
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed2-outer4": {
                  "C": {
                    "brier": 0.6657696545415871,
                    "confusion": [
                      [
                        137,
                        6,
                        0,
                        1
                      ],
                      [
                        33,
                        108,
                        1,
                        2
                      ],
                      [
                        82,
                        39,
                        22,
                        1
                      ],
                      [
                        87,
                        55,
                        0,
                        2
                      ]
                    ],
                    "correct": 269,
                    "counts": [
                      339,
                      208,
                      23,
                      6
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 36.776596721858375,
                    "minimum_count_errors": 259,
                    "nll": 1.2857901542457952,
                    "pairwise_auc": {
                      "0-1": 0.9529320987654321,
                      "0-2": 0.9385609567901234,
                      "0-3": 0.8396026234567902,
                      "1-2": 0.9117476851851852,
                      "1-3": 0.7971161265432098,
                      "2-3": 0.90234375
                    },
                    "recall_pct": {
                      "0": 95.13888888888889,
                      "1": 75.0,
                      "2": 15.277777777777779,
                      "3": 1.3888888888888888
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.6837569439287908,
                    "confusion": [
                      [
                        137,
                        7,
                        0,
                        0
                      ],
                      [
                        42,
                        102,
                        0,
                        0
                      ],
                      [
                        94,
                        37,
                        12,
                        1
                      ],
                      [
                        98,
                        43,
                        0,
                        3
                      ]
                    ],
                    "correct": 254,
                    "counts": [
                      371,
                      189,
                      12,
                      4
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 33.475953548769084,
                    "minimum_count_errors": 272,
                    "nll": 1.3092973269619377,
                    "pairwise_auc": {
                      "0-1": 0.9462287808641975,
                      "0-2": 0.9410686728395061,
                      "0-3": 0.8454861111111112,
                      "1-2": 0.9132426697530864,
                      "1-3": 0.8225308641975309,
                      "2-3": 0.8987268518518519
                    },
                    "recall_pct": {
                      "0": 95.13888888888889,
                      "1": 70.83333333333333,
                      "2": 8.333333333333334,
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
                    "brier": 0.720311960668294,
                    "confusion": [
                      [
                        141,
                        3,
                        0,
                        0
                      ],
                      [
                        52,
                        92,
                        0,
                        0
                      ],
                      [
                        111,
                        23,
                        10,
                        0
                      ],
                      [
                        127,
                        17,
                        0,
                        0
                      ]
                    ],
                    "correct": 243,
                    "counts": [
                      431,
                      135,
                      10,
                      0
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 31.995078009103256,
                    "minimum_count_errors": 287,
                    "nll": 1.3658054495962175,
                    "pairwise_auc": {
                      "0-1": 0.9441068672839507,
                      "0-2": 0.9339795524691358,
                      "0-3": 0.8501639660493827,
                      "1-2": 0.9108314043209876,
                      "1-3": 0.8324652777777778,
                      "2-3": 0.9161361882716049
                    },
                    "recall_pct": {
                      "0": 97.91666666666667,
                      "1": 63.888888888888886,
                      "2": 6.944444444444445,
                      "3": 0.0
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R1": {
                    "brier": 0.6524878493185763,
                    "confusion": [
                      [
                        131,
                        12,
                        0,
                        1
                      ],
                      [
                        32,
                        109,
                        0,
                        3
                      ],
                      [
                        74,
                        46,
                        23,
                        1
                      ],
                      [
                        76,
                        60,
                        0,
                        8
                      ]
                    ],
                    "correct": 271,
                    "counts": [
                      313,
                      227,
                      23,
                      13
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 38.456629138455874,
                    "minimum_count_errors": 252,
                    "nll": 1.2402069396882138,
                    "pairwise_auc": {
                      "0-1": 0.9381751543209876,
                      "0-2": 0.9263117283950617,
                      "0-3": 0.8567708333333334,
                      "1-2": 0.9003182870370371,
                      "1-3": 0.7815393518518519,
                      "2-3": 0.9051408179012346
                    },
                    "recall_pct": {
                      "0": 90.97222222222223,
                      "1": 75.69444444444444,
                      "2": 15.972222222222221,
                      "3": 5.555555555555555
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed2-outer5": {
                  "C": {
                    "brier": 0.819599988756258,
                    "confusion": [
                      [
                        34,
                        7,
                        46,
                        57
                      ],
                      [
                        6,
                        25,
                        51,
                        62
                      ],
                      [
                        4,
                        3,
                        95,
                        42
                      ],
                      [
                        8,
                        3,
                        24,
                        109
                      ]
                    ],
                    "correct": 263,
                    "counts": [
                      52,
                      38,
                      216,
                      270
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 41.90029690806089,
                    "minimum_count_errors": 198,
                    "nll": 2.0809393128679274,
                    "pairwise_auc": {
                      "0-1": 0.8699845679012346,
                      "0-2": 0.8737461419753086,
                      "0-3": 0.8355034722222222,
                      "1-2": 0.8256655092592593,
                      "1-3": 0.8012635030864198,
                      "2-3": 0.8246527777777778
                    },
                    "recall_pct": {
                      "0": 23.61111111111111,
                      "1": 17.36111111111111,
                      "2": 65.97222222222223,
                      "3": 75.69444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.820002459176811,
                    "confusion": [
                      [
                        33,
                        10,
                        38,
                        63
                      ],
                      [
                        5,
                        30,
                        48,
                        61
                      ],
                      [
                        5,
                        3,
                        101,
                        35
                      ],
                      [
                        6,
                        2,
                        28,
                        108
                      ]
                    ],
                    "correct": 272,
                    "counts": [
                      49,
                      45,
                      215,
                      267
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 43.69126923351028,
                    "minimum_count_errors": 194,
                    "nll": 2.1653060252400937,
                    "pairwise_auc": {
                      "0-1": 0.8645833333333334,
                      "0-2": 0.8656925154320988,
                      "0-3": 0.8304398148148148,
                      "1-2": 0.8190104166666666,
                      "1-3": 0.7899787808641975,
                      "2-3": 0.822241512345679
                    },
                    "recall_pct": {
                      "0": 22.916666666666668,
                      "1": 20.833333333333332,
                      "2": 70.13888888888889,
                      "3": 75.0
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.8487053757313553,
                    "confusion": [
                      [
                        15,
                        11,
                        57,
                        61
                      ],
                      [
                        3,
                        23,
                        56,
                        62
                      ],
                      [
                        3,
                        1,
                        106,
                        34
                      ],
                      [
                        3,
                        3,
                        40,
                        98
                      ]
                    ],
                    "correct": 242,
                    "counts": [
                      24,
                      38,
                      259,
                      255
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 36.21503355162099,
                    "minimum_count_errors": 226,
                    "nll": 2.2274698972071834,
                    "pairwise_auc": {
                      "0-1": 0.8678626543209876,
                      "0-2": 0.8948688271604939,
                      "0-3": 0.8362268518518519,
                      "1-2": 0.8537326388888888,
                      "1-3": 0.7937403549382716,
                      "2-3": 0.8095100308641975
                    },
                    "recall_pct": {
                      "0": 10.416666666666666,
                      "1": 15.972222222222221,
                      "2": 73.61111111111111,
                      "3": 68.05555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R1": {
                    "brier": 0.8423763559110146,
                    "confusion": [
                      [
                        25,
                        6,
                        63,
                        50
                      ],
                      [
                        4,
                        24,
                        65,
                        51
                      ],
                      [
                        2,
                        3,
                        114,
                        25
                      ],
                      [
                        7,
                        5,
                        39,
                        93
                      ]
                    ],
                    "correct": 256,
                    "counts": [
                      38,
                      38,
                      281,
                      219
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 39.683220522792716,
                    "minimum_count_errors": 212,
                    "nll": 2.158345809689368,
                    "pairwise_auc": {
                      "0-1": 0.8471739969135802,
                      "0-2": 0.8795331790123457,
                      "0-3": 0.8324652777777778,
                      "1-2": 0.8372878086419753,
                      "1-3": 0.8031442901234568,
                      "2-3": 0.8337191358024691
                    },
                    "recall_pct": {
                      "0": 17.36111111111111,
                      "1": 16.666666666666668,
                      "2": 79.16666666666667,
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
                "seed2-outer6": {
                  "C": {
                    "brier": 0.4449183099565172,
                    "confusion": [
                      [
                        126,
                        6,
                        10,
                        2
                      ],
                      [
                        24,
                        101,
                        7,
                        12
                      ],
                      [
                        35,
                        17,
                        89,
                        3
                      ],
                      [
                        33,
                        26,
                        9,
                        76
                      ]
                    ],
                    "correct": 392,
                    "counts": [
                      218,
                      150,
                      115,
                      93
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 67.79540812115518,
                    "minimum_count_errors": 80,
                    "nll": 0.8290114482740566,
                    "pairwise_auc": {
                      "0-1": 0.9576099537037037,
                      "0-2": 0.9012827932098766,
                      "0-3": 0.9424672067901234,
                      "1-2": 0.9402970679012346,
                      "1-3": 0.8987268518518519,
                      "2-3": 0.9506172839506173
                    },
                    "recall_pct": {
                      "0": 87.5,
                      "1": 70.13888888888889,
                      "2": 61.80555555555556,
                      "3": 52.77777777777778
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.43591695171364736,
                    "confusion": [
                      [
                        126,
                        6,
                        9,
                        3
                      ],
                      [
                        22,
                        105,
                        5,
                        12
                      ],
                      [
                        38,
                        22,
                        81,
                        3
                      ],
                      [
                        22,
                        24,
                        5,
                        93
                      ]
                    ],
                    "correct": 405,
                    "counts": [
                      208,
                      157,
                      100,
                      111
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 70.17324251122832,
                    "minimum_count_errors": 77,
                    "nll": 0.8171968000193464,
                    "pairwise_auc": {
                      "0-1": 0.953125,
                      "0-2": 0.9005111882716049,
                      "0-3": 0.9467110339506173,
                      "1-2": 0.9321952160493827,
                      "1-3": 0.9097704475308642,
                      "2-3": 0.9536554783950617
                    },
                    "recall_pct": {
                      "0": 87.5,
                      "1": 72.91666666666667,
                      "2": 56.25,
                      "3": 64.58333333333333
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.5238703865292889,
                    "confusion": [
                      [
                        127,
                        12,
                        5,
                        0
                      ],
                      [
                        17,
                        121,
                        3,
                        3
                      ],
                      [
                        54,
                        32,
                        56,
                        2
                      ],
                      [
                        54,
                        42,
                        10,
                        38
                      ]
                    ],
                    "correct": 342,
                    "counts": [
                      252,
                      207,
                      74,
                      43
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 56.27628527655511,
                    "minimum_count_errors": 171,
                    "nll": 0.9741278136687472,
                    "pairwise_auc": {
                      "0-1": 0.9583333333333334,
                      "0-2": 0.8741801697530864,
                      "0-3": 0.9209587191358025,
                      "1-2": 0.9009452160493827,
                      "1-3": 0.9288676697530864,
                      "2-3": 0.9352334104938271
                    },
                    "recall_pct": {
                      "0": 88.19444444444444,
                      "1": 84.02777777777777,
                      "2": 38.888888888888886,
                      "3": 26.38888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R1": {
                    "brier": 0.4472758784384059,
                    "confusion": [
                      [
                        126,
                        5,
                        8,
                        5
                      ],
                      [
                        24,
                        98,
                        5,
                        17
                      ],
                      [
                        45,
                        11,
                        83,
                        5
                      ],
                      [
                        33,
                        16,
                        11,
                        84
                      ]
                    ],
                    "correct": 391,
                    "counts": [
                      228,
                      130,
                      107,
                      111
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 67.82314832692664,
                    "minimum_count_errors": 84,
                    "nll": 0.828849627367172,
                    "pairwise_auc": {
                      "0-1": 0.9556327160493827,
                      "0-2": 0.9070216049382716,
                      "0-3": 0.943383487654321,
                      "1-2": 0.9425636574074074,
                      "1-3": 0.9002218364197531,
                      "2-3": 0.9467110339506173
                    },
                    "recall_pct": {
                      "0": 87.5,
                      "1": 68.05555555555556,
                      "2": 57.638888888888886,
                      "3": 58.333333333333336
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed2-outer7": {
                  "C": {
                    "brier": 0.42677901549388175,
                    "confusion": [
                      [
                        81,
                        11,
                        19,
                        33
                      ],
                      [
                        2,
                        115,
                        7,
                        20
                      ],
                      [
                        9,
                        36,
                        67,
                        32
                      ],
                      [
                        1,
                        10,
                        9,
                        124
                      ]
                    ],
                    "correct": 387,
                    "counts": [
                      93,
                      172,
                      102,
                      209
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 66.4664356822146,
                    "minimum_count_errors": 93,
                    "nll": 0.8047070262623062,
                    "pairwise_auc": {
                      "0-1": 0.9698591820987654,
                      "0-2": 0.9093846450617284,
                      "0-3": 0.9711130401234568,
                      "1-2": 0.9337384259259259,
                      "1-3": 0.9569347993827161,
                      "2-3": 0.9347511574074074
                    },
                    "recall_pct": {
                      "0": 56.25,
                      "1": 79.86111111111111,
                      "2": 46.52777777777778,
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
                    "brier": 0.39996316096801693,
                    "confusion": [
                      [
                        77,
                        14,
                        25,
                        28
                      ],
                      [
                        1,
                        116,
                        9,
                        18
                      ],
                      [
                        4,
                        33,
                        88,
                        19
                      ],
                      [
                        0,
                        11,
                        12,
                        121
                      ]
                    ],
                    "correct": 402,
                    "counts": [
                      82,
                      174,
                      134,
                      186
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 69.43506340361006,
                    "minimum_count_errors": 72,
                    "nll": 0.7574673325482775,
                    "pairwise_auc": {
                      "0-1": 0.9719810956790124,
                      "0-2": 0.9243827160493827,
                      "0-3": 0.9752121913580247,
                      "1-2": 0.9411168981481481,
                      "1-3": 0.9588638117283951,
                      "2-3": 0.9347993827160493
                    },
                    "recall_pct": {
                      "0": 53.47222222222222,
                      "1": 80.55555555555556,
                      "2": 61.111111111111114,
                      "3": 84.02777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.3489151240159239,
                    "confusion": [
                      [
                        104,
                        5,
                        21,
                        14
                      ],
                      [
                        1,
                        116,
                        6,
                        21
                      ],
                      [
                        14,
                        23,
                        85,
                        22
                      ],
                      [
                        2,
                        5,
                        6,
                        131
                      ]
                    ],
                    "correct": 436,
                    "counts": [
                      121,
                      149,
                      118,
                      188
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 75.36815306088951,
                    "minimum_count_errors": 49,
                    "nll": 0.6587890618035174,
                    "pairwise_auc": {
                      "0-1": 0.9836998456790124,
                      "0-2": 0.9181616512345679,
                      "0-3": 0.9759837962962963,
                      "1-2": 0.9439621913580247,
                      "1-3": 0.9710165895061729,
                      "2-3": 0.9554880401234568
                    },
                    "recall_pct": {
                      "0": 72.22222222222223,
                      "1": 80.55555555555556,
                      "2": 59.02777777777778,
                      "3": 90.97222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R1": {
                    "brier": 0.4152642795317546,
                    "confusion": [
                      [
                        80,
                        5,
                        23,
                        36
                      ],
                      [
                        1,
                        114,
                        9,
                        20
                      ],
                      [
                        8,
                        32,
                        77,
                        27
                      ],
                      [
                        0,
                        10,
                        13,
                        121
                      ]
                    ],
                    "correct": 392,
                    "counts": [
                      89,
                      161,
                      122,
                      204
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 67.71464824620355,
                    "minimum_count_errors": 77,
                    "nll": 0.774834944144732,
                    "pairwise_auc": {
                      "0-1": 0.9737172067901234,
                      "0-2": 0.9176793981481481,
                      "0-3": 0.9750192901234568,
                      "1-2": 0.9306520061728395,
                      "1-3": 0.9620466820987654,
                      "2-3": 0.9293499228395061
                    },
                    "recall_pct": {
                      "0": 55.55555555555556,
                      "1": 79.16666666666667,
                      "2": 53.47222222222222,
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
                "seed2-outer8": {
                  "C": {
                    "brier": 0.5392215289470985,
                    "confusion": [
                      [
                        82,
                        55,
                        6,
                        1
                      ],
                      [
                        1,
                        93,
                        39,
                        11
                      ],
                      [
                        6,
                        29,
                        89,
                        20
                      ],
                      [
                        2,
                        6,
                        29,
                        107
                      ]
                    ],
                    "correct": 371,
                    "counts": [
                      91,
                      183,
                      163,
                      139
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 65.06669964296746,
                    "minimum_count_errors": 58,
                    "nll": 1.1405982342978505,
                    "pairwise_auc": {
                      "0-1": 0.923804012345679,
                      "0-2": 0.9646508487654321,
                      "0-3": 0.9942611882716049,
                      "1-2": 0.8191068672839507,
                      "1-3": 0.9420814043209876,
                      "2-3": 0.8801118827160493
                    },
                    "recall_pct": {
                      "0": 56.94444444444444,
                      "1": 64.58333333333333,
                      "2": 61.80555555555556,
                      "3": 74.30555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.5461086608623607,
                    "confusion": [
                      [
                        82,
                        49,
                        13,
                        0
                      ],
                      [
                        2,
                        83,
                        50,
                        9
                      ],
                      [
                        5,
                        21,
                        101,
                        17
                      ],
                      [
                        3,
                        1,
                        30,
                        110
                      ]
                    ],
                    "correct": 376,
                    "counts": [
                      92,
                      154,
                      194,
                      136
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 65.8827413978005,
                    "minimum_count_errors": 60,
                    "nll": 1.2226310783659027,
                    "pairwise_auc": {
                      "0-1": 0.9171971450617284,
                      "0-2": 0.9637827932098766,
                      "0-3": 0.9970100308641975,
                      "1-2": 0.8159722222222222,
                      "1-3": 0.9471450617283951,
                      "2-3": 0.8939525462962963
                    },
                    "recall_pct": {
                      "0": 56.94444444444444,
                      "1": 57.638888888888886,
                      "2": 70.13888888888889,
                      "3": 76.38888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.48791174919084007,
                    "confusion": [
                      [
                        93,
                        44,
                        6,
                        1
                      ],
                      [
                        2,
                        85,
                        51,
                        6
                      ],
                      [
                        7,
                        18,
                        108,
                        11
                      ],
                      [
                        4,
                        2,
                        34,
                        104
                      ]
                    ],
                    "correct": 390,
                    "counts": [
                      106,
                      149,
                      199,
                      122
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 68.39743186761218,
                    "minimum_count_errors": 60,
                    "nll": 1.1008519591851444,
                    "pairwise_auc": {
                      "0-1": 0.9142071759259259,
                      "0-2": 0.9699074074074074,
                      "0-3": 0.9952739197530864,
                      "1-2": 0.8502121913580247,
                      "1-3": 0.9459394290123457,
                      "2-3": 0.9216338734567902
                    },
                    "recall_pct": {
                      "0": 64.58333333333333,
                      "1": 59.02777777777778,
                      "2": 75.0,
                      "3": 72.22222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R1": {
                    "brier": 0.5649391921558612,
                    "confusion": [
                      [
                        76,
                        56,
                        10,
                        2
                      ],
                      [
                        2,
                        80,
                        43,
                        19
                      ],
                      [
                        9,
                        28,
                        75,
                        32
                      ],
                      [
                        3,
                        2,
                        15,
                        124
                      ]
                    ],
                    "correct": 355,
                    "counts": [
                      90,
                      166,
                      143,
                      177
                    ],
                    "denominator": 576,
                    "macro_f1_pct": 61.52338588090848,
                    "minimum_count_errors": 55,
                    "nll": 1.273297683649036,
                    "pairwise_auc": {
                      "0-1": 0.8880690586419753,
                      "0-2": 0.9451195987654321,
                      "0-3": 0.996045524691358,
                      "1-2": 0.7865547839506173,
                      "1-3": 0.9456983024691358,
                      "2-3": 0.8880690586419753
                    },
                    "recall_pct": {
                      "0": 52.77777777777778,
                      "1": 55.55555555555556,
                      "2": 52.083333333333336,
                      "3": 86.11111111111111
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
                "C-M4": false,
                "C-R1": false,
                "M4-R1": false,
                "P-C": false,
                "P-M4": false,
                "P-R1": false
              },
              "outcome": "NO_SIGNAL",
              "peak_mib": {
                "C": 1569,
                "M4": 1329,
                "P": 1589,
                "R1": 1327
              },
              "selection_or_promotion": false
            }
          },
          "fit_count": 72,
          "fit_seal_sha256": "c35c9ba0e17d08f22dc44efd14bbd59a6736d58bde4412246bdc60308b5f2f3e",
          "hosts_sha256": "9017439ec36498597e0adfd248c9f3c8e42e6004f7075abfe0189a20e04ff77d",
          "intake_proof": {
            "analysis_receipt_sha256": "463eebdbe57af5c8e1497c6460c58df4769c7d7024a1a182195f155430d349a4",
            "artifact_manifest_sha256": "1150e1ed7d78f1c729030fd1c6d0e733032da02ab623c6ab461502314608441a",
            "contract_sha256": "ef7bbfb377b60009816fe2b396993daab91819d8ce3a95fadc30a7b9816e9065",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-20_mvcnet_raw_supervision_001_lab10-full-w1",
            "transaction_id": "2026-12-20_mvcnet_raw_supervision_001_lab10-tx",
            "transfer_bytes": 22206137,
            "verified": true
          },
          "next_training_authorized": false,
          "outcome": "NO_SIGNAL",
          "round_id": "mvcnet-raw-supervision-001-v1",
          "run_id": "2026-12-20_mvcnet_raw_supervision_001_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [],
          "transaction_id": "2026-12-20_mvcnet_raw_supervision_001_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "NO_CONJUNCTION_PASSED",
        "round_id": "mvcnet-raw-supervision-001-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-raw-supervision-001-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-raw-supervision-001-v1",
      "round_id": "mvcnet-raw-supervision-001-v1",
      "run": {
        "bundle_id": "2026-12-20_mvcnet_raw_supervision_001_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 18.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 148,
        "recorded_at": "2026-12-19T19:35:55.871143+00:00",
        "round_id": "mvcnet-raw-supervision-001-v1",
        "run_prefix": "2026-12-20_mvcnet_raw_supervision_001_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-19T19:37:23.634489+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-20_mvcnet_raw_supervision_001_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-19T19:37:35.429802+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-20_mvcnet_raw_supervision_001_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-19T19:38:01.187790+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-20_mvcnet_raw_supervision_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ef7bbfb377b60009816fe2b396993daab91819d8ce3a95fadc30a7b9816e9065",
                "execution_seconds": 23.44489073753357,
                "queue_seconds": 0.9428863525390625,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_mvcnet_raw_supervision_001_lab10-full-w1",
                "transaction_id": "2026-12-20_mvcnet_raw_supervision_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 24.387777090072632
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-19T19:38:28.503727+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-20_mvcnet_raw_supervision_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ef7bbfb377b60009816fe2b396993daab91819d8ce3a95fadc30a7b9816e9065",
                "execution_seconds": 50.76241898536682,
                "queue_seconds": 0.9428863525390625,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_mvcnet_raw_supervision_001_lab10-full-w1",
                "transaction_id": "2026-12-20_mvcnet_raw_supervision_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 51.705305337905884
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-19T19:39:08.583349+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-20_mvcnet_raw_supervision_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ef7bbfb377b60009816fe2b396993daab91819d8ce3a95fadc30a7b9816e9065",
                "execution_seconds": 89.8749258518219,
                "queue_seconds": 1.914686918258667,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_mvcnet_raw_supervision_001_lab10-full-w1",
                "transaction_id": "2026-12-20_mvcnet_raw_supervision_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 91.78961277008057
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T04:39:33.824138+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-20_mvcnet_raw_supervision_001_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "ef7bbfb377b60009816fe2b396993daab91819d8ce3a95fadc30a7b9816e9065",
                "execution_seconds": 2815.420254945755,
                "queue_seconds": 2.862416982650757,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_mvcnet_raw_supervision_001_lab10-full-w1",
                "transaction_id": "2026-12-20_mvcnet_raw_supervision_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 2818.2826719284058
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-20T04:44:21.119092+00:00",
            "result": {
              "analysis_receipt_sha256": "463eebdbe57af5c8e1497c6460c58df4769c7d7024a1a182195f155430d349a4",
              "artifact_manifest_sha256": "1150e1ed7d78f1c729030fd1c6d0e733032da02ab623c6ab461502314608441a",
              "contract_sha256": "ef7bbfb377b60009816fe2b396993daab91819d8ce3a95fadc30a7b9816e9065",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-20_mvcnet_raw_supervision_001_lab10-full-w1",
              "transaction_id": "2026-12-20_mvcnet_raw_supervision_001_lab10-tx",
              "transfer_bytes": 22206137,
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
        "mvcnet_decision_supervision_analysis": {
          "arm_pass": {
            "X": false
          },
          "check_count": 72,
          "contract_sha256": "add4cdb4507a7bdb78543ed510dd1d002ac90d30a4589f9dd1bb8088f861deaa",
          "datasets": {
            "BNCI2014001": {
              "arm_accuracy_pct": {
                "M4": 59.635416666666664,
                "P": 58.998842592592595,
                "Q": 60.25270061728395,
                "X": 59.25925925925926
              },
              "arm_pass": {
                "X": false
              },
              "contrasts_pp": {
                "X-M4": {
                  "by_person": {
                    "0": 1.0416666666666667,
                    "1": 0.9548611111111112,
                    "2": 1.9097222222222223,
                    "3": 0.78125,
                    "4": -1.3888888888888888,
                    "5": -1.9097222222222223,
                    "6": -5.46875,
                    "7": -1.5625,
                    "8": 2.2569444444444446
                  },
                  "by_seed": {
                    "3": 0.36651234567901236,
                    "5": -1.1188271604938271
                  },
                  "checks": {
                    "harm_guard": true,
                    "loo_positive": false,
                    "minimum": false,
                    "seed_positive": false,
                    "severe_guard": true
                  },
                  "largest_gain_person": 8,
                  "leave_one_out_pp": {
                    "0": -0.5533854166666666,
                    "1": -0.5425347222222222,
                    "2": -0.6618923611111112,
                    "3": -0.5208333333333334,
                    "4": -0.2495659722222222,
                    "5": -0.18446180555555555,
                    "6": 0.2604166666666667,
                    "7": -0.22786458333333334,
                    "8": -0.7052951388888888
                  },
                  "mean": -0.3761574074074074,
                  "mean_excluding_largest_gain_person": -0.7052951388888888,
                  "new_correct": 682,
                  "new_wrong": 721,
                  "people_harmed_10": [],
                  "people_harmed_5": [
                    6
                  ],
                  "person_bootstrap95": [
                    -1.9772376543209877,
                    1.0129726080246706
                  ],
                  "threshold_pp": 1.0
                },
                "X-P": {
                  "by_person": {
                    "0": -4.253472222222222,
                    "1": 3.125,
                    "2": -1.3020833333333333,
                    "3": 0.08680555555555555,
                    "4": 4.340277777777778,
                    "5": 2.4305555555555554,
                    "6": 2.951388888888889,
                    "7": -1.3020833333333333,
                    "8": -3.732638888888889
                  },
                  "by_seed": {
                    "3": 0.9452160493827161,
                    "5": -0.4243827160493827
                  },
                  "checks": {
                    "harm_guard": true,
                    "minimum": true,
                    "severe_guard": true
                  },
                  "largest_gain_person": 4,
                  "leave_one_out_pp": {
                    "0": 0.8246527777777778,
                    "1": -0.09765625,
                    "2": 0.4557291666666667,
                    "3": 0.2821180555555556,
                    "4": -0.2495659722222222,
                    "5": -0.010850694444444444,
                    "6": -0.0759548611111111,
                    "7": 0.4557291666666667,
                    "8": 0.7595486111111112
                  },
                  "mean": 0.2604166666666667,
                  "mean_excluding_largest_gain_person": -0.2495659722222222,
                  "new_correct": 702,
                  "new_wrong": 675,
                  "people_harmed_10": [],
                  "people_harmed_5": [],
                  "person_bootstrap95": [
                    -1.6881269290123455,
                    2.1219135802469133
                  ],
                  "threshold_pp": 0.0
                },
                "X-Q": {
                  "by_person": {
                    "0": -1.3020833333333333,
                    "1": 1.8229166666666667,
                    "2": -1.5625,
                    "3": -1.1284722222222223,
                    "4": -0.8680555555555556,
                    "5": -2.6041666666666665,
                    "6": -4.166666666666667,
                    "7": -0.1736111111111111,
                    "8": 1.0416666666666667
                  },
                  "by_seed": {
                    "3": -0.5208333333333334,
                    "5": -1.4660493827160495
                  },
                  "checks": {
                    "harm_guard": true,
                    "loo_positive": false,
                    "minimum": false,
                    "seed_positive": false,
                    "severe_guard": true
                  },
                  "largest_gain_person": 1,
                  "leave_one_out_pp": {
                    "0": -0.9548611111111112,
                    "1": -1.3454861111111112,
                    "2": -0.9223090277777778,
                    "3": -0.9765625,
                    "4": -1.0091145833333333,
                    "5": -0.7921006944444444,
                    "6": -0.5967881944444444,
                    "7": -1.0959201388888888,
                    "8": -1.2478298611111112
                  },
                  "mean": -0.9934413580246914,
                  "mean_excluding_largest_gain_person": -1.3454861111111112,
                  "new_correct": 550,
                  "new_wrong": 653,
                  "people_harmed_10": [],
                  "people_harmed_5": [],
                  "person_bootstrap95": [
                    -2.1122685185185186,
                    0.0964506172839507
                  ],
                  "threshold_pp": 0.6
                }
              },
              "dataset": "BNCI2014001",
              "descriptive_timing": {
                "M4": {
                  "median_seconds": 147.226,
                  "observed_without_contention": 0
                },
                "P": {
                  "median_seconds": 655.236,
                  "observed_without_contention": 0
                },
                "Q": {
                  "median_seconds": 634.95,
                  "observed_without_contention": 0
                },
                "X": {
                  "median_seconds": 658.6610000000001,
                  "observed_without_contention": 1
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "source_probes": {
                  "fit-M4-BNCI2014001-seed3-outer0": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.262929625889252,
                        3.637033324327367,
                        7.740408177124456,
                        2.444235392334579
                      ],
                      "head_grad_cos": [
                        0.5754239519166933,
                        0.596794014492254,
                        0.5513097267728261
                      ],
                      "loss_by_route": [
                        1.3516530990600586,
                        1.3737965822219849,
                        1.3514468669891357,
                        1.3595744371414185
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011449883109889925,
                        0.010216021910309792,
                        0.009962309151887894,
                        0.01107270095963031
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
                        6.221203565123963,
                        2.441387283117663,
                        12.522349717099143,
                        5.08124337702477
                      ],
                      "head_grad_cos": [
                        0.6948224178842852,
                        0.6652727522067599,
                        0.703717439868563
                      ],
                      "loss_by_route": [
                        1.1202518939971924,
                        1.1806604862213135,
                        1.1405490636825562,
                        1.149025797843933
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011159674439113587,
                        0.010894279112108052,
                        0.010795103618875146,
                        0.012636670609936118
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
                        9.3025802009026,
                        1.752811319892631,
                        16.25374333329852,
                        2.125705201155746
                      ],
                      "head_grad_cos": [
                        0.48190506530863714,
                        0.4826928480003887,
                        0.49531891997911837
                      ],
                      "loss_by_route": [
                        0.7588225603103638,
                        0.9074743986129761,
                        0.768589198589325,
                        0.7359088659286499
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013879503356292844,
                        0.01446371671045199,
                        0.014438252343097702,
                        0.014765562140382826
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
                        6.028099787440184,
                        1.1997551604338759,
                        5.467495838918741,
                        0.777534850486025
                      ],
                      "head_grad_cos": [
                        0.2813318830121263,
                        0.32563746707248664,
                        0.32338515109539623
                      ],
                      "loss_by_route": [
                        0.6328227519989014,
                        0.5972228646278381,
                        0.7209650278091431,
                        0.6080066561698914
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013444981781503884,
                        0.013703622644243296,
                        0.013918467656367284,
                        0.013068452783045359
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed3-outer1": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.871600360273492,
                        3.622539034074107,
                        8.0012497478927,
                        2.4211518031403045
                      ],
                      "head_grad_cos": [
                        0.5524983258557505,
                        0.5780224022638544,
                        0.5368522493341599
                      ],
                      "loss_by_route": [
                        1.3631389141082764,
                        1.378239631652832,
                        1.3606308698654175,
                        1.3698651790618896
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009828274371102452,
                        0.010462903883308172,
                        0.01011169538833201,
                        0.011258110404014587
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
                        4.604820079066417,
                        2.1052612563690793,
                        10.235197339957981,
                        4.318480680970799
                      ],
                      "head_grad_cos": [
                        0.6081837570308612,
                        0.6260397198666235,
                        0.6436369021832644
                      ],
                      "loss_by_route": [
                        1.0819532871246338,
                        1.0934983491897583,
                        1.0785542726516724,
                        1.0945793390274048
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010985117405653,
                        0.010583081049844623,
                        0.01177051616832614,
                        0.012349820113740861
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
                        9.005600786683624,
                        1.6076496970533996,
                        18.00050373058234,
                        1.9635052354080984
                      ],
                      "head_grad_cos": [
                        0.32702284797273096,
                        0.171213259450797,
                        0.3577870304929911
                      ],
                      "loss_by_route": [
                        0.66825270652771,
                        0.7974845767021179,
                        0.7713122963905334,
                        0.5854462385177612
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014939700486138463,
                        0.015017949743196368,
                        0.015300516155548394,
                        0.011329419910907745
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
                        8.55052381598391,
                        1.5513411764392049,
                        6.945748549231905,
                        0.8709917775483981
                      ],
                      "head_grad_cos": [
                        0.19476129151365565,
                        0.21642214892440334,
                        0.21575096902928786
                      ],
                      "loss_by_route": [
                        0.6118286848068237,
                        0.5953404307365417,
                        0.6069995164871216,
                        0.5474679470062256
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01312410132959485,
                        0.013911140500567853,
                        0.015082891855854541,
                        0.014785342413233593
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed3-outer2": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.125090761453899,
                        3.869320973746517,
                        8.909067494842255,
                        2.3378640347852997
                      ],
                      "head_grad_cos": [
                        0.5845966417738275,
                        0.6072205257619508,
                        0.5746044313646554
                      ],
                      "loss_by_route": [
                        1.365362524986267,
                        1.3801026344299316,
                        1.364791989326477,
                        1.3726651668548584
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009873288916423917,
                        0.010360862594097853,
                        0.010111023671925068,
                        0.011240222258493304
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
                        6.144903249836447,
                        2.1253754268916256,
                        7.782718021358115,
                        4.472656899191585
                      ],
                      "head_grad_cos": [
                        0.5798473638778707,
                        0.5945007425755746,
                        0.6126164465363982
                      ],
                      "loss_by_route": [
                        1.1758928298950195,
                        1.1904529333114624,
                        1.1534569263458252,
                        1.2029340267181396
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011339117772877216,
                        0.012067936593666673,
                        0.01236060680821538,
                        0.012923166621476412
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
                        8.308312975117609,
                        1.9307585313370548,
                        13.524268292439126,
                        2.102306253344188
                      ],
                      "head_grad_cos": [
                        0.3195726600274733,
                        0.4046887590813446,
                        0.3413932063071795
                      ],
                      "loss_by_route": [
                        0.8969687819480896,
                        0.9258421659469604,
                        0.8794354200363159,
                        0.8555793762207031
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014752964343642816,
                        0.014858829032164067,
                        0.014906597702065483,
                        0.014450704329647124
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
                        9.052857375494783,
                        1.1374430082057916,
                        6.950187747025011,
                        1.0052630447451907
                      ],
                      "head_grad_cos": [
                        0.3409695328816766,
                        0.5315403912177614,
                        0.5422058664368572
                      ],
                      "loss_by_route": [
                        0.6575335264205933,
                        0.8015404939651489,
                        0.7103589177131653,
                        0.6855735778808594
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012515455309767276,
                        0.014338621986098588,
                        0.013156248023733497,
                        0.013038321456406265
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed3-outer3": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.187510802000297,
                        3.739523637936077,
                        8.813560196503628,
                        2.3657436644773266
                      ],
                      "head_grad_cos": [
                        0.5690296885261653,
                        0.5971857542073273,
                        0.560354944357502
                      ],
                      "loss_by_route": [
                        1.365863561630249,
                        1.3750072717666626,
                        1.3579431772232056,
                        1.3681190013885498
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009835299686528742,
                        0.0103316071908921,
                        0.010077908402308822,
                        0.011201804620213807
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
                        6.599458034297948,
                        2.386418107707542,
                        11.542248152361385,
                        4.709844571919893
                      ],
                      "head_grad_cos": [
                        0.6136021534279054,
                        0.5998880456359181,
                        0.6347074493154747
                      ],
                      "loss_by_route": [
                        1.1236536502838135,
                        1.1277060508728027,
                        1.167677879333496,
                        1.14230477809906
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011919254087843001,
                        0.009910208871588111,
                        0.010504570207558572,
                        0.011522341053932905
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
                        8.567039598779532,
                        2.074689478842948,
                        15.945323902298126,
                        2.148715400895566
                      ],
                      "head_grad_cos": [
                        0.477588865473262,
                        0.40845941058822327,
                        0.45289966872422394
                      ],
                      "loss_by_route": [
                        0.9518141746520996,
                        0.8868234753608704,
                        0.9222979545593262,
                        0.8542078733444214
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.015320122271077707,
                        0.015044165036670165,
                        0.014531861117575318,
                        0.014865158416796476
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
                        7.550605348569659,
                        1.3248042817171277,
                        5.561014105595115,
                        0.9305143002775641
                      ],
                      "head_grad_cos": [
                        0.4556779287213857,
                        0.5919606381008561,
                        0.4548133322015061
                      ],
                      "loss_by_route": [
                        0.6173386573791504,
                        0.6336744427680969,
                        0.6351813077926636,
                        0.6136456727981567
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01292613975238055,
                        0.012339266948401928,
                        0.013551542957429774,
                        0.013388390623731539
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed3-outer4": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.9313859724057725,
                        3.6870018795825175,
                        9.783246760379969,
                        2.4048254606278565
                      ],
                      "head_grad_cos": [
                        0.5773451336902868,
                        0.6018495822486026,
                        0.5602036011690674
                      ],
                      "loss_by_route": [
                        1.3673222064971924,
                        1.3821003437042236,
                        1.3685946464538574,
                        1.3741921186447144
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.009829419082961977,
                        0.010361755732446909,
                        0.010032200952991843,
                        0.011190014076419175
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
                        4.595671116284097,
                        2.3105228110927776,
                        9.172577294786302,
                        4.349494268789282
                      ],
                      "head_grad_cos": [
                        0.6721960577709762,
                        0.6067560549639399,
                        0.6367604123281456
                      ],
                      "loss_by_route": [
                        1.1075670719146729,
                        1.0646733045578003,
                        1.108757495880127,
                        1.1322776079177856
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011636383831501007,
                        0.011448106030002236,
                        0.011518011800944805,
                        0.012439781334251165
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
                        10.277639564926329,
                        2.261151850802824,
                        12.673101766303706,
                        2.0898334503760463
                      ],
                      "head_grad_cos": [
                        0.4808603659429641,
                        0.41934192319012065,
                        0.4697396211653843
                      ],
                      "loss_by_route": [
                        0.7844322323799133,
                        0.8360289335250854,
                        0.8877148628234863,
                        0.8308952450752258
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013455047737807035,
                        0.014507972984574735,
                        0.01508008420933038,
                        0.014292905922047794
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
                        8.261698767854005,
                        1.1652307846596277,
                        6.090937954697035,
                        0.9418032001991724
                      ],
                      "head_grad_cos": [
                        0.46998641496855875,
                        0.4873214154526984,
                        0.4635483682172133
                      ],
                      "loss_by_route": [
                        0.6193422079086304,
                        0.6535754203796387,
                        0.6816139221191406,
                        0.5963106155395508
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014392159006092697,
                        0.013313665054738522,
                        0.014995827397797257,
                        0.011628969456069171
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed3-outer5": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.233946783591036,
                        3.916214635475849,
                        9.982150367623856,
                        2.567329590932589
                      ],
                      "head_grad_cos": [
                        0.6033907349198415,
                        0.6347191980096001,
                        0.5852629837953329
                      ],
                      "loss_by_route": [
                        1.375028371810913,
                        1.3829479217529297,
                        1.3788156509399414,
                        1.385562539100647
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009935556445270777,
                        0.010450511937960982,
                        0.010195233626291156,
                        0.01134950970299542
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
                        5.110362920878217,
                        2.262246346849948,
                        8.817919760833377,
                        3.7237377404040846
                      ],
                      "head_grad_cos": [
                        0.6069166141073759,
                        0.5506005573150129,
                        0.625494358115829
                      ],
                      "loss_by_route": [
                        1.038604736328125,
                        1.050779938697815,
                        1.029740333557129,
                        1.0152192115783691
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012606503441929817,
                        0.012283963849768043,
                        0.011749871773645282,
                        0.012445594416931272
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
                        9.150537936985968,
                        1.5375545137168474,
                        17.585048957246247,
                        2.065567683680285
                      ],
                      "head_grad_cos": [
                        0.33033481223209715,
                        0.21731461336284907,
                        0.4159166753548925
                      ],
                      "loss_by_route": [
                        0.7617680430412292,
                        0.8212029933929443,
                        0.7637618780136108,
                        0.7776986360549927
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013132652034983039,
                        0.013633876573294401,
                        0.014111875148955733,
                        0.013375555397942662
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
                        15.58672027806312,
                        1.2579701534091432,
                        8.881635524811253,
                        0.8591470164031393
                      ],
                      "head_grad_cos": [
                        0.47125866373254655,
                        0.4228897677735092,
                        0.5034896790906008
                      ],
                      "loss_by_route": [
                        0.641852617263794,
                        0.5658061504364014,
                        0.6343345642089844,
                        0.66472989320755
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014133472519461066,
                        0.013702270807698369,
                        0.0142549172511508,
                        0.013912287657149136
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed3-outer6": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.090643878862234,
                        3.8593036711027615,
                        9.93683580181464,
                        2.4398068233243118
                      ],
                      "head_grad_cos": [
                        0.5925293805271648,
                        0.6213582502892299,
                        0.5699347771382769
                      ],
                      "loss_by_route": [
                        1.381305456161499,
                        1.3866888284683228,
                        1.3805828094482422,
                        1.3908357620239258
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.009916423121467233,
                        0.010422989493235946,
                        0.010176315670832992,
                        0.011307516368106008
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
                        4.703321339541486,
                        1.9203848427593944,
                        6.326729312742752,
                        3.4505932062150384
                      ],
                      "head_grad_cos": [
                        0.5469267111171461,
                        0.5456131542251352,
                        0.5310510329102668
                      ],
                      "loss_by_route": [
                        1.0695812702178955,
                        1.0712807178497314,
                        1.0595430135726929,
                        1.138087511062622
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.012126768473535776,
                        0.013204307178966701,
                        0.012387965805828571,
                        0.013810009695589542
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
                        6.50127315863739,
                        1.6949879906053262,
                        10.937129541883564,
                        2.0959591218817897
                      ],
                      "head_grad_cos": [
                        0.3900944128952457,
                        0.38558898158737664,
                        0.41613961838228575
                      ],
                      "loss_by_route": [
                        0.7724832892417908,
                        0.8365792036056519,
                        0.8259981870651245,
                        0.8057209253311157
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.014534977090079337,
                        0.014716120553202927,
                        0.01469481544336304,
                        0.014706563772051595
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
                        7.451235316648696,
                        1.274175537592149,
                        6.4419864043312565,
                        1.0184846984532523
                      ],
                      "head_grad_cos": [
                        0.515952215548672,
                        0.5603125865355301,
                        0.5017800391737464
                      ],
                      "loss_by_route": [
                        0.681349515914917,
                        0.6566266417503357,
                        0.6735122203826904,
                        0.6453171372413635
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014466402179095894,
                        0.012372855911962688,
                        0.01353750890120864,
                        0.013236938277259469
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed3-outer7": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.606268745123987,
                        4.068288384729247,
                        10.111474668264783,
                        2.5181542217332784
                      ],
                      "head_grad_cos": [
                        0.6169167255537724,
                        0.6404295229653412,
                        0.582352419485276
                      ],
                      "loss_by_route": [
                        1.3963572978973389,
                        1.3947786092758179,
                        1.3941316604614258,
                        1.4108843803405762
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010214551817625761,
                        0.010471117217093706,
                        0.010240913601592183,
                        0.011385707650333643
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
                        5.477155220284009,
                        2.19548045732432,
                        7.08244639445301,
                        3.466095138340033
                      ],
                      "head_grad_cos": [
                        0.5397337007717412,
                        0.49018675409629675,
                        0.4689609022748389
                      ],
                      "loss_by_route": [
                        1.0899450778961182,
                        1.1131161451339722,
                        1.0891133546829224,
                        1.1495736837387085
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012084153946489096,
                        0.01274430938065052,
                        0.011975319474004209,
                        0.013054834678769112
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
                        7.253242894146046,
                        1.8303603994860436,
                        11.940526386216957,
                        2.015923372958685
                      ],
                      "head_grad_cos": [
                        0.4347934266863967,
                        0.4513074756775575,
                        0.4883177919271096
                      ],
                      "loss_by_route": [
                        0.7892230749130249,
                        0.8349473476409912,
                        0.8170775175094604,
                        0.8264200687408447
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01121222460642457,
                        0.013941070879809558,
                        0.013029180932790041,
                        0.013277547433972359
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
                        10.176428332232772,
                        1.0313145909416932,
                        7.195380650738986,
                        1.2292030908165958
                      ],
                      "head_grad_cos": [
                        0.4552550047407378,
                        0.0040628104317465275,
                        0.469513676767926
                      ],
                      "loss_by_route": [
                        0.6874039173126221,
                        0.5973398089408875,
                        0.6231334209442139,
                        0.6370140910148621
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012550524552352726,
                        0.012566941324621439,
                        0.013127422775141895,
                        0.013674027664819732
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed3-outer8": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.838053975051093,
                        3.785859039500657,
                        9.6880812156994,
                        2.671167301217952
                      ],
                      "head_grad_cos": [
                        0.5962548250388908,
                        0.6330535113435695,
                        0.5982262881558778
                      ],
                      "loss_by_route": [
                        1.4003270864486694,
                        1.3864144086837769,
                        1.3891403675079346,
                        1.4142982959747314
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010220374912023544,
                        0.011085473001003265,
                        0.009958745213225484,
                        0.009922898607328534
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
                        5.430094701302821,
                        2.600245652509159,
                        11.552760965304246,
                        3.5849517988994193
                      ],
                      "head_grad_cos": [
                        0.5752512913430377,
                        0.5735164700599323,
                        0.5395914951104381
                      ],
                      "loss_by_route": [
                        1.1167868375778198,
                        1.141772985458374,
                        1.0551080703735352,
                        1.1297152042388916
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011969092185609043,
                        0.012609768891707063,
                        0.012545085046440363,
                        0.01268437464023009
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
                        10.149420899833826,
                        2.1838973401914283,
                        11.743765001157431,
                        1.8120611742457249
                      ],
                      "head_grad_cos": [
                        0.4657186919231973,
                        0.37675428710004133,
                        0.39521632990160993
                      ],
                      "loss_by_route": [
                        0.6964048147201538,
                        0.8101611733436584,
                        0.8690730333328247,
                        0.8982049226760864
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013535255002352642,
                        0.014592359773814678,
                        0.015072965295985341,
                        0.014548048027791083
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
                        6.261712069081162,
                        1.0506100314214464,
                        7.5170155079441585,
                        1.040279154388953
                      ],
                      "head_grad_cos": [
                        0.32892669659487533,
                        0.4137558157404201,
                        0.32342962155824734
                      ],
                      "loss_by_route": [
                        0.7516377568244934,
                        0.6229878664016724,
                        0.5958367586135864,
                        0.6303544044494629
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014758085467292403,
                        0.01339715055655688,
                        0.01330965428496711,
                        0.012323632836341858
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed5-outer0": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.948327666656787,
                        2.945010360251032,
                        8.699370258415238,
                        2.7723518281853012
                      ],
                      "head_grad_cos": [
                        0.5105489904989268,
                        0.51500682696777,
                        0.5220894421219435
                      ],
                      "loss_by_route": [
                        1.4456391334533691,
                        1.4024485349655151,
                        1.4217334985733032,
                        1.4377301931381226
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010035064537078142,
                        0.010149009758606553,
                        0.010471852961927652,
                        0.009989604819566011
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
                        8.542963176541306,
                        2.6644203792523444,
                        13.31601411355713,
                        2.94488219868677
                      ],
                      "head_grad_cos": [
                        0.3944281140241591,
                        0.36919140174098175,
                        0.35791232404732065
                      ],
                      "loss_by_route": [
                        1.0468618869781494,
                        0.9913346767425537,
                        1.0285520553588867,
                        1.0183857679367065
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012275248009245843,
                        0.013242128232377581,
                        0.011374983936548233,
                        0.013398206792771816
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
                        6.715761014095809,
                        1.5823752926973604,
                        11.75635596999248,
                        2.0523125527854322
                      ],
                      "head_grad_cos": [
                        0.3824295834370793,
                        0.4878433975463702,
                        0.4556175323750189
                      ],
                      "loss_by_route": [
                        0.780698299407959,
                        0.7824230194091797,
                        0.8372516632080078,
                        0.7811740636825562
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014243559546230244,
                        0.014272782835178077,
                        0.014533527195453644,
                        0.013409844366833568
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
                        8.547797756949656,
                        1.456252055306099,
                        8.155299865253513,
                        1.0774775047565495
                      ],
                      "head_grad_cos": [
                        0.3981329091952932,
                        0.3263271183413619,
                        0.30532535997911425
                      ],
                      "loss_by_route": [
                        0.6781876087188721,
                        0.6442763805389404,
                        0.6754505634307861,
                        0.6757320165634155
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01503074011998251,
                        0.012778107251506299,
                        0.012984286498976871,
                        0.015583757662170683
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed5-outer1": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.61659831815062,
                        2.8836722480090433,
                        8.673824418073751,
                        2.7809344240074414
                      ],
                      "head_grad_cos": [
                        0.5076858761814538,
                        0.5014643043103231,
                        0.5168381872661414
                      ],
                      "loss_by_route": [
                        1.4521205425262451,
                        1.4147250652313232,
                        1.4244858026504517,
                        1.4319097995758057
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010005977470427752,
                        0.01010204991325736,
                        0.01043887622654438,
                        0.00995885580778122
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
                        9.802574065578293,
                        2.2461017290698306,
                        9.98548805289256,
                        2.555607759466526
                      ],
                      "head_grad_cos": [
                        0.4463314755516816,
                        0.3980834609466486,
                        0.4587306545512798
                      ],
                      "loss_by_route": [
                        1.0301437377929688,
                        0.9816898107528687,
                        1.0214325189590454,
                        0.9695931673049927
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011952354107052088,
                        0.012737054072204046,
                        0.012854713306296617,
                        0.011919191107153893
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
                        6.041176256957927,
                        1.3386746386533268,
                        9.516941381532495,
                        1.6812721209529924
                      ],
                      "head_grad_cos": [
                        0.47227080411416794,
                        0.507964864408343,
                        0.4960070369209558
                      ],
                      "loss_by_route": [
                        0.6222289800643921,
                        0.613020122051239,
                        0.637073278427124,
                        0.6228271126747131
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.015037976787425578,
                        0.015299840946681798,
                        0.015584091412165435,
                        0.015586651366902515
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
                        7.1626238383141905,
                        1.1244538957742256,
                        10.74288582867775,
                        1.2662575474370654
                      ],
                      "head_grad_cos": [
                        0.308917193525476,
                        0.1673689254734832,
                        0.3074408851135585
                      ],
                      "loss_by_route": [
                        0.7630767822265625,
                        0.6591527462005615,
                        0.7814704179763794,
                        0.6712950468063354
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01450482875588932,
                        0.013398330309428275,
                        0.01422074563743081,
                        0.013265067856991664
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed5-outer2": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.6629946477758235,
                        2.980074398888251,
                        11.211353970219776,
                        2.859236523287322
                      ],
                      "head_grad_cos": [
                        0.5299192026160522,
                        0.5164039356551826,
                        0.5478493637427695
                      ],
                      "loss_by_route": [
                        1.4468998908996582,
                        1.4064322710037231,
                        1.4233930110931396,
                        1.4362056255340576
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010007691103965044,
                        0.010105572873726487,
                        0.010444790590554476,
                        0.009936914313584566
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
                        6.969634498332504,
                        2.4538617849132818,
                        9.320934131150523,
                        2.2425717118384187
                      ],
                      "head_grad_cos": [
                        0.33882521665190646,
                        0.3506789016797244,
                        0.33191509412345377
                      ],
                      "loss_by_route": [
                        1.0777287483215332,
                        1.0649031400680542,
                        1.1116933822631836,
                        1.0225746631622314
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011372468899935484,
                        0.012215785216540098,
                        0.012586186203407124,
                        0.011371370870620012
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
                        6.457457433999013,
                        1.4392854701903788,
                        10.25551801726538,
                        1.5329548772930863
                      ],
                      "head_grad_cos": [
                        0.3471954132287094,
                        0.40476664786111594,
                        0.4323616897360877
                      ],
                      "loss_by_route": [
                        0.6384178400039673,
                        0.7467974424362183,
                        0.7052308320999146,
                        0.6686964631080627
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.011999291309621185,
                        0.011707265279255807,
                        0.01424470605343231,
                        0.014873722830088809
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
                        8.049784033221929,
                        1.3133459378634431,
                        11.59933388986312,
                        1.5926040755571194
                      ],
                      "head_grad_cos": [
                        0.20712680138210507,
                        0.34524495137896055,
                        0.32133749918809595
                      ],
                      "loss_by_route": [
                        0.8727809190750122,
                        0.8531535863876343,
                        0.8785746097564697,
                        0.911502480506897
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.015415413619052742,
                        0.01373518286163744,
                        0.015246333496179432,
                        0.015173887199125602
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed5-outer3": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.327477980523702,
                        3.061948883562472,
                        11.271643720317961,
                        2.9386544342425744
                      ],
                      "head_grad_cos": [
                        0.5382061250929653,
                        0.5310640168440091,
                        0.5632068589339118
                      ],
                      "loss_by_route": [
                        1.4459764957427979,
                        1.405848741531372,
                        1.428463101387024,
                        1.4378297328948975
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010072155855596066,
                        0.010094971861690283,
                        0.010439270175993443,
                        0.009919256204739213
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
                        20.24696290917837,
                        3.9017583108177387,
                        6.9558666553253286,
                        2.3362611213752333
                      ],
                      "head_grad_cos": [
                        0.3481014279938564,
                        0.49068512319242497,
                        0.2719055835214653
                      ],
                      "loss_by_route": [
                        0.9659906625747681,
                        1.0329675674438477,
                        1.0354535579681396,
                        1.1050751209259033
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009975199354812503,
                        0.014738946410943754,
                        0.014557376489392482,
                        0.015554089361103252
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
                        7.1214769522760095,
                        1.321390658786964,
                        8.179857751605997,
                        1.2651181161978986
                      ],
                      "head_grad_cos": [
                        0.31692310212110175,
                        0.37298564343646795,
                        0.34897745505357847
                      ],
                      "loss_by_route": [
                        0.5644329786300659,
                        0.5916447639465332,
                        0.6099404096603394,
                        0.46452561020851135
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012085002614185214,
                        0.01526753564394312,
                        0.015017390018329024,
                        0.014633985032560304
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
                        8.444278922366209,
                        1.3187462092026094,
                        12.72865138826362,
                        1.498264953792806
                      ],
                      "head_grad_cos": [
                        0.16014065973517827,
                        0.3636177943852801,
                        0.34451245929963853
                      ],
                      "loss_by_route": [
                        0.8795247673988342,
                        0.8662799000740051,
                        0.7928702235221863,
                        0.8447133898735046
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.015025717904304514,
                        0.01484346087090671,
                        0.014733912622606038,
                        0.015193317900411785
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed5-outer4": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.179457935267076,
                        3.110999794366304,
                        11.64767616323718,
                        2.973196628798021
                      ],
                      "head_grad_cos": [
                        0.5541775894374555,
                        0.5287682226148941,
                        0.5880197319902436
                      ],
                      "loss_by_route": [
                        1.4476745128631592,
                        1.4092450141906738,
                        1.431645393371582,
                        1.4395558834075928
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010064747650176287,
                        0.010092964628711343,
                        0.01040217257104814,
                        0.009909716434776783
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
                        10.752106193509483,
                        2.2495256525366503,
                        6.550397367886428,
                        2.1791454503122183
                      ],
                      "head_grad_cos": [
                        0.3826337553852782,
                        0.2487936487008165,
                        0.2690818243454784
                      ],
                      "loss_by_route": [
                        1.004619836807251,
                        1.0084898471832275,
                        1.0547130107879639,
                        1.0643593072891235
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010956053854897618,
                        0.012760407786117867,
                        0.011986583936959505,
                        0.01240690576378256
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
                        6.187783743681771,
                        1.5214402378008882,
                        7.39662133776897,
                        1.4434650821713038
                      ],
                      "head_grad_cos": [
                        0.3717015948522354,
                        0.5069510112530745,
                        0.4876631716626927
                      ],
                      "loss_by_route": [
                        0.515591025352478,
                        0.5905137658119202,
                        0.6610103845596313,
                        0.5162533521652222
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011723280884325504,
                        0.01512815715977922,
                        0.015275114768883213,
                        0.015412469394505024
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
                        6.855603242653249,
                        1.1495423898144628,
                        9.86372740312191,
                        1.1933715852557203
                      ],
                      "head_grad_cos": [
                        0.3292136811229817,
                        0.3086107081309041,
                        0.3862569460748542
                      ],
                      "loss_by_route": [
                        0.6801484227180481,
                        0.6526745557785034,
                        0.705588161945343,
                        0.7160181999206543
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012819098574254895,
                        0.012785965576767921,
                        0.013444244861602783,
                        0.014681878987175878
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed5-outer5": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.661503346171944,
                        3.336602190876097,
                        12.142943017290044,
                        3.2934994422933634
                      ],
                      "head_grad_cos": [
                        0.5914825720971317,
                        0.5745830441595858,
                        0.632256521564273
                      ],
                      "loss_by_route": [
                        1.4510188102722168,
                        1.412222981452942,
                        1.4280662536621094,
                        1.4476960897445679
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010119996964931488,
                        0.010151644935831428,
                        0.010512589011341333,
                        0.009976505301892757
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
                        23.48639671771821,
                        3.5221532587463695,
                        7.2484885753097945,
                        2.4151409892316638
                      ],
                      "head_grad_cos": [
                        0.2692010012145929,
                        0.30788143964620085,
                        0.3529587541907553
                      ],
                      "loss_by_route": [
                        1.0094088315963745,
                        1.037251591682434,
                        1.0406461954116821,
                        1.0617061853408813
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011491270735859871,
                        0.01475837382008649,
                        0.013247969676996263,
                        0.014207565458491445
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
                        6.517838798721197,
                        1.0433636960135426,
                        6.7543856240265265,
                        1.4503342466473768
                      ],
                      "head_grad_cos": [
                        0.23636831443822398,
                        0.4356075532008618,
                        0.4537479526540805
                      ],
                      "loss_by_route": [
                        0.547552764415741,
                        0.5346901416778564,
                        0.49778029322624207,
                        0.4950030446052551
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014015821432039388,
                        0.012092506745830178,
                        0.012057204497978091,
                        0.011014523915946484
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
                        8.526856672929473,
                        1.3083042003258694,
                        8.240199611278266,
                        1.326371524142339
                      ],
                      "head_grad_cos": [
                        0.31037455642203843,
                        0.4067500750758928,
                        0.24730461849701635
                      ],
                      "loss_by_route": [
                        0.7869689464569092,
                        0.782524824142456,
                        0.8119287490844727,
                        0.8282194137573242
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015187579765797043,
                        0.015220245288219303,
                        0.013555197569075972,
                        0.012593057079357095
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed5-outer6": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.930893074012874,
                        3.546792424463223,
                        11.476114562136367,
                        3.2379749490744136
                      ],
                      "head_grad_cos": [
                        0.6052819588146716,
                        0.5913481977540196,
                        0.6386772695087879
                      ],
                      "loss_by_route": [
                        1.4485087394714355,
                        1.417044758796692,
                        1.4169588088989258,
                        1.4440853595733643
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01038832007907331,
                        0.010008794721215963,
                        0.010366701986640692,
                        0.009858093224465847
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
                        15.590488450033924,
                        3.119513275459562,
                        9.814200186545687,
                        2.717418085450287
                      ],
                      "head_grad_cos": [
                        0.39070136665876937,
                        0.34592452364191073,
                        0.43570341774572713
                      ],
                      "loss_by_route": [
                        1.0677564144134521,
                        1.06680166721344,
                        1.0856044292449951,
                        1.051609754562378
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.012201575096696615,
                        0.011833322467282414,
                        0.01507315519546637,
                        0.011935050133615732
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
                        7.650077617907775,
                        1.1620959936532413,
                        6.511290490102948,
                        1.5038023021434772
                      ],
                      "head_grad_cos": [
                        0.3634981430470068,
                        0.4229165820003772,
                        0.38406655131133804
                      ],
                      "loss_by_route": [
                        0.5707036852836609,
                        0.5205107927322388,
                        0.6029831171035767,
                        0.5507136583328247
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012849368283923468,
                        0.01155204582028091,
                        0.013722630683332682,
                        0.012505960301496089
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
                        6.9279663794626645,
                        1.1194716584125985,
                        11.266749601608115,
                        1.6448342452749842
                      ],
                      "head_grad_cos": [
                        0.35555357284933264,
                        0.42524164150067123,
                        0.35140912357087734
                      ],
                      "loss_by_route": [
                        0.7576431035995483,
                        0.8857625722885132,
                        0.8925430774688721,
                        0.7849535346031189
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012801603064872324,
                        0.011718494817614555,
                        0.012758028184180148,
                        0.013304850261192769
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed5-outer7": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        8.213062773541843,
                        3.362914217535585,
                        11.380757179345268,
                        3.0326134140698544
                      ],
                      "head_grad_cos": [
                        0.5729450872426376,
                        0.5521343645667719,
                        0.613198037994094
                      ],
                      "loss_by_route": [
                        1.4533967971801758,
                        1.423950433731079,
                        1.4204366207122803,
                        1.44118070602417
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010637766099534929,
                        0.010082528460770845,
                        0.009650085587054491,
                        0.00997295486740768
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
                        10.621290417263879,
                        2.55485751181782,
                        6.305657712208685,
                        2.6751868571112722
                      ],
                      "head_grad_cos": [
                        0.2635527521516284,
                        0.23153904959964727,
                        0.4954014881761758
                      ],
                      "loss_by_route": [
                        1.0946791172027588,
                        1.1174010038375854,
                        1.1186513900756836,
                        1.0433995723724365
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012684437911957502,
                        0.011834327386168297,
                        0.014508805383229628,
                        0.012225990649312735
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
                        6.540815460885254,
                        1.2485504378993784,
                        6.417330426744182,
                        1.3644228844145583
                      ],
                      "head_grad_cos": [
                        0.1925013421976629,
                        0.3068201017093599,
                        0.4440657302275174
                      ],
                      "loss_by_route": [
                        0.6111028790473938,
                        0.5416030883789062,
                        0.5561318397521973,
                        0.582446277141571
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012612215068656951,
                        0.013881766062695533,
                        0.00994205684401095,
                        0.009429960249690339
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
                        8.172741762522802,
                        1.0097335698429608,
                        14.12442157595119,
                        1.992775052627771
                      ],
                      "head_grad_cos": [
                        0.497085116835679,
                        0.5521159949493114,
                        0.3742919954153438
                      ],
                      "loss_by_route": [
                        0.9224777221679688,
                        0.8729814887046814,
                        0.9255622029304504,
                        0.888522744178772
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012950776959769428,
                        0.013609184883534908,
                        0.014277543853674888,
                        0.012053392827510834
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed5-outer8": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        7.775791658043792,
                        3.5817822975000237,
                        11.567151242675683,
                        3.0759768039382496
                      ],
                      "head_grad_cos": [
                        0.6000056436683062,
                        0.5755973405981367,
                        0.6375944667111474
                      ],
                      "loss_by_route": [
                        1.4591909646987915,
                        1.4374206066131592,
                        1.4214160442352295,
                        1.4399278163909912
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010776173323392868,
                        0.010195726994425058,
                        0.009677400812506676,
                        0.010218952782452106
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
                        7.753362775483416,
                        2.2060171058133444,
                        13.343403142622387,
                        3.54182280924228
                      ],
                      "head_grad_cos": [
                        0.41276933739890637,
                        0.42062763331707265,
                        0.3136821680523755
                      ],
                      "loss_by_route": [
                        1.1095280647277832,
                        1.081621766090393,
                        1.1128886938095093,
                        1.0571695566177368
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013894533040001988,
                        0.013391720042875477,
                        0.01190706598572433,
                        0.010504788253456354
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
                        6.072638147223535,
                        1.2970178984488991,
                        8.087474252935646,
                        1.3853339590636895
                      ],
                      "head_grad_cos": [
                        0.3921707719825729,
                        0.3404222016230463,
                        0.4338389124439768
                      ],
                      "loss_by_route": [
                        0.5676699876785278,
                        0.5037901401519775,
                        0.5965667963027954,
                        0.5526143312454224
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012116681260522455,
                        0.012912517529912293,
                        0.0126334380456683,
                        0.01242422079667449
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
                        8.915891741775377,
                        0.9990750413232723,
                        16.428239971706905,
                        2.183600796540626
                      ],
                      "head_grad_cos": [
                        0.48190791969134145,
                        0.605776408270738,
                        0.4998335885261587
                      ],
                      "loss_by_route": [
                        0.9146852493286133,
                        0.9063910245895386,
                        0.9010561108589172,
                        0.812364935874939
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013427660334855318,
                        0.014423617394641042,
                        0.01350950263440609,
                        0.0116184348880779
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed3-outer0": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.8208068609237671,
                        0.4614543616771698,
                        0.31196728348731995
                      ],
                      "group_within_grad_l2": [
                        5.341366253751547,
                        3.5080301288407783,
                        6.139061773992276,
                        2.2673600222577197
                      ],
                      "head_grad_cos": [
                        0.46067705005302767,
                        0.5498652595199758,
                        0.40961386739654637
                      ],
                      "loss_by_route": [
                        1.3516530990600586,
                        1.362202763557434,
                        1.3379285335540771,
                        1.389280080795288
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011449883109889925,
                        0.010394993238151073,
                        0.01003317884169519,
                        0.011468197917565703
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6604750752449036,
                        0.5560757517814636,
                        0.3383634388446808
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.0143784284591675,
                        0.5710136294364929,
                        0.4719570279121399
                      ],
                      "group_within_grad_l2": [
                        2.34000426323452,
                        1.9860760688925916,
                        4.646678485641844,
                        2.3044606985070573
                      ],
                      "head_grad_cos": [
                        0.34335390436551927,
                        0.5039170167084674,
                        -0.32273723522464814
                      ],
                      "loss_by_route": [
                        1.1541087627410889,
                        1.1655590534210205,
                        1.142226219177246,
                        1.2077369689941406
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010609090328216553,
                        0.010223757475614548,
                        0.012862378149293363,
                        0.013037793280091137
                      ]
                    },
                    {
                      "affine_l2": [
                        6.048130989074707,
                        4.424180030822754,
                        2.972918748855591
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.9449920654296875,
                        0.7682939767837524,
                        0.6590413451194763
                      ],
                      "group_within_grad_l2": [
                        6.262932180620778,
                        1.3069854625821036,
                        7.463673008168615,
                        1.5111004781474804
                      ],
                      "head_grad_cos": [
                        0.13339453265527815,
                        0.19194534239219663,
                        0.1768232840870191
                      ],
                      "loss_by_route": [
                        0.8272089958190918,
                        0.9309449195861816,
                        0.8294640183448792,
                        0.8786513805389404
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.014456171949859709,
                        0.014977631653891876,
                        0.014307526362244971,
                        0.014583146268705605
                      ]
                    },
                    {
                      "affine_l2": [
                        7.773558139801025,
                        6.116789817810059,
                        4.831573963165283
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.9616185426712036,
                        0.5799478888511658,
                        0.6033244132995605
                      ],
                      "group_within_grad_l2": [
                        4.558736822546097,
                        0.8930374187350765,
                        6.297420742688888,
                        0.871910701354165
                      ],
                      "head_grad_cos": [
                        0.28290875214865213,
                        0.33728404543464613,
                        -0.008293695505043297
                      ],
                      "loss_by_route": [
                        0.7651134133338928,
                        0.8424732685089111,
                        0.6933375000953674,
                        1.0068554878234863
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014455037075094879,
                        0.013132962572854012,
                        0.013922243379056454,
                        0.01380555955984164
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed3-outer1": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.855262815952301,
                        0.48662909865379333,
                        0.3195597231388092
                      ],
                      "group_within_grad_l2": [
                        4.719614905535373,
                        3.5062284084033326,
                        5.985935436463529,
                        2.2036427630855373
                      ],
                      "head_grad_cos": [
                        0.41438317825603194,
                        0.5236625889493404,
                        0.43346010372687677
                      ],
                      "loss_by_route": [
                        1.3631389141082764,
                        1.3694605827331543,
                        1.339129090309143,
                        1.3868389129638672
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009828274371102452,
                        0.010467474814504385,
                        0.010147648630663753,
                        0.01165659911930561
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6698927283287048,
                        0.5216963291168213,
                        0.3143833577632904
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.9584436416625977,
                        0.5518314838409424,
                        0.4734323024749756
                      ],
                      "group_within_grad_l2": [
                        3.024912545968449,
                        2.008316425465833,
                        4.658738641693813,
                        2.374574663808506
                      ],
                      "head_grad_cos": [
                        0.3652654847827569,
                        0.5517382706782489,
                        -0.3355263030738458
                      ],
                      "loss_by_route": [
                        1.1223808526992798,
                        1.159419059753418,
                        1.1031229496002197,
                        1.1390258073806763
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.011780672241002321,
                        0.01128339720889926,
                        0.012760845478624105,
                        0.013358153402805328
                      ]
                    },
                    {
                      "affine_l2": [
                        5.149925231933594,
                        4.179657936096191,
                        2.405999183654785
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.8146247267723083,
                        0.7148427963256836,
                        0.6518529653549194
                      ],
                      "group_within_grad_l2": [
                        6.784239865915513,
                        1.5202494972683411,
                        9.529958354885835,
                        1.6103883693534229
                      ],
                      "head_grad_cos": [
                        0.24933442956339225,
                        0.2614246374689474,
                        0.21891836264470385
                      ],
                      "loss_by_route": [
                        0.756609320640564,
                        0.9099206328392029,
                        0.8186595439910889,
                        0.9036461114883423
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012811792956199497,
                        0.014925239083822817,
                        0.015125091988011263,
                        0.015500816687563201
                      ]
                    },
                    {
                      "affine_l2": [
                        6.684355735778809,
                        5.936272621154785,
                        3.9943490028381348
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.8761119842529297,
                        0.5339375138282776,
                        0.6136661767959595
                      ],
                      "group_within_grad_l2": [
                        5.717963196947683,
                        1.1949245323311455,
                        7.339331513070156,
                        1.0247020992291138
                      ],
                      "head_grad_cos": [
                        0.4635653990691051,
                        0.44393872493040654,
                        -0.02934146960101498
                      ],
                      "loss_by_route": [
                        0.8164384365081787,
                        0.6325293779373169,
                        0.6889333128929138,
                        0.9041079878807068
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01550766928237124,
                        0.012073290185071528,
                        0.014207830652594566,
                        0.013985241937916726
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed3-outer2": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.8327701091766357,
                        0.47388720512390137,
                        0.3154623806476593
                      ],
                      "group_within_grad_l2": [
                        5.139728432948523,
                        3.7062750356018044,
                        6.823368761374586,
                        2.1287250481198834
                      ],
                      "head_grad_cos": [
                        0.450314996642424,
                        0.5541441337996195,
                        0.46020933869059577
                      ],
                      "loss_by_route": [
                        1.365362524986267,
                        1.3763172626495361,
                        1.3537466526031494,
                        1.392728328704834
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009873288916423917,
                        0.010383524699136615,
                        0.010160078527405858,
                        0.01163317495957017
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7182703018188477,
                        0.536787211894989,
                        0.3204379081726074
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.9910928606987,
                        0.5671912431716919,
                        0.48114296793937683
                      ],
                      "group_within_grad_l2": [
                        3.0753037852555303,
                        2.083295401363926,
                        3.69022216043263,
                        2.4206716452241164
                      ],
                      "head_grad_cos": [
                        0.35362873405987105,
                        0.5483352030704851,
                        -0.26891894170835806
                      ],
                      "loss_by_route": [
                        1.1846387386322021,
                        1.2117512226104736,
                        1.207162618637085,
                        1.1845519542694092
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01174385379999876,
                        0.010189172811806202,
                        0.012296752538532019,
                        0.011590400012210011
                      ]
                    },
                    {
                      "affine_l2": [
                        6.205586910247803,
                        4.677805423736572,
                        2.710758686065674
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.9514474868774414,
                        0.7397083640098572,
                        0.6611229181289673
                      ],
                      "group_within_grad_l2": [
                        6.273310515248063,
                        1.5150672230928188,
                        8.337070673917001,
                        1.7169058478419306
                      ],
                      "head_grad_cos": [
                        0.19802173946098567,
                        0.2702023343358913,
                        0.14992279114720564
                      ],
                      "loss_by_route": [
                        0.9505008459091187,
                        0.9631522297859192,
                        0.9400928616523743,
                        0.9454163312911987
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014714777935296297,
                        0.014613583669415675,
                        0.015491839196329238,
                        0.014160444792651106
                      ]
                    },
                    {
                      "affine_l2": [
                        7.719987869262695,
                        6.40873908996582,
                        4.062140941619873
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.9613077640533447,
                        0.5663621425628662,
                        0.6243037581443787
                      ],
                      "group_within_grad_l2": [
                        6.026545047674752,
                        0.9247325376646458,
                        7.1618810776345,
                        0.9983435041719785
                      ],
                      "head_grad_cos": [
                        0.3422501304659431,
                        0.45935836150564535,
                        0.052965978276749245
                      ],
                      "loss_by_route": [
                        0.7306912541389465,
                        0.8647514581680298,
                        0.7850574254989624,
                        0.9072468876838684
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012359387474134564,
                        0.013522435678169131,
                        0.01360297406790778,
                        0.0133648653900309
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed3-outer3": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.835452139377594,
                        0.46602341532707214,
                        0.31520217657089233
                      ],
                      "group_within_grad_l2": [
                        4.784351683847475,
                        3.57499636270095,
                        6.800477943253627,
                        2.124741624838247
                      ],
                      "head_grad_cos": [
                        0.4255106110134075,
                        0.5399106820941937,
                        0.4562568118455182
                      ],
                      "loss_by_route": [
                        1.365863561630249,
                        1.3742830753326416,
                        1.3401575088500977,
                        1.3876186609268188
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009835299686528742,
                        0.010338583728298545,
                        0.010127604240551591,
                        0.011589791858568788
                      ]
                    },
                    {
                      "affine_l2": [
                        0.653616726398468,
                        0.5010813474655151,
                        0.31026411056518555
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.961818277835846,
                        0.5449719429016113,
                        0.46533581614494324
                      ],
                      "group_within_grad_l2": [
                        3.6530087543158354,
                        1.992826184143789,
                        4.3862051614843,
                        2.392512636554864
                      ],
                      "head_grad_cos": [
                        0.38547956653631027,
                        0.5547308757958146,
                        -0.27096980687335187
                      ],
                      "loss_by_route": [
                        1.1236745119094849,
                        1.1647984981536865,
                        1.1490542888641357,
                        1.1479750871658325
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01151397341163829,
                        0.01111389766447246,
                        0.011815378908067942,
                        0.012847467325627804
                      ]
                    },
                    {
                      "affine_l2": [
                        6.145561218261719,
                        4.806478977203369,
                        2.8059773445129395
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.9530521035194397,
                        0.7658326625823975,
                        0.628125786781311
                      ],
                      "group_within_grad_l2": [
                        7.190498155177981,
                        1.716022817065466,
                        8.63579301708016,
                        1.5025599035594035
                      ],
                      "head_grad_cos": [
                        0.16449441010892868,
                        0.30516172249724866,
                        0.3454266488369495
                      ],
                      "loss_by_route": [
                        0.855618953704834,
                        1.0385689735412598,
                        0.8774120807647705,
                        1.0135549306869507
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01520665385760367,
                        0.015086956904269755,
                        0.01451911927870242,
                        0.013599972538941074
                      ]
                    },
                    {
                      "affine_l2": [
                        7.67712926864624,
                        6.272111892700195,
                        4.232632637023926
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        1.006716012954712,
                        0.5565934181213379,
                        0.5899892449378967
                      ],
                      "group_within_grad_l2": [
                        5.049349129941413,
                        0.9712997951292925,
                        5.368390689994574,
                        1.0119748123727423
                      ],
                      "head_grad_cos": [
                        0.28253406416774035,
                        0.4859824942336136,
                        0.023849478809272677
                      ],
                      "loss_by_route": [
                        0.6914540529251099,
                        0.7415595054626465,
                        0.6718218326568604,
                        0.8347055912017822
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01416507680551149,
                        0.011976568726822734,
                        0.01333811860968126,
                        0.013720833696424961
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed3-outer4": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.837482750415802,
                        0.4733112156391144,
                        0.31079044938087463
                      ],
                      "group_within_grad_l2": [
                        4.945431946988366,
                        3.5475834000868907,
                        6.616730692811481,
                        2.141570367445715
                      ],
                      "head_grad_cos": [
                        0.4365868707778918,
                        0.5406184665397589,
                        0.4552024492150806
                      ],
                      "loss_by_route": [
                        1.3673222064971924,
                        1.3669859170913696,
                        1.3518977165222168,
                        1.3878226280212402
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009829419082961977,
                        0.010363812791183591,
                        0.010089697083458304,
                        0.01157258334569633
                      ]
                    },
                    {
                      "affine_l2": [
                        0.5925928950309753,
                        0.5022004842758179,
                        0.31130096316337585
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.9404968023300171,
                        0.5462475419044495,
                        0.3987967371940613
                      ],
                      "group_within_grad_l2": [
                        3.57338603134702,
                        2.176318726879319,
                        4.534843591007959,
                        2.525019991123535
                      ],
                      "head_grad_cos": [
                        0.40835674653765425,
                        0.519025280152903,
                        -0.16174977197002244
                      ],
                      "loss_by_route": [
                        1.1437002420425415,
                        1.1982438564300537,
                        1.156860113143921,
                        1.187687873840332
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010854643769562244,
                        0.011469869408756495,
                        0.012318451423197985,
                        0.01194421760737896
                      ]
                    },
                    {
                      "affine_l2": [
                        4.591200351715088,
                        3.831291675567627,
                        2.4097208976745605
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.7808697819709778,
                        0.6725257635116577,
                        0.6357598900794983
                      ],
                      "group_within_grad_l2": [
                        6.605904511431256,
                        1.4376174489889308,
                        6.931146359295592,
                        1.6108219324925508
                      ],
                      "head_grad_cos": [
                        0.23643995273736615,
                        0.40222331010527596,
                        0.2054091324865367
                      ],
                      "loss_by_route": [
                        0.8413304090499878,
                        0.9827442169189453,
                        0.8267087936401367,
                        0.8753008842468262
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015246651455527171,
                        0.014118554070591927,
                        0.014536047383444384,
                        0.015133435605093837
                      ]
                    },
                    {
                      "affine_l2": [
                        6.038971424102783,
                        5.4622955322265625,
                        3.8850202560424805
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.8593408465385437,
                        0.5393469929695129,
                        0.6287376284599304
                      ],
                      "group_within_grad_l2": [
                        5.2837751787771285,
                        0.944072361303975,
                        5.541148288924339,
                        0.9223508445035122
                      ],
                      "head_grad_cos": [
                        0.3194514785511602,
                        0.4825050381496549,
                        -0.035382790122974905
                      ],
                      "loss_by_route": [
                        0.7222601175308228,
                        0.6885585784912109,
                        0.679206132888794,
                        0.8150992393493652
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01440587779507041,
                        0.014022748684510589,
                        0.014355567778693512,
                        0.01333931041881442
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed3-outer5": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.835284948348999,
                        0.4621058404445648,
                        0.31799811124801636
                      ],
                      "group_within_grad_l2": [
                        5.438811963767078,
                        3.7334844819901574,
                        6.294139585133788,
                        2.284053075424157
                      ],
                      "head_grad_cos": [
                        0.4561061949455648,
                        0.5769425505860897,
                        0.4723254597315869
                      ],
                      "loss_by_route": [
                        1.375028371810913,
                        1.3607521057128906,
                        1.35884690284729,
                        1.384714126586914
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009935556445270777,
                        0.011172524187713861,
                        0.010246860329061747,
                        0.0117540352512151
                      ]
                    },
                    {
                      "affine_l2": [
                        0.5568355917930603,
                        0.45414188504219055,
                        0.3211856484413147
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.9666452407836914,
                        0.5401571393013,
                        0.44175273180007935
                      ],
                      "group_within_grad_l2": [
                        3.6328492660729585,
                        1.9464019603028622,
                        3.764893993437814,
                        2.2372770305415934
                      ],
                      "head_grad_cos": [
                        0.2993642482061346,
                        0.5126027346787989,
                        -0.11835039334208489
                      ],
                      "loss_by_route": [
                        1.1215124130249023,
                        1.1679335832595825,
                        1.1142017841339111,
                        1.1570897102355957
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011895942036062479,
                        0.010796816786751151,
                        0.01182651286944747,
                        0.013339146971702576
                      ]
                    },
                    {
                      "affine_l2": [
                        5.737489223480225,
                        4.992166519165039,
                        2.33902907371521
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.8488315939903259,
                        0.7301162481307983,
                        0.6931732296943665
                      ],
                      "group_within_grad_l2": [
                        7.095576849132839,
                        1.3571509178633534,
                        10.397917649691935,
                        1.5464912259911878
                      ],
                      "head_grad_cos": [
                        0.11433127685882262,
                        0.25312664649924976,
                        0.13107912958146492
                      ],
                      "loss_by_route": [
                        0.702968955039978,
                        1.0082820653915405,
                        0.836035430431366,
                        0.8452050685882568
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01241160836070776,
                        0.015569152135384456,
                        0.012900760280899704,
                        0.013054955343250185
                      ]
                    },
                    {
                      "affine_l2": [
                        7.628266334533691,
                        6.517208099365234,
                        3.8003783226013184
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.8859638571739197,
                        0.5580344796180725,
                        0.6100931763648987
                      ],
                      "group_within_grad_l2": [
                        10.780485323756128,
                        0.901001840222294,
                        7.996932208776129,
                        0.9484359904008296
                      ],
                      "head_grad_cos": [
                        0.29532113901037416,
                        0.30648900239274574,
                        0.08585595381111868
                      ],
                      "loss_by_route": [
                        0.655518114566803,
                        0.6509900689125061,
                        0.7106997966766357,
                        0.8406060934066772
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012452929746359587,
                        0.013748537050560117,
                        0.0131364117260091,
                        0.013540028361603618
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed3-outer6": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.8328083753585815,
                        0.46232128143310547,
                        0.3165031969547272
                      ],
                      "group_within_grad_l2": [
                        5.17512858704364,
                        3.667148872345149,
                        6.2467714380100405,
                        2.1209641360886504
                      ],
                      "head_grad_cos": [
                        0.4357129790934223,
                        0.5635012031818559,
                        0.445595284088686
                      ],
                      "loss_by_route": [
                        1.381305456161499,
                        1.368018388748169,
                        1.364219069480896,
                        1.389501929283142
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009916423121467233,
                        0.011149537283927202,
                        0.010425444692373276,
                        0.011702741263434291
                      ]
                    },
                    {
                      "affine_l2": [
                        0.620269775390625,
                        0.4506654143333435,
                        0.31100741028785706
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.007763147354126,
                        0.5681989192962646,
                        0.4151661694049835
                      ],
                      "group_within_grad_l2": [
                        3.140594255745322,
                        1.7707740545185706,
                        5.083709891302827,
                        2.288862359579725
                      ],
                      "head_grad_cos": [
                        0.18138321196609836,
                        0.46333935748687366,
                        -0.056024015953059315
                      ],
                      "loss_by_route": [
                        1.1179451942443848,
                        1.1943087577819824,
                        1.1587822437286377,
                        1.1702643632888794
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011051067616790533,
                        0.01129230484366417,
                        0.012265761848539114,
                        0.012959751911694184
                      ]
                    },
                    {
                      "affine_l2": [
                        4.812244892120361,
                        4.453035354614258,
                        2.486293077468872
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.8072164058685303,
                        0.7534565925598145,
                        0.6728044748306274
                      ],
                      "group_within_grad_l2": [
                        4.9198511405578556,
                        1.2969223701464287,
                        7.0469699112439,
                        1.545174352688039
                      ],
                      "head_grad_cos": [
                        0.2867554738972477,
                        0.27516154613770194,
                        0.15738086216200733
                      ],
                      "loss_by_route": [
                        0.7952297925949097,
                        0.9885193705558777,
                        0.8328598737716675,
                        0.8306959271430969
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.014638977707363665,
                        0.014773000730201602,
                        0.01314574759453535,
                        0.011804224457591772
                      ]
                    },
                    {
                      "affine_l2": [
                        6.0268874168396,
                        5.963197708129883,
                        4.232988357543945
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.9414349794387817,
                        0.5479621887207031,
                        0.6033573150634766
                      ],
                      "group_within_grad_l2": [
                        4.304557424057673,
                        1.1863255725016812,
                        5.836358990673512,
                        0.9565628951627441
                      ],
                      "head_grad_cos": [
                        0.39585495279686844,
                        0.522387080361373,
                        -0.11443847237252042
                      ],
                      "loss_by_route": [
                        0.7748863697052002,
                        0.7458919286727905,
                        0.7735267877578735,
                        0.9106175303459167
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012535174610093236,
                        0.01385152674629353,
                        0.013797768391668797,
                        0.014040375361219049
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed3-outer7": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.8689377307891846,
                        0.46233442425727844,
                        0.31240004301071167
                      ],
                      "group_within_grad_l2": [
                        5.691582115956643,
                        3.844830263180129,
                        6.513385299641009,
                        2.145068374810812
                      ],
                      "head_grad_cos": [
                        0.4595926623105767,
                        0.5814896503749571,
                        0.4451995594900836
                      ],
                      "loss_by_route": [
                        1.3963572978973389,
                        1.3692119121551514,
                        1.3800022602081299,
                        1.412528157234192
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010214551817625761,
                        0.011183146852999926,
                        0.010448080720379949,
                        0.011770296143367887
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7095200419425964,
                        0.5375936627388,
                        0.34550681710243225
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.0034074783325195,
                        0.5946457386016846,
                        0.4096394181251526
                      ],
                      "group_within_grad_l2": [
                        3.524720225885156,
                        1.9230145187811898,
                        4.4181475532521155,
                        2.533808561191811
                      ],
                      "head_grad_cos": [
                        0.14546762443557945,
                        0.4198745968161171,
                        0.0047977075000700704
                      ],
                      "loss_by_route": [
                        1.193353533744812,
                        1.2528674602508545,
                        1.2067055702209473,
                        1.2838759422302246
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013189570046961308,
                        0.010553010739386082,
                        0.011173082748427987,
                        0.013769048266112804
                      ]
                    },
                    {
                      "affine_l2": [
                        5.665889739990234,
                        4.574717044830322,
                        2.4758431911468506
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.8943220973014832,
                        0.7792104482650757,
                        0.6784376502037048
                      ],
                      "group_within_grad_l2": [
                        4.921783723627844,
                        1.0510668317547236,
                        7.975862695875745,
                        1.427631073151451
                      ],
                      "head_grad_cos": [
                        0.10358032590536502,
                        0.26436156205706624,
                        0.04006124303268965
                      ],
                      "loss_by_route": [
                        0.7575164437294006,
                        1.0012531280517578,
                        0.9073100090026855,
                        0.9546817541122437
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013053799280896783,
                        0.014998062106315047,
                        0.015044386498630047,
                        0.014313983905594796
                      ]
                    },
                    {
                      "affine_l2": [
                        7.149624824523926,
                        6.221135139465332,
                        3.7996203899383545
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.9873337745666504,
                        0.6101357936859131,
                        0.6032857298851013
                      ],
                      "group_within_grad_l2": [
                        6.764455788568096,
                        1.0664354223102828,
                        5.784895173035815,
                        0.7718776824333342
                      ],
                      "head_grad_cos": [
                        0.2804334761161743,
                        0.401679879057418,
                        -0.09447939592951306
                      ],
                      "loss_by_route": [
                        0.7221124172210693,
                        0.7633113861083984,
                        0.7154046297073364,
                        0.8474917411804199
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011817570310086012,
                        0.013542152009904385,
                        0.012407700531184673,
                        0.014022811821632786
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed3-outer8": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.8790855407714844,
                        0.45963791012763977,
                        0.316680908203125
                      ],
                      "group_within_grad_l2": [
                        6.36006422809688,
                        3.6667436693143665,
                        6.186323520715686,
                        2.3088990652851002
                      ],
                      "head_grad_cos": [
                        0.47151710262594465,
                        0.5908971464819498,
                        0.42418686032615455
                      ],
                      "loss_by_route": [
                        1.4003270864486694,
                        1.3735228776931763,
                        1.3766489028930664,
                        1.4177861213684082
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.010220374912023544,
                        0.011249390779994428,
                        0.01068248925730586,
                        0.010209998115897179
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6757097244262695,
                        0.5802883505821228,
                        0.312253475189209
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.0737817287445068,
                        0.6018161773681641,
                        0.45661041140556335
                      ],
                      "group_within_grad_l2": [
                        2.772581358680932,
                        2.083987892129558,
                        4.720485676299019,
                        2.423064964065995
                      ],
                      "head_grad_cos": [
                        0.15296594720149506,
                        0.4265972042472528,
                        -0.05878172478929993
                      ],
                      "loss_by_route": [
                        1.1659703254699707,
                        1.2632129192352295,
                        1.1938031911849976,
                        1.2443370819091797
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012646292801946402,
                        0.011764780152589083,
                        0.01058392389677465,
                        0.013142226031050086
                      ]
                    },
                    {
                      "affine_l2": [
                        5.2899370193481445,
                        4.415813446044922,
                        2.4546706676483154
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.9905899167060852,
                        0.7875747680664062,
                        0.7059618234634399
                      ],
                      "group_within_grad_l2": [
                        5.4985566073574486,
                        1.3865902995298818,
                        7.03497934127736,
                        1.2082778350924281
                      ],
                      "head_grad_cos": [
                        0.033856418252787644,
                        0.27169214725426233,
                        0.14627843551077024
                      ],
                      "loss_by_route": [
                        0.8431143760681152,
                        0.9760744571685791,
                        0.942109227180481,
                        0.906000018119812
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01299812935758382,
                        0.014883294687024318,
                        0.015242844048771076,
                        0.013608592649688944
                      ]
                    },
                    {
                      "affine_l2": [
                        6.76596736907959,
                        5.777591705322266,
                        3.806015968322754
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.9568686485290527,
                        0.7911557555198669,
                        0.7203130722045898
                      ],
                      "group_within_grad_l2": [
                        4.964604526261042,
                        1.0950192094417597,
                        6.037954823418911,
                        0.8148607466716339
                      ],
                      "head_grad_cos": [
                        0.16039664094526448,
                        0.31945702843019486,
                        -0.13448768625784185
                      ],
                      "loss_by_route": [
                        0.7709704041481018,
                        0.7547101378440857,
                        0.7570813894271851,
                        0.8197365403175354
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013501864075806225,
                        0.012967434373422293,
                        0.015107821091078222,
                        0.014558549737557769
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed5-outer0": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.8790112137794495,
                        0.4578417241573334,
                        0.35768210887908936
                      ],
                      "group_within_grad_l2": [
                        4.273862147935409,
                        2.5533381395704757,
                        6.5175928249489665,
                        2.3366097669895822
                      ],
                      "head_grad_cos": [
                        0.27771253506232274,
                        0.4398662800795078,
                        0.38063018425722295
                      ],
                      "loss_by_route": [
                        1.4456391334533691,
                        1.4065967798233032,
                        1.4108998775482178,
                        1.4191367626190186
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010035064537078142,
                        0.010505471844226122,
                        0.010145819280296564,
                        0.010042928624898195
                      ]
                    },
                    {
                      "affine_l2": [
                        0.643451988697052,
                        0.5635700225830078,
                        0.278232604265213
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.0531200170516968,
                        0.6229846477508545,
                        0.4414830505847931
                      ],
                      "group_within_grad_l2": [
                        2.920694659082292,
                        2.2410391076712375,
                        4.833148661602835,
                        1.7032389036660847
                      ],
                      "head_grad_cos": [
                        0.1012639786921116,
                        0.32841817164595927,
                        0.33262512320610205
                      ],
                      "loss_by_route": [
                        1.143690586090088,
                        1.1174757480621338,
                        1.0963959693908691,
                        1.1579256057739258
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011023007333278656,
                        0.010561243165284395,
                        0.01193777285516262,
                        0.012557366862893105
                      ]
                    },
                    {
                      "affine_l2": [
                        5.619059085845947,
                        4.411396026611328,
                        2.723419666290283
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.8927978873252869,
                        0.7415265440940857,
                        0.6686991453170776
                      ],
                      "group_within_grad_l2": [
                        4.696610892143872,
                        1.0805518624646253,
                        8.27008623069643,
                        1.5236878625382235
                      ],
                      "head_grad_cos": [
                        0.23534745703236903,
                        0.22928882319459665,
                        0.1647182212655624
                      ],
                      "loss_by_route": [
                        0.8926919102668762,
                        0.9846054315567017,
                        0.9751416444778442,
                        0.8812280893325806
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.015071589965373278,
                        0.01555162062868476,
                        0.015582452157104854,
                        0.013853142969310284
                      ]
                    },
                    {
                      "affine_l2": [
                        6.9851765632629395,
                        5.829427242279053,
                        4.168766498565674
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.836344301700592,
                        0.7387053370475769,
                        0.7550668120384216
                      ],
                      "group_within_grad_l2": [
                        5.579143772592668,
                        0.977014945575774,
                        8.568289767858058,
                        1.2542306599328088
                      ],
                      "head_grad_cos": [
                        0.11296941634990904,
                        0.1768114593186062,
                        0.0015196573858783091
                      ],
                      "loss_by_route": [
                        0.8062130212783813,
                        0.914840042591095,
                        0.7574588060379028,
                        1.0346970558166504
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014911105070495978,
                        0.014307560108136386,
                        0.013964146608486772,
                        0.015553059805824887
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed5-outer1": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.8905062675476074,
                        0.47527074813842773,
                        0.3560071587562561
                      ],
                      "group_within_grad_l2": [
                        4.614521821103952,
                        2.4759649341210954,
                        6.590979507666485,
                        2.3569472594493766
                      ],
                      "head_grad_cos": [
                        0.25792619411500617,
                        0.41514013670041244,
                        0.374938511982954
                      ],
                      "loss_by_route": [
                        1.4521205425262451,
                        1.4000674486160278,
                        1.4177241325378418,
                        1.4191539287567139
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010005977470427752,
                        0.010479569202288985,
                        0.010112701682373881,
                        0.010017326567322016
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6362671852111816,
                        0.5146202445030212,
                        0.28567197918891907
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.9382372498512268,
                        0.5724321007728577,
                        0.44248518347740173
                      ],
                      "group_within_grad_l2": [
                        2.5978639783541766,
                        2.012538536835407,
                        5.536018753957804,
                        1.6887481461309022
                      ],
                      "head_grad_cos": [
                        0.16136988211075146,
                        0.3056477703202397,
                        0.25682851388754224
                      ],
                      "loss_by_route": [
                        1.0969126224517822,
                        1.0739542245864868,
                        1.0509727001190186,
                        1.0836116075515747
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010586446151137352,
                        0.010948660550639033,
                        0.011820947751402855,
                        0.012405040441080928
                      ]
                    },
                    {
                      "affine_l2": [
                        4.8402557373046875,
                        3.8253443241119385,
                        2.4022727012634277
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.7323501706123352,
                        0.6299782991409302,
                        0.6931865811347961
                      ],
                      "group_within_grad_l2": [
                        5.0252167394016265,
                        0.9996305627899966,
                        6.909576424981953,
                        1.1701426062549558
                      ],
                      "head_grad_cos": [
                        0.14104834460557442,
                        0.1955383092833275,
                        0.024677971361962148
                      ],
                      "loss_by_route": [
                        0.7227542400360107,
                        0.7466082572937012,
                        0.8131701946258545,
                        0.7873299717903137
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015071603935211897,
                        0.015403291705297306,
                        0.015600215860104072,
                        0.015543420193353086
                      ]
                    },
                    {
                      "affine_l2": [
                        5.845207214355469,
                        5.108649253845215,
                        3.840888261795044
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.6758155226707458,
                        0.6222299337387085,
                        0.7823765277862549
                      ],
                      "group_within_grad_l2": [
                        6.199660204666502,
                        0.8851312757871361,
                        10.152559061581051,
                        1.3715746881701578
                      ],
                      "head_grad_cos": [
                        0.35341633737309586,
                        0.34265917073238683,
                        0.12147911190810062
                      ],
                      "loss_by_route": [
                        0.8552792072296143,
                        0.8535469770431519,
                        0.7875422835350037,
                        0.875619649887085
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014330851729027927,
                        0.014207818021532148,
                        0.013452863786369562,
                        0.014814701862633228
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed5-outer2": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.8884322643280029,
                        0.47461163997650146,
                        0.35481858253479004
                      ],
                      "group_within_grad_l2": [
                        5.110233051574434,
                        2.600181535698526,
                        7.872390757778919,
                        2.302960441080576
                      ],
                      "head_grad_cos": [
                        0.27509530636244056,
                        0.43884030649700567,
                        0.3560848685957653
                      ],
                      "loss_by_route": [
                        1.4468998908996582,
                        1.3965237140655518,
                        1.4190056324005127,
                        1.4050586223602295
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010007691103965044,
                        0.010130969574674964,
                        0.010110351722687483,
                        0.010000025853514671
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6102057099342346,
                        0.4689733386039734,
                        0.2737157344818115
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.0635708570480347,
                        0.6486600041389465,
                        0.5203275680541992
                      ],
                      "group_within_grad_l2": [
                        2.46114478189702,
                        1.597750336342009,
                        3.9978173842979774,
                        1.685470338138326
                      ],
                      "head_grad_cos": [
                        0.02197510568457882,
                        0.1776726144277015,
                        0.08814273761475043
                      ],
                      "loss_by_route": [
                        1.1359951496124268,
                        1.12599515914917,
                        1.079969882965088,
                        1.1202651262283325
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010719526733737439,
                        0.010273198829963803,
                        0.011362236924469471,
                        0.011249239323660731
                      ]
                    },
                    {
                      "affine_l2": [
                        5.031074047088623,
                        4.134058475494385,
                        2.594978094100952
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.85117107629776,
                        0.7288278341293335,
                        0.7277786135673523
                      ],
                      "group_within_grad_l2": [
                        5.8048019586323285,
                        0.9312504707141254,
                        8.038463127475218,
                        1.7225132907725158
                      ],
                      "head_grad_cos": [
                        0.23251193098146228,
                        0.27215442717196064,
                        0.202135469769682
                      ],
                      "loss_by_route": [
                        0.7580342888832092,
                        0.8912700414657593,
                        0.8313555717468262,
                        0.957566499710083
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013008592184633017,
                        0.01524621807038784,
                        0.01525624173518736,
                        0.014982027933001518
                      ]
                    },
                    {
                      "affine_l2": [
                        6.3358917236328125,
                        5.664638519287109,
                        3.939572334289551
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.8101069331169128,
                        0.7166266441345215,
                        0.7702485918998718
                      ],
                      "group_within_grad_l2": [
                        6.331241677279704,
                        0.8079441548445423,
                        7.914266063228456,
                        1.1915537786731076
                      ],
                      "head_grad_cos": [
                        0.1658008815633839,
                        0.21588132872076482,
                        0.04981027940459046
                      ],
                      "loss_by_route": [
                        0.9640822410583496,
                        0.9532079100608826,
                        0.9615237712860107,
                        1.0151129961013794
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015123073870199732,
                        0.013719919137656689,
                        0.014421328844036907,
                        0.015159698930801824
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed5-outer3": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.8939937353134155,
                        0.46950745582580566,
                        0.35196587443351746
                      ],
                      "group_within_grad_l2": [
                        5.495643852845879,
                        2.6943655802432644,
                        7.967732202422126,
                        2.3670055621148283
                      ],
                      "head_grad_cos": [
                        0.3394731719519465,
                        0.4552332504592005,
                        0.3634625277200052
                      ],
                      "loss_by_route": [
                        1.4459764957427979,
                        1.4049605131149292,
                        1.4257915019989014,
                        1.4046051502227783
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010072155855596066,
                        0.010100719518959522,
                        0.010107727721333504,
                        0.00998663972131908
                      ]
                    },
                    {
                      "affine_l2": [
                        0.5794384479522705,
                        0.469463050365448,
                        0.26607373356819153
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.0269712209701538,
                        0.7701102495193481,
                        0.45390063524246216
                      ],
                      "group_within_grad_l2": [
                        6.470967098510716,
                        2.203774782915824,
                        6.43455973418798,
                        1.9069182696550668
                      ],
                      "head_grad_cos": [
                        0.018279388178325882,
                        0.12295009751975379,
                        0.08526200143166655
                      ],
                      "loss_by_route": [
                        1.083660364151001,
                        1.1070550680160522,
                        1.0535203218460083,
                        1.1413602828979492
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011379814008250833,
                        0.01354931710739038,
                        0.011818207612122933,
                        0.010456757619976997
                      ]
                    },
                    {
                      "affine_l2": [
                        5.964805603027344,
                        4.392452716827393,
                        2.838772773742676
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.9022674560546875,
                        0.7239183783531189,
                        0.6395487785339355
                      ],
                      "group_within_grad_l2": [
                        4.850594387283324,
                        0.9007037881473107,
                        6.613663120999939,
                        1.426530104340535
                      ],
                      "head_grad_cos": [
                        0.1714712417086663,
                        0.2829192200659965,
                        0.23891687998518385
                      ],
                      "loss_by_route": [
                        0.779909074306488,
                        0.8305597901344299,
                        0.8830527067184448,
                        0.8014140129089355
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.014724542968906462,
                        0.015449861995875835,
                        0.01548564137192443,
                        0.015394181478768587
                      ]
                    },
                    {
                      "affine_l2": [
                        7.232222080230713,
                        5.749368190765381,
                        4.265364170074463
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.8326798677444458,
                        0.6660446524620056,
                        0.6989150047302246
                      ],
                      "group_within_grad_l2": [
                        5.870008863675759,
                        0.9620247311802615,
                        8.870739487517445,
                        1.2106471465550597
                      ],
                      "head_grad_cos": [
                        0.19267298507902206,
                        0.35762533975372657,
                        0.003977388709392661
                      ],
                      "loss_by_route": [
                        1.0098145008087158,
                        0.7776660323143005,
                        0.8106193542480469,
                        1.0136058330535889
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014341878879349679,
                        0.013472876860760152,
                        0.012623494723811746,
                        0.014643641443399247
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed5-outer4": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9021996855735779,
                        0.4695127010345459,
                        0.34894368052482605
                      ],
                      "group_within_grad_l2": [
                        5.101338964373685,
                        2.7471046654697275,
                        8.209187728644459,
                        2.394246018604136
                      ],
                      "head_grad_cos": [
                        0.3347659314392142,
                        0.44578886850175076,
                        0.387537196213662
                      ],
                      "loss_by_route": [
                        1.4476745128631592,
                        1.4044694900512695,
                        1.4269133806228638,
                        1.4146616458892822
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010064747650176287,
                        0.010087424190714955,
                        0.010085942689329386,
                        0.00996809802018106
                      ]
                    },
                    {
                      "affine_l2": [
                        0.5578635931015015,
                        0.4837837219238281,
                        0.29127511382102966
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.9660634994506836,
                        0.7028453350067139,
                        0.4540337920188904
                      ],
                      "group_within_grad_l2": [
                        13.742868309548284,
                        2.0025012691766775,
                        6.416897412835444,
                        1.5623968178574157
                      ],
                      "head_grad_cos": [
                        0.040129660972815596,
                        0.10152831050619734,
                        0.1285721488250156
                      ],
                      "loss_by_route": [
                        1.115685224533081,
                        1.0640764236450195,
                        1.0473456382751465,
                        1.094287633895874
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.015195719643088523,
                        0.01163688360247761,
                        0.01130008464679122,
                        0.013754800980677828
                      ]
                    },
                    {
                      "affine_l2": [
                        4.638772010803223,
                        3.8459277153015137,
                        2.4546103477478027
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.7904618382453918,
                        0.6662919521331787,
                        0.6841611862182617
                      ],
                      "group_within_grad_l2": [
                        5.189042287850731,
                        0.8830741429372546,
                        8.272815401006476,
                        1.630726010594118
                      ],
                      "head_grad_cos": [
                        0.3604197248126292,
                        0.285971561762563,
                        0.37334747935336854
                      ],
                      "loss_by_route": [
                        0.6668314933776855,
                        0.7992210984230042,
                        0.7296676635742188,
                        0.7669217586517334
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013944425736553967,
                        0.015438774673384614,
                        0.015579983126372099,
                        0.013419838389381766
                      ]
                    },
                    {
                      "affine_l2": [
                        5.827904224395752,
                        5.101192474365234,
                        3.8054699897766113
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.7470741271972656,
                        0.633345901966095,
                        0.7479506134986877
                      ],
                      "group_within_grad_l2": [
                        6.134824408652245,
                        0.8029213412378579,
                        7.921315631877875,
                        1.3354980331863027
                      ],
                      "head_grad_cos": [
                        0.29796923395387076,
                        0.3325998334584582,
                        0.10842766479863157
                      ],
                      "loss_by_route": [
                        0.865497350692749,
                        0.9266395568847656,
                        0.7993147969245911,
                        0.8564293384552002
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013897865894250572,
                        0.014776154304854572,
                        0.013058727490715683,
                        0.013519622152671218
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed5-outer5": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.91090989112854,
                        0.4659363925457001,
                        0.35201147198677063
                      ],
                      "group_within_grad_l2": [
                        4.786724361407624,
                        2.951962993975698,
                        8.082335570093104,
                        2.699069634171282
                      ],
                      "head_grad_cos": [
                        0.38300592367163705,
                        0.4845722167270342,
                        0.42561352872244
                      ],
                      "loss_by_route": [
                        1.4510188102722168,
                        1.4108234643936157,
                        1.426995873451233,
                        1.424668312072754
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010119996964931488,
                        0.010184847516939044,
                        0.010182034224271774,
                        0.010046741459518671
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6331632137298584,
                        0.4923925995826721,
                        0.30576515197753906
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.0060689449310303,
                        0.7541504502296448,
                        0.49151530861854553
                      ],
                      "group_within_grad_l2": [
                        7.264117104720346,
                        1.6607918873370096,
                        6.842468194792544,
                        1.6220590452680892
                      ],
                      "head_grad_cos": [
                        -0.014493459924745444,
                        0.1207897325972408,
                        -0.014343114629484063
                      ],
                      "loss_by_route": [
                        1.062666893005371,
                        1.0563206672668457,
                        1.0325562953948975,
                        1.047913908958435
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.012364808178972453,
                        0.009611250832676888,
                        0.012588476529344916,
                        0.01191025460138917
                      ]
                    },
                    {
                      "affine_l2": [
                        4.916069984436035,
                        4.316246509552002,
                        2.764078378677368
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.7130551934242249,
                        0.6656209826469421,
                        0.684198260307312
                      ],
                      "group_within_grad_l2": [
                        5.28025843826078,
                        0.775168037873368,
                        5.774628566683217,
                        0.9891111413287307
                      ],
                      "head_grad_cos": [
                        0.162437616249578,
                        0.24540267682380432,
                        0.1313227182871592
                      ],
                      "loss_by_route": [
                        0.6028158664703369,
                        0.6476495265960693,
                        0.6352290511131287,
                        0.6333572864532471
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012051450670696795,
                        0.010979807877447456,
                        0.012087626557331532,
                        0.011802828405052423
                      ]
                    },
                    {
                      "affine_l2": [
                        6.371146202087402,
                        5.8220109939575195,
                        4.490240097045898
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.6546216011047363,
                        0.5887059569358826,
                        0.7520940899848938
                      ],
                      "group_within_grad_l2": [
                        7.315804433449773,
                        0.9299078854219891,
                        7.949365316845298,
                        1.4176520592974742
                      ],
                      "head_grad_cos": [
                        0.20413654949573656,
                        0.13120023339173528,
                        0.08380595926156958
                      ],
                      "loss_by_route": [
                        0.9335852265357971,
                        0.9492091536521912,
                        0.8011683821678162,
                        1.0331180095672607
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014280006987974048,
                        0.015244638145190947,
                        0.013934349526607548,
                        0.014766192238312215
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed5-outer6": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.8951523303985596,
                        0.47896912693977356,
                        0.3489904999732971
                      ],
                      "group_within_grad_l2": [
                        4.837121406922473,
                        3.205327547162999,
                        8.101466890988046,
                        2.575482023037131
                      ],
                      "head_grad_cos": [
                        0.41001860499038867,
                        0.4968463586547602,
                        0.45466708984184556
                      ],
                      "loss_by_route": [
                        1.4485087394714355,
                        1.4022321701049805,
                        1.4168579578399658,
                        1.4360564947128296
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01038832007907331,
                        0.010046582901850343,
                        0.010035492945462465,
                        0.009939673589542508
                      ]
                    },
                    {
                      "affine_l2": [
                        0.5686597228050232,
                        0.4699900150299072,
                        0.29684311151504517
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.0151729583740234,
                        0.7768536806106567,
                        0.43948739767074585
                      ],
                      "group_within_grad_l2": [
                        6.942870926537106,
                        1.7538185093180976,
                        5.161780037629966,
                        1.6038296082495227
                      ],
                      "head_grad_cos": [
                        0.04024326932395991,
                        0.10666329169540963,
                        0.006021727563161987
                      ],
                      "loss_by_route": [
                        1.0741583108901978,
                        1.08591628074646,
                        1.02712082862854,
                        1.0751621723175049
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01120517891831696,
                        0.012261893600225449,
                        0.014005902543431148,
                        0.010776787530630827
                      ]
                    },
                    {
                      "affine_l2": [
                        5.451029300689697,
                        4.136027812957764,
                        2.5390875339508057
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.8469160795211792,
                        0.662234902381897,
                        0.6807296276092529
                      ],
                      "group_within_grad_l2": [
                        4.619038048069769,
                        0.9539058903675722,
                        4.371318985943089,
                        1.2987263402134146
                      ],
                      "head_grad_cos": [
                        0.2919672647709299,
                        0.2624301007131288,
                        0.26247568712258085
                      ],
                      "loss_by_route": [
                        0.6458985805511475,
                        0.7383042573928833,
                        0.6889359951019287,
                        0.7236713171005249
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012819553492590785,
                        0.011514014680869877,
                        0.014481367453299754,
                        0.01226713228970766
                      ]
                    },
                    {
                      "affine_l2": [
                        6.982348918914795,
                        5.632570743560791,
                        4.188747882843018
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.7655916213989258,
                        0.6113161444664001,
                        0.7327035665512085
                      ],
                      "group_within_grad_l2": [
                        5.540945510979644,
                        0.8192943293193872,
                        7.704154209451905,
                        1.1486818092118571
                      ],
                      "head_grad_cos": [
                        0.10884137890976212,
                        0.1357916031052783,
                        0.16416369004436077
                      ],
                      "loss_by_route": [
                        1.0158687829971313,
                        0.8279158473014832,
                        0.9024598598480225,
                        1.046164870262146
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01389741085586138,
                        0.013897793251089752,
                        0.013763949275016785,
                        0.01316757663153112
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed5-outer7": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.932154655456543,
                        0.48899272084236145,
                        0.3097388744354248
                      ],
                      "group_within_grad_l2": [
                        5.1244979999253735,
                        2.9574292753333338,
                        7.5575756286996585,
                        2.5680309183517336
                      ],
                      "head_grad_cos": [
                        0.32913285954159455,
                        0.4459775710332889,
                        0.4889250158285448
                      ],
                      "loss_by_route": [
                        1.4533967971801758,
                        1.4031376838684082,
                        1.4164535999298096,
                        1.4401705265045166
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010637766099534929,
                        0.00972618698142469,
                        0.009905510814860463,
                        0.010189404478296638
                      ]
                    },
                    {
                      "affine_l2": [
                        0.5905723571777344,
                        0.4963189959526062,
                        0.27098286151885986
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.0901938676834106,
                        0.783439040184021,
                        0.495915025472641
                      ],
                      "group_within_grad_l2": [
                        6.440200361667633,
                        1.6794325941980373,
                        8.933608800028678,
                        2.1100000322518904
                      ],
                      "head_grad_cos": [
                        0.041863033072837834,
                        0.23060091381147288,
                        0.05004625981358225
                      ],
                      "loss_by_route": [
                        1.187290072441101,
                        1.1779263019561768,
                        1.135989785194397,
                        1.1961363554000854
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011515724821947515,
                        0.011375669855624437,
                        0.014695333782583475,
                        0.010323860216885805
                      ]
                    },
                    {
                      "affine_l2": [
                        5.623100757598877,
                        4.625038146972656,
                        2.5990545749664307
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.940403401851654,
                        0.8039646744728088,
                        0.69222092628479
                      ],
                      "group_within_grad_l2": [
                        4.603379463795997,
                        0.907182829478557,
                        5.935196545112173,
                        1.3254338627103903
                      ],
                      "head_grad_cos": [
                        0.13207262761075356,
                        0.23530334370070366,
                        0.14699028853143306
                      ],
                      "loss_by_route": [
                        0.6697731614112854,
                        0.7508734464645386,
                        0.7801978588104248,
                        0.8043035268783569
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012594153871759772,
                        0.014071935642277822,
                        0.014259336167015135,
                        0.011941971955820918
                      ]
                    },
                    {
                      "affine_l2": [
                        7.045364856719971,
                        6.238473892211914,
                        4.011700630187988
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.8834454417228699,
                        0.7563084959983826,
                        0.7277665138244629
                      ],
                      "group_within_grad_l2": [
                        5.877064228885491,
                        0.9408092662759341,
                        10.510541655197123,
                        1.3797514421713986
                      ],
                      "head_grad_cos": [
                        0.16907898219961962,
                        0.2993296750769683,
                        0.11027548092495908
                      ],
                      "loss_by_route": [
                        1.0487430095672607,
                        0.97978675365448,
                        1.0253474712371826,
                        1.0692291259765625
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013351848348975182,
                        0.015161637262281147,
                        0.01511647502775304,
                        0.014943660252356494
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed5-outer8": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.961001455783844,
                        0.5077380537986755,
                        0.3160052001476288
                      ],
                      "group_within_grad_l2": [
                        4.6958461127888285,
                        3.1990523575464924,
                        6.648373984599498,
                        2.573708900533863
                      ],
                      "head_grad_cos": [
                        0.36355462492942175,
                        0.46892194564805856,
                        0.5250380580720476
                      ],
                      "loss_by_route": [
                        1.4591909646987915,
                        1.393341064453125,
                        1.4191539287567139,
                        1.4461703300476074
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010776173323392868,
                        0.009811012540012598,
                        0.009968926198780537,
                        0.010225360747426748
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6080374717712402,
                        0.5228776335716248,
                        0.2631881833076477
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.1101410388946533,
                        0.8217167258262634,
                        0.44977936148643494
                      ],
                      "group_within_grad_l2": [
                        7.454205096720153,
                        1.8918709918362844,
                        8.405657904553093,
                        2.132127414186308
                      ],
                      "head_grad_cos": [
                        0.07327453337723,
                        0.21222593242771937,
                        0.10326142141489764
                      ],
                      "loss_by_route": [
                        1.1215747594833374,
                        1.1547518968582153,
                        1.1117016077041626,
                        1.1705610752105713
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011857311241328716,
                        0.011519726016558707,
                        0.011563946623937227,
                        0.012074909405782819
                      ]
                    },
                    {
                      "affine_l2": [
                        5.54244327545166,
                        4.312678337097168,
                        2.2812297344207764
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.9854670763015747,
                        0.8297327160835266,
                        0.7211025953292847
                      ],
                      "group_within_grad_l2": [
                        4.412075384375585,
                        0.950485088674908,
                        5.480694076348553,
                        1.093041149002222
                      ],
                      "head_grad_cos": [
                        0.16508244367634073,
                        0.2801396889604008,
                        0.03704378271143574
                      ],
                      "loss_by_route": [
                        0.678268551826477,
                        0.6260484457015991,
                        0.7388331294059753,
                        0.6914907693862915
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011687895748764277,
                        0.012696568591309187,
                        0.01315085287205875,
                        0.01277525327168405
                      ]
                    },
                    {
                      "affine_l2": [
                        6.601234436035156,
                        5.8937602043151855,
                        3.730614185333252
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.9016388654708862,
                        0.7457701563835144,
                        0.7473433017730713
                      ],
                      "group_within_grad_l2": [
                        6.397670145690128,
                        0.7765844964059714,
                        9.182694530330407,
                        0.9672734083848412
                      ],
                      "head_grad_cos": [
                        0.06907499056116978,
                        0.20294292340388698,
                        0.14335878112769648
                      ],
                      "loss_by_route": [
                        1.0110599994659424,
                        0.8659958839416504,
                        0.9315105676651001,
                        1.0225104093551636
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01406779489479959,
                        0.013640241231769323,
                        0.012221184573718347,
                        0.015079940290888771
                      ]
                    }
                  ],
                  "fit-Q-BNCI2014001-seed3-outer0": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.8208068609237671,
                        0.4614543616771698,
                        0.31196728348731995
                      ],
                      "group_within_grad_l2": [
                        5.606652155839545,
                        3.552139064641119,
                        6.182171958440502,
                        2.1955485290591854
                      ],
                      "head_grad_cos": [
                        0.46067705005302767,
                        0.5498652595199758,
                        0.40961386739654637,
                        0.5754239519166933,
                        0.596794014492254,
                        0.5513097267728261
                      ],
                      "loss_by_route": [
                        1.3516530990600586,
                        1.3679996728897095,
                        1.3446877002716064,
                        1.3744271993637085
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011449883109889925,
                        0.005197496619075537,
                        0.005016589420847595,
                        0.005734098958782852,
                        0.005108010955154896,
                        0.004981154575943947,
                        0.005536350479815155
                      ]
                    },
                    {
                      "affine_l2": [
                        1.2523858547210693,
                        0.7795860767364502,
                        0.4172332286834717
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.978654682636261,
                        0.5752360224723816,
                        0.5243664979934692
                      ],
                      "group_within_grad_l2": [
                        2.989115034824831,
                        1.653188547770559,
                        6.218756476387531,
                        3.189383090659204
                      ],
                      "head_grad_cos": [
                        0.2996903723532113,
                        0.5487847836517425,
                        -0.291110278705482,
                        0.6561675361795741,
                        0.6263145453479886,
                        0.6426845920888561
                      ],
                      "loss_by_route": [
                        1.1409432888031006,
                        1.209761142730713,
                        1.1621100902557373,
                        1.1981509923934937
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011082682409323752,
                        0.0059923294465988874,
                        0.006585495139006525,
                        0.006573734892299399,
                        0.005427201162092388,
                        0.006528050405904651,
                        0.006944095541257411
                      ]
                    },
                    {
                      "affine_l2": [
                        7.004981994628906,
                        5.140347957611084,
                        3.211721181869507
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.8911862373352051,
                        0.7537282705307007,
                        0.6818822622299194
                      ],
                      "group_within_grad_l2": [
                        6.376437960422646,
                        1.5444588757159394,
                        10.979341112461356,
                        1.7384558120628615
                      ],
                      "head_grad_cos": [
                        0.1991419230025775,
                        0.24791089524784063,
                        0.20417360974494875,
                        0.45234548399890984,
                        0.40578275001362807,
                        0.43348005497765674
                      ],
                      "loss_by_route": [
                        0.8061802983283997,
                        0.9327360987663269,
                        0.8936550617218018,
                        0.9024235010147095
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014376791543327272,
                        0.007661128998734057,
                        0.007087781559675932,
                        0.00709386432026804,
                        0.0069981052074581385,
                        0.007130365134798922,
                        0.007793529069203942
                      ]
                    },
                    {
                      "affine_l2": [
                        8.11048412322998,
                        6.696898937225342,
                        5.051690578460693
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.9056527614593506,
                        0.5452072024345398,
                        0.6003767251968384
                      ],
                      "group_within_grad_l2": [
                        5.681077269889342,
                        1.058064729817196,
                        5.350613735132889,
                        0.7925353463267031
                      ],
                      "head_grad_cos": [
                        0.3080977407981477,
                        0.40258656572676793,
                        0.00021019721482068432,
                        0.5089464570114177,
                        0.5312546767667795,
                        0.44887429705720866
                      ],
                      "loss_by_route": [
                        0.6444156169891357,
                        0.6962405443191528,
                        0.7106093168258667,
                        0.850088357925415
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015113133820705116,
                        0.0053338531870394945,
                        0.006600797700230032,
                        0.007091937761288136,
                        0.006213439686689526,
                        0.007172736339271069,
                        0.0069428687856998295
                      ]
                    }
                  ],
                  "fit-Q-BNCI2014001-seed3-outer1": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.855262815952301,
                        0.48662909865379333,
                        0.3195597231388092
                      ],
                      "group_within_grad_l2": [
                        5.00016013839789,
                        3.542574459868539,
                        6.2516494005364285,
                        2.136383462266387
                      ],
                      "head_grad_cos": [
                        0.41438317825603194,
                        0.5236625889493404,
                        0.43346010372687677,
                        0.5524983258557505,
                        0.5780224022638544,
                        0.5368522493341599
                      ],
                      "loss_by_route": [
                        1.3631389141082764,
                        1.3738501071929932,
                        1.3498799800872803,
                        1.378352165222168
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009828274371102452,
                        0.0052337374072521925,
                        0.005073824315331876,
                        0.005828299559652805,
                        0.005231451941654086,
                        0.005055847694166005,
                        0.005629055202007294
                      ]
                    },
                    {
                      "affine_l2": [
                        1.3489903211593628,
                        0.7955287098884583,
                        0.3965735137462616
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.9542585015296936,
                        0.5621161460876465,
                        0.5787630081176758
                      ],
                      "group_within_grad_l2": [
                        3.029715581501376,
                        1.5688169694015663,
                        5.733063651984978,
                        2.988162073066143
                      ],
                      "head_grad_cos": [
                        0.2732895941314456,
                        0.5345550002429189,
                        -0.3474618978962724,
                        0.6369936758904386,
                        0.619506601160952,
                        0.6148268650786611
                      ],
                      "loss_by_route": [
                        1.0712165832519531,
                        1.1379413604736328,
                        1.0734301805496216,
                        1.1160603761672974
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011864750646054745,
                        0.0055998050374910235,
                        0.006788754661101848,
                        0.00691452412866056,
                        0.005465814145281911,
                        0.006155442446470261,
                        0.007376889232546091
                      ]
                    },
                    {
                      "affine_l2": [
                        5.952111721038818,
                        5.3155341148376465,
                        3.2947821617126465
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.7156763672828674,
                        0.7075728178024292,
                        0.7136877775192261
                      ],
                      "group_within_grad_l2": [
                        8.501544800502996,
                        1.4577803120348403,
                        12.576325776343518,
                        2.023637829572201
                      ],
                      "head_grad_cos": [
                        0.29465511155860136,
                        0.35650202745042736,
                        0.26493529180805175,
                        0.4556669971422242,
                        0.49511169465454546,
                        0.502674699524986
                      ],
                      "loss_by_route": [
                        0.6625158786773682,
                        0.8674203157424927,
                        0.8757768273353577,
                        0.7769234776496887
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01493751461384818,
                        0.007282246719114482,
                        0.007609502083141706,
                        0.007217958733235719,
                        0.007192792614659993,
                        0.007745143952888611,
                        0.007370950634140172
                      ]
                    },
                    {
                      "affine_l2": [
                        6.802072525024414,
                        6.688239574432373,
                        4.998346328735352
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.7839553952217102,
                        0.5534852743148804,
                        0.6299260258674622
                      ],
                      "group_within_grad_l2": [
                        5.355077092300302,
                        1.1304338301793357,
                        8.05059392253727,
                        1.04838100723716
                      ],
                      "head_grad_cos": [
                        0.3495057070641181,
                        0.4405293658105245,
                        0.07448315933200948,
                        0.4950768013892395,
                        0.5126935112258422,
                        0.42234197422682046
                      ],
                      "loss_by_route": [
                        0.6162282228469849,
                        0.6008175611495972,
                        0.6811383962631226,
                        0.7788325548171997
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014658862390206195,
                        0.006125225918367505,
                        0.007273306953720748,
                        0.0069818925112485886,
                        0.005955403845291585,
                        0.007448557116049415,
                        0.007741423607512843
                      ]
                    }
                  ],
                  "fit-Q-BNCI2014001-seed3-outer2": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.8327701091766357,
                        0.47388720512390137,
                        0.3154623806476593
                      ],
                      "group_within_grad_l2": [
                        5.392624074734229,
                        3.7671631106186094,
                        7.188481038803517,
                        2.0629130443346586
                      ],
                      "head_grad_cos": [
                        0.450314996642424,
                        0.5541441337996195,
                        0.46020933869059577,
                        0.5845966417738275,
                        0.6072205257619508,
                        0.5746044313646554
                      ],
                      "loss_by_route": [
                        1.365362524986267,
                        1.3782098293304443,
                        1.359269380569458,
                        1.3826967477798462
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009873288916423917,
                        0.005191762349568307,
                        0.005080039263702929,
                        0.005816587479785085,
                        0.005180431297048926,
                        0.005055511835962534,
                        0.005620111129246652
                      ]
                    },
                    {
                      "affine_l2": [
                        1.2887054681777954,
                        0.7587906122207642,
                        0.4178506135940552
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.0328158140182495,
                        0.5981294512748718,
                        0.567547619342804
                      ],
                      "group_within_grad_l2": [
                        3.4244097689377435,
                        1.9418981774332766,
                        5.36038946121903,
                        3.1173367379922405
                      ],
                      "head_grad_cos": [
                        0.2520175666088982,
                        0.5571953053576673,
                        -0.30954057241018684,
                        0.6374163950733387,
                        0.6392013894241555,
                        0.6419775823208282
                      ],
                      "loss_by_route": [
                        1.1641128063201904,
                        1.2225409746170044,
                        1.1901605129241943,
                        1.217592477798462
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01142723299562931,
                        0.005343922646716237,
                        0.005699636472854763,
                        0.006651299860095605,
                        0.005522423190996051,
                        0.005576315685175359,
                        0.006361038191244006
                      ]
                    },
                    {
                      "affine_l2": [
                        6.96420431137085,
                        5.337798118591309,
                        3.327296495437622
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.8518859148025513,
                        0.7522802352905273,
                        0.7160207033157349
                      ],
                      "group_within_grad_l2": [
                        5.978162634021583,
                        1.554745132990248,
                        10.264991679857978,
                        1.792014630500606
                      ],
                      "head_grad_cos": [
                        0.21113267487087306,
                        0.28034972261348934,
                        0.24620404360815284,
                        0.49532206418908686,
                        0.4621725927591006,
                        0.4969218332915172
                      ],
                      "loss_by_route": [
                        0.7680357694625854,
                        1.0125126838684082,
                        1.0147631168365479,
                        0.9204162359237671
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014227884646970779,
                        0.007132421073038131,
                        0.007601304210766102,
                        0.006969929574552225,
                        0.0070127649523783475,
                        0.007584005496028112,
                        0.007164607901358977
                      ]
                    },
                    {
                      "affine_l2": [
                        8.038335800170898,
                        6.804718494415283,
                        4.91975212097168
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.8665859699249268,
                        0.5770313143730164,
                        0.6576318740844727
                      ],
                      "group_within_grad_l2": [
                        8.267131412489054,
                        1.1143109110006337,
                        8.229960166857207,
                        1.0438300636544229
                      ],
                      "head_grad_cos": [
                        0.3332383171890785,
                        0.40494164577299796,
                        0.07973411851204104,
                        0.4989530295720962,
                        0.599079894510674,
                        0.6164371068837267
                      ],
                      "loss_by_route": [
                        0.7566153407096863,
                        0.8607760667800903,
                        0.8504056930541992,
                        0.8520973920822144
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014574891712982208,
                        0.007144732546294108,
                        0.007088350830599666,
                        0.006752318615326658,
                        0.0066598186967894435,
                        0.007225704146549106,
                        0.006819410773459822
                      ]
                    }
                  ],
                  "fit-Q-BNCI2014001-seed3-outer3": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.835452139377594,
                        0.46602341532707214,
                        0.31520217657089233
                      ],
                      "group_within_grad_l2": [
                        5.224789522435495,
                        3.635001395957964,
                        7.1394081644771115,
                        2.077836351624448
                      ],
                      "head_grad_cos": [
                        0.4255106110134075,
                        0.5399106820941937,
                        0.4562568118455182,
                        0.5690296885261653,
                        0.5971857542073273,
                        0.560354944357502
                      ],
                      "loss_by_route": [
                        1.365863561630249,
                        1.3746452331542969,
                        1.3490502834320068,
                        1.3778687715530396
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009835299686528742,
                        0.0051692918641492724,
                        0.0050638021202757955,
                        0.005794895929284394,
                        0.00516580359544605,
                        0.005038954201154411,
                        0.005600902310106903
                      ]
                    },
                    {
                      "affine_l2": [
                        1.3417524099349976,
                        0.8370376825332642,
                        0.38991501927375793
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.9672102332115173,
                        0.5750774145126343,
                        0.5534111857414246
                      ],
                      "group_within_grad_l2": [
                        3.5162222790402304,
                        1.6124246711324475,
                        7.6532575828824765,
                        3.197365668051007
                      ],
                      "head_grad_cos": [
                        0.32243073120962784,
                        0.5369173793138221,
                        -0.24505205129549631,
                        0.6497352282721631,
                        0.6178787194802845,
                        0.6623572431799019
                      ],
                      "loss_by_route": [
                        1.0923614501953125,
                        1.1535725593566895,
                        1.1283866167068481,
                        1.1441196203231812
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011784091591835022,
                        0.006055324105545878,
                        0.00622754474170506,
                        0.006792455475078896,
                        0.005004912614822388,
                        0.006059304083464667,
                        0.006934989942237735
                      ]
                    },
                    {
                      "affine_l2": [
                        7.220603942871094,
                        5.385977268218994,
                        3.429032564163208
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.879571259021759,
                        0.7527126669883728,
                        0.6821077466011047
                      ],
                      "group_within_grad_l2": [
                        7.888094069158514,
                        1.838123655609224,
                        10.730564127391897,
                        1.427122000695734
                      ],
                      "head_grad_cos": [
                        0.19939410473948505,
                        0.27456506085045895,
                        0.305468527192464,
                        0.49574785344456246,
                        0.42283703085923385,
                        0.4822251385841437
                      ],
                      "loss_by_route": [
                        0.8833380937576294,
                        0.9702065587043762,
                        0.989914059638977,
                        0.8749150633811951
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.015470409965928411,
                        0.007126563314159284,
                        0.007541231574577978,
                        0.0070602064952254295,
                        0.007286360778380185,
                        0.007769784221636655,
                        0.007386504570604302
                      ]
                    },
                    {
                      "affine_l2": [
                        8.240355491638184,
                        6.7974653244018555,
                        4.757843971252441
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.8909226655960083,
                        0.5515807867050171,
                        0.6074534058570862
                      ],
                      "group_within_grad_l2": [
                        4.724989174210379,
                        1.1517516978765128,
                        7.036487398700713,
                        1.0200698983767997
                      ],
                      "head_grad_cos": [
                        0.2519308545688107,
                        0.4373640101777352,
                        0.03531403528125456,
                        0.4316942211184771,
                        0.5518672781929415,
                        0.5656825266870832
                      ],
                      "loss_by_route": [
                        0.6824783086776733,
                        0.7786906361579895,
                        0.72688889503479,
                        0.7890235185623169
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013742138573434204,
                        0.006361757812555879,
                        0.007175042369908624,
                        0.007670443465030985,
                        0.006995675415964797,
                        0.0074846247443929315,
                        0.007692074403166771
                      ]
                    }
                  ],
                  "fit-Q-BNCI2014001-seed3-outer4": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.837482750415802,
                        0.4733112156391144,
                        0.31079044938087463
                      ],
                      "group_within_grad_l2": [
                        5.176013204912368,
                        3.595948952628355,
                        7.362232763382865,
                        2.102421171979269
                      ],
                      "head_grad_cos": [
                        0.4365868707778918,
                        0.5406184665397589,
                        0.4552024492150806,
                        0.5773451336902868,
                        0.6018495822486026,
                        0.5602036011690674
                      ],
                      "loss_by_route": [
                        1.3673222064971924,
                        1.3745431900024414,
                        1.360246181488037,
                        1.381007432937622
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009829419082961977,
                        0.0051819063955917954,
                        0.005044848541729152,
                        0.005786291672848165,
                        0.0051808778662234545,
                        0.005016100476495922,
                        0.005595007038209587
                      ]
                    },
                    {
                      "affine_l2": [
                        1.128196120262146,
                        0.6810756325721741,
                        0.36245256662368774
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.958382785320282,
                        0.5615296959877014,
                        0.44924429059028625
                      ],
                      "group_within_grad_l2": [
                        3.0325123560881737,
                        1.5858619001976313,
                        5.803160571311124,
                        3.205662871085312
                      ],
                      "head_grad_cos": [
                        0.37958672941192545,
                        0.520980977245409,
                        -0.31471397147889746,
                        0.6237908736271958,
                        0.6006830307692153,
                        0.6353584349634936
                      ],
                      "loss_by_route": [
                        1.112614631652832,
                        1.1807259321212769,
                        1.1416281461715698,
                        1.1487927436828613
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011929785716347396,
                        0.005963040690403432,
                        0.007076923036947846,
                        0.006748071871697903,
                        0.005261596757918596,
                        0.006290317454840988,
                        0.007227662834338844
                      ]
                    },
                    {
                      "affine_l2": [
                        6.235505104064941,
                        4.830753326416016,
                        3.2700610160827637
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.803514301776886,
                        0.6858649253845215,
                        0.67959064245224
                      ],
                      "group_within_grad_l2": [
                        6.9359875517713085,
                        1.7589969061579502,
                        8.81349609906036,
                        1.5443872493758257
                      ],
                      "head_grad_cos": [
                        0.25224320194768535,
                        0.40352180125601506,
                        0.24165607817397505,
                        0.4777239075600649,
                        0.5156672105638009,
                        0.49868930341307266
                      ],
                      "loss_by_route": [
                        0.8261309862136841,
                        0.9663875102996826,
                        0.8681246042251587,
                        0.9006207585334778
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.015076293610036373,
                        0.00685001618694514,
                        0.006177005016070325,
                        0.0072749616811051965,
                        0.007678959686018061,
                        0.007423089351505041,
                        0.0077415277623913425
                      ]
                    },
                    {
                      "affine_l2": [
                        7.195242881774902,
                        6.404909610748291,
                        4.713124752044678
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.8583817481994629,
                        0.5061963200569153,
                        0.6210326552391052
                      ],
                      "group_within_grad_l2": [
                        5.9612001797428595,
                        0.9816888869193479,
                        5.636752279101581,
                        0.8787233652260252
                      ],
                      "head_grad_cos": [
                        0.3362313999459211,
                        0.41492055856018906,
                        0.16519183458430026,
                        0.4967453442669297,
                        0.5375578593028251,
                        0.5297204305495582
                      ],
                      "loss_by_route": [
                        0.5824860334396362,
                        0.682005763053894,
                        0.7278232574462891,
                        0.7668427228927612
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.015007868390966905,
                        0.007194884470663965,
                        0.007462000357918441,
                        0.007254654832649976,
                        0.007309492561034858,
                        0.007709734236414079,
                        0.007575095034553669
                      ]
                    }
                  ],
                  "fit-Q-BNCI2014001-seed3-outer5": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.835284948348999,
                        0.4621058404445648,
                        0.31799811124801636
                      ],
                      "group_within_grad_l2": [
                        5.576083887206708,
                        3.803063746038597,
                        7.128679880982266,
                        2.2546357053706885
                      ],
                      "head_grad_cos": [
                        0.4561061949455648,
                        0.5769425505860897,
                        0.4723254597315869,
                        0.6033907349198415,
                        0.6347191980096001,
                        0.5852629837953329
                      ],
                      "loss_by_route": [
                        1.375028371810913,
                        1.3718500137329102,
                        1.3688311576843262,
                        1.3851382732391357
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009935556445270777,
                        0.005586262093856931,
                        0.005123430164530873,
                        0.00587701762560755,
                        0.005225255968980491,
                        0.005097616813145578,
                        0.00567475485149771
                      ]
                    },
                    {
                      "affine_l2": [
                        1.307878017425537,
                        0.7265607118606567,
                        0.42752522230148315
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.9812235832214355,
                        0.5643668174743652,
                        0.5613460540771484
                      ],
                      "group_within_grad_l2": [
                        4.085879655795072,
                        1.878628797489994,
                        6.100091232982296,
                        2.6965492700984117
                      ],
                      "head_grad_cos": [
                        0.2935034306821752,
                        0.5117571159171683,
                        -0.21135977249682208,
                        0.595213402517726,
                        0.5481258209759083,
                        0.5894090622912703
                      ],
                      "loss_by_route": [
                        1.0446045398712158,
                        1.1843255758285522,
                        1.1302883625030518,
                        1.0845212936401367
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011841288476716727,
                        0.0061473120003938675,
                        0.006417708704248071,
                        0.006342739448882639,
                        0.005763750872574747,
                        0.006064834131393582,
                        0.006077103724237531
                      ]
                    },
                    {
                      "affine_l2": [
                        6.70736026763916,
                        5.291346549987793,
                        3.201514959335327
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.7539995908737183,
                        0.6702089905738831,
                        0.6925985813140869
                      ],
                      "group_within_grad_l2": [
                        8.196614812585093,
                        1.3826765934595258,
                        12.847935856257704,
                        1.5741613645905725
                      ],
                      "head_grad_cos": [
                        0.14552076625135396,
                        0.20269148108804846,
                        0.04620342289370606,
                        0.34309902795367975,
                        0.30687614574745115,
                        0.3546706963812588
                      ],
                      "loss_by_route": [
                        0.6768275499343872,
                        0.885930061340332,
                        0.8322802782058716,
                        0.8655366897583008
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01179548748768866,
                        0.007181864406447858,
                        0.007079423870891333,
                        0.007019541575573385,
                        0.0074658986704889685,
                        0.006968853442231193,
                        0.007465433860488702
                      ]
                    },
                    {
                      "affine_l2": [
                        7.961451053619385,
                        7.097377300262451,
                        4.575713634490967
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.7727278470993042,
                        0.5010591745376587,
                        0.6147115230560303
                      ],
                      "group_within_grad_l2": [
                        10.982346227104367,
                        1.13975230265494,
                        9.301309795648995,
                        0.9275850111714943
                      ],
                      "head_grad_cos": [
                        0.3229504156489033,
                        0.31852570252870693,
                        0.044933586795411144,
                        0.5388534405320291,
                        0.45831917149716084,
                        0.5123502965441906
                      ],
                      "loss_by_route": [
                        0.67059326171875,
                        0.6006834506988525,
                        0.723486602306366,
                        0.8145104646682739
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013181712463847362,
                        0.0067801394034177065,
                        0.006190907581185456,
                        0.007362531090620905,
                        0.007111287326551974,
                        0.007143636408727616,
                        0.007118730558431707
                      ]
                    }
                  ],
                  "fit-Q-BNCI2014001-seed3-outer6": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.8328083753585815,
                        0.46232128143310547,
                        0.3165031969547272
                      ],
                      "group_within_grad_l2": [
                        5.334302765918279,
                        3.7410870193608665,
                        7.048936912075866,
                        2.0948037666924293
                      ],
                      "head_grad_cos": [
                        0.4357129790934223,
                        0.5635012031818559,
                        0.445595284088686,
                        0.5925293805271648,
                        0.6213582502892299,
                        0.5699347771382769
                      ],
                      "loss_by_route": [
                        1.381305456161499,
                        1.3773536682128906,
                        1.3724009990692139,
                        1.3901689052581787
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.009916423121467233,
                        0.005574768641963601,
                        0.005212722346186638,
                        0.0058513706317171454,
                        0.005211494746617973,
                        0.005088157835416496,
                        0.005653758184053004
                      ]
                    },
                    {
                      "affine_l2": [
                        1.0909510850906372,
                        0.713306725025177,
                        0.3319540023803711
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.979293704032898,
                        0.5805724859237671,
                        0.5016408562660217
                      ],
                      "group_within_grad_l2": [
                        4.812241743866249,
                        1.6559007978103326,
                        6.307257742572813,
                        2.5563852391758917
                      ],
                      "head_grad_cos": [
                        0.1835006911021939,
                        0.42816205187238315,
                        -0.12582209876126724,
                        0.5191080113775987,
                        0.48284024528638575,
                        0.5284037627440493
                      ],
                      "loss_by_route": [
                        1.0946425199508667,
                        1.181431770324707,
                        1.1308342218399048,
                        1.136778473854065
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011701498879119754,
                        0.005717608029954135,
                        0.006052895099855959,
                        0.006330647738650441,
                        0.00610289623728022,
                        0.006061485095415264,
                        0.006610582466237247
                      ]
                    },
                    {
                      "affine_l2": [
                        6.6084065437316895,
                        5.2034149169921875,
                        3.3138113021850586
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.8106364607810974,
                        0.6960177421569824,
                        0.6708740592002869
                      ],
                      "group_within_grad_l2": [
                        4.992523925733721,
                        1.2757649449202433,
                        7.824026781990423,
                        1.6563849596225513
                      ],
                      "head_grad_cos": [
                        0.21307326540541444,
                        0.3269959680169105,
                        0.11034937222127744,
                        0.3590125558299057,
                     
```
