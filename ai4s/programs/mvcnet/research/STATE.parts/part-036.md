# State 阅读分段 36

完整脱敏文件：`ai4s/programs/mvcnet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`183c062a8c9c5a6b4a6bc7554c4adc8e66066216f7a682d968aceb93a354d70a`。UTF-8 字节范围：[17500000, 18000000) / 32496320。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
                     "val_acc": 0.665301724137931,
                        "val_ce_original": 0.9020304425557455,
                        "val_ce_sample_weighted": 0.9059563846423708
                      },
                      "81-90": {
                        "gradient_l2": 16.04098539352417,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6960326086956522,
                        "train_loss": 4.052848371143998,
                        "val_acc": 0.7282327586206897,
                        "val_ce_original": 0.7414199737707773,
                        "val_ce_sample_weighted": 0.748741990636135
                      },
                      "91-100": {
                        "gradient_l2": 15.411973190307616,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6944565217391305,
                        "train_loss": 4.027763303394975,
                        "val_acc": 0.732219827586207,
                        "val_ce_original": 0.7300234864155452,
                        "val_ce_sample_weighted": 0.7372991295724078
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.760499954223633,
                      "learning_rate": 0.001,
                      "train_acc": 0.7078804347826086,
                      "train_loss": 4.04281774471546,
                      "val_acc": 0.7456896551724138,
                      "val_ce_original": 0.7272168874740601,
                      "val_ce_sample_weighted": 0.73384153020793
                    },
                    "selected_epoch": 88,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-K-BNCI2014001-seed2-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.181994104385376,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4923641304347826,
                        "train_loss": 5.716721122840355,
                        "val_acc": 0.5289870689655172,
                        "val_ce_original": 1.1609479928016664,
                        "val_ce_sample_weighted": 1.1670122680992916
                      },
                      "11-20": {
                        "gradient_l2": 12.89505376815796,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.600163043478261,
                        "train_loss": 4.983919185194476,
                        "val_acc": 0.638469827586207,
                        "val_ce_original": 0.9647970565160116,
                        "val_ce_sample_weighted": 0.9741007854198587
                      },
                      "21-30": {
                        "gradient_l2": 14.400362873077393,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6309782608695652,
                        "train_loss": 4.675596659758996,
                        "val_acc": 0.6686422413793103,
                        "val_ce_original": 0.8830929672718048,
                        "val_ce_sample_weighted": 0.8937148036627933
                      },
                      "81-90": {
                        "gradient_l2": 14.399197578430176,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7058152173913043,
                        "train_loss": 4.035218241708032,
                        "val_acc": 0.7385775862068966,
                        "val_ce_original": 0.7151095960537592,
                        "val_ce_sample_weighted": 0.7271390852229348
                      },
                      "91-100": {
                        "gradient_l2": 16.458388900756837,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7070380434782609,
                        "train_loss": 4.026991456952588,
                        "val_acc": 0.7372844827586207,
                        "val_ce_original": 0.7107916140556336,
                        "val_ce_sample_weighted": 0.7225720957435411
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.359559059143066,
                      "learning_rate": 0.001,
                      "train_acc": 0.7032608695652174,
                      "train_loss": 4.036660412262226,
                      "val_acc": 0.7586206896551724,
                      "val_ce_original": 0.6942853391170501,
                      "val_ce_sample_weighted": 0.7056043127487446
                    },
                    "selected_epoch": 88,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-K-BNCI2014001-seed2-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.160464668273926,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5149456521739131,
                        "train_loss": 5.588073637567717,
                        "val_acc": 0.564978448275862,
                        "val_ce_original": 1.112771455049515,
                        "val_ce_sample_weighted": 1.1170740427642032
                      },
                      "11-20": {
                        "gradient_l2": 14.332041263580322,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6243206521739129,
                        "train_loss": 4.803109493337828,
                        "val_acc": 0.6725215517241379,
                        "val_ce_original": 0.9056706448396046,
                        "val_ce_sample_weighted": 0.9119459378308263
                      },
                      "21-30": {
                        "gradient_l2": 15.088911247253417,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6595652173913044,
                        "train_loss": 4.47921677951155,
                        "val_acc": 0.7016163793103448,
                        "val_ce_original": 0.8168792668978373,
                        "val_ce_sample_weighted": 0.8243364767781621
                      },
                      "81-90": {
                        "gradient_l2": 16.439023876190184,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7345108695652174,
                        "train_loss": 3.781440292966777,
                        "val_acc": 0.763146551724138,
                        "val_ce_original": 0.6333815089861552,
                        "val_ce_sample_weighted": 0.6422137768104158
                      },
                      "91-100": {
                        "gradient_l2": 16.283385181427,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7392119565217391,
                        "train_loss": 3.7448215945013645,
                        "val_acc": 0.7688577586206896,
                        "val_ce_original": 0.6279671217997869,
                        "val_ce_sample_weighted": 0.6367592470399264
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.077823638916016,
                      "learning_rate": 0.001,
                      "train_acc": 0.7383152173913043,
                      "train_loss": 3.7327080718402206,
                      "val_acc": 0.7801724137931034,
                      "val_ce_original": 0.6035415013631185,
                      "val_ce_sample_weighted": 0.6117826278867393
                    },
                    "selected_epoch": 99,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-K-BNCI2014001-seed2-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.72296347618103,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.47057065217391303,
                        "train_loss": 5.795249589558305,
                        "val_acc": 0.5230603448275862,
                        "val_ce_original": 1.1742797684669495,
                        "val_ce_sample_weighted": 1.1800887810772862
                      },
                      "11-20": {
                        "gradient_l2": 12.058290004730225,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5803532608695652,
                        "train_loss": 5.098159608347662,
                        "val_acc": 0.6170258620689655,
                        "val_ce_original": 0.9890049004554747,
                        "val_ce_sample_weighted": 0.9981840098726338
                      },
                      "21-30": {
                        "gradient_l2": 13.224439239501953,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6177717391304347,
                        "train_loss": 4.790629795913038,
                        "val_acc": 0.6525862068965517,
                        "val_ce_original": 0.9028905677795411,
                        "val_ce_sample_weighted": 0.9133408451902456
                      },
                      "81-90": {
                        "gradient_l2": 15.762649154663086,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6875,
                        "train_loss": 4.12863825929576,
                        "val_acc": 0.7158405172413793,
                        "val_ce_original": 0.7323030215501785,
                        "val_ce_sample_weighted": 0.7448228568866334
                      },
                      "91-100": {
                        "gradient_l2": 17.65155735015869,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6931793478260869,
                        "train_loss": 4.101778474758412,
                        "val_acc": 0.7201508620689655,
                        "val_ce_original": 0.7236237935225169,
                        "val_ce_sample_weighted": 0.7362201477946907
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.607412338256836,
                      "learning_rate": 0.001,
                      "train_acc": 0.691304347826087,
                      "train_loss": 4.087491393089294,
                      "val_acc": 0.7338362068965517,
                      "val_ce_original": 0.7189972698688507,
                      "val_ce_sample_weighted": 0.73127573009195
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-K-BNCI2014001-seed2-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.947517204284669,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5103260869565217,
                        "train_loss": 5.5990362224907715,
                        "val_acc": 0.5591594827586207,
                        "val_ce_original": 1.1232224412759146,
                        "val_ce_sample_weighted": 1.1282670349910344
                      },
                      "11-20": {
                        "gradient_l2": 14.472977352142333,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6173641304347826,
                        "train_loss": 4.851262383625425,
                        "val_acc": 0.6645474137931034,
                        "val_ce_original": 0.9252390015125274,
                        "val_ce_sample_weighted": 0.9326892032705505
                      },
                      "21-30": {
                        "gradient_l2": 14.356559085845948,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6512228260869565,
                        "train_loss": 4.548497886493289,
                        "val_acc": 0.6934267241379309,
                        "val_ce_original": 0.8375943080584207,
                        "val_ce_sample_weighted": 0.8458265370336072
                      },
                      "81-90": {
                        "gradient_l2": 18.290299129486083,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7211413043478261,
                        "train_loss": 3.880427083475836,
                        "val_acc": 0.7641163793103448,
                        "val_ce_original": 0.6596359767516454,
                        "val_ce_sample_weighted": 0.6694986018641242
                      },
                      "91-100": {
                        "gradient_l2": 17.14515495300293,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7207065217391304,
                        "train_loss": 3.857446643812903,
                        "val_acc": 0.7659482758620689,
                        "val_ce_original": 0.6471920438607534,
                        "val_ce_sample_weighted": 0.6570278919976333
                      }
                    },
                    "selected": {
                      "gradient_l2": 23.402034759521484,
                      "learning_rate": 0.001,
                      "train_acc": 0.7165760869565218,
                      "train_loss": 3.8574093169179458,
                      "val_acc": 0.7780172413793104,
                      "val_ce_original": 0.6381401518980662,
                      "val_ce_sample_weighted": 0.6477417801988536
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-K-BNCI2014001-seed2-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.217137813568115,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.515625,
                        "train_loss": 5.555208525986507,
                        "val_acc": 0.549353448275862,
                        "val_ce_original": 1.1187235609690347,
                        "val_ce_sample_weighted": 1.1234974244545246
                      },
                      "11-20": {
                        "gradient_l2": 13.889012718200684,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6156521739130435,
                        "train_loss": 4.8232302098438655,
                        "val_acc": 0.6564655172413791,
                        "val_ce_original": 0.9292517185211182,
                        "val_ce_sample_weighted": 0.936520399718449
                      },
                      "21-30": {
                        "gradient_l2": 13.245744800567627,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6499728260869565,
                        "train_loss": 4.537359200263846,
                        "val_acc": 0.6884698275862069,
                        "val_ce_original": 0.8495859412352245,
                        "val_ce_sample_weighted": 0.8581530482604587
                      },
                      "81-90": {
                        "gradient_l2": 16.614967155456544,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7208967391304347,
                        "train_loss": 3.862296493711143,
                        "val_acc": 0.7507543103448275,
                        "val_ce_original": 0.672759051322937,
                        "val_ce_sample_weighted": 0.6829837717886628
                      },
                      "91-100": {
                        "gradient_l2": 18.01093988418579,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7252989130434783,
                        "train_loss": 3.825758896202877,
                        "val_acc": 0.7540948275862069,
                        "val_ce_original": 0.6642722392082214,
                        "val_ce_sample_weighted": 0.6745869710527617
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.98870086669922,
                      "learning_rate": 0.001,
                      "train_acc": 0.7320652173913044,
                      "train_loss": 3.7947208141458444,
                      "val_acc": 0.7672413793103449,
                      "val_ce_original": 0.6566554049650828,
                      "val_ce_sample_weighted": 0.6668475886871075
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-K-BNCI2014001-seed2-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.011011028289795,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5141304347826086,
                        "train_loss": 5.57254785669261,
                        "val_acc": 0.5573275862068965,
                        "val_ce_original": 1.1217405231793722,
                        "val_ce_sample_weighted": 1.1268935920863314
                      },
                      "11-20": {
                        "gradient_l2": 13.870512866973877,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6258423913043478,
                        "train_loss": 4.7883984409529585,
                        "val_acc": 0.678771551724138,
                        "val_ce_original": 0.9048017779986063,
                        "val_ce_sample_weighted": 0.9127694851365582
                      },
                      "21-30": {
                        "gradient_l2": 14.247867965698243,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6609782608695652,
                        "train_loss": 4.479304478908407,
                        "val_acc": 0.7155172413793103,
                        "val_ce_original": 0.8183115875720978,
                        "val_ce_sample_weighted": 0.8273174470868604
                      },
                      "81-90": {
                        "gradient_l2": 19.423283195495607,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7268749999999999,
                        "train_loss": 3.84757678344332,
                        "val_acc": 0.7729525862068966,
                        "val_ce_original": 0.6538821206490198,
                        "val_ce_sample_weighted": 0.664439000960054
                      },
                      "91-100": {
                        "gradient_l2": 20.7762113571167,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7276086956521739,
                        "train_loss": 3.808780248822837,
                        "val_acc": 0.7688577586206896,
                        "val_ce_original": 0.656613649725914,
                        "val_ce_sample_weighted": 0.6674667008991899
                      }
                    },
                    "selected": {
                      "gradient_l2": 26.90624237060547,
                      "learning_rate": 0.001,
                      "train_acc": 0.7285326086956522,
                      "train_loss": 3.868406053247123,
                      "val_acc": 0.7887931034482759,
                      "val_ce_original": 0.6442109247048696,
                      "val_ce_sample_weighted": 0.6549481821471247
                    },
                    "selected_epoch": 85,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-K-BNCI2014001-seed2-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.238549613952637,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5016847826086956,
                        "train_loss": 5.632501838125031,
                        "val_acc": 0.5364224137931034,
                        "val_ce_original": 1.1394454101721447,
                        "val_ce_sample_weighted": 1.1440631299183286
                      },
                      "11-20": {
                        "gradient_l2": 11.072700691223144,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5987771739130434,
                        "train_loss": 4.935539477446983,
                        "val_acc": 0.6297413793103448,
                        "val_ce_original": 0.9648376619815828,
                        "val_ce_sample_weighted": 0.9721760001675837
                      },
                      "21-30": {
                        "gradient_l2": 11.87963581085205,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6283695652173913,
                        "train_loss": 4.662071464801658,
                        "val_acc": 0.6625000000000001,
                        "val_ce_original": 0.8908239154020945,
                        "val_ce_sample_weighted": 0.8994548814050083
                      },
                      "81-90": {
                        "gradient_l2": 16.013940238952635,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7027445652173913,
                        "train_loss": 4.017353859029968,
                        "val_acc": 0.7352370689655172,
                        "val_ce_original": 0.7084771305322647,
                        "val_ce_sample_weighted": 0.7193508437995253
                      },
                      "91-100": {
                        "gradient_l2": 15.42318515777588,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.701820652173913,
                        "train_loss": 3.9871092582571093,
                        "val_acc": 0.7340517241379311,
                        "val_ce_original": 0.7011976285775502,
                        "val_ce_sample_weighted": 0.7125597307394291
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.192899703979492,
                      "learning_rate": 0.001,
                      "train_acc": 0.7119565217391305,
                      "train_loss": 3.966782306802684,
                      "val_acc": 0.7478448275862069,
                      "val_ce_original": 0.6937465151151021,
                      "val_ce_sample_weighted": 0.7051670489640072
                    },
                    "selected_epoch": 96,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-K-BNCI2014001-seed2-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 8.349084377288818,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.47622282608695654,
                        "train_loss": 5.781016276622641,
                        "val_acc": 0.5213362068965518,
                        "val_ce_original": 1.1729725639025372,
                        "val_ce_sample_weighted": 1.1771391924085288
                      },
                      "11-20": {
                        "gradient_l2": 11.022833347320557,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5798913043478261,
                        "train_loss": 5.117218731189596,
                        "val_acc": 0.6231681034482758,
                        "val_ce_original": 0.9986939036846161,
                        "val_ce_sample_weighted": 1.005010477633312
                      },
                      "21-30": {
                        "gradient_l2": 11.875677299499511,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6172826086956522,
                        "train_loss": 4.795284562275327,
                        "val_acc": 0.6592672413793104,
                        "val_ce_original": 0.9130424900849661,
                        "val_ce_sample_weighted": 0.9208381957021252
                      },
                      "81-90": {
                        "gradient_l2": 16.67784767150879,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6973641304347826,
                        "train_loss": 4.094845469244595,
                        "val_acc": 0.7351293103448275,
                        "val_ce_original": 0.7116493980089824,
                        "val_ce_sample_weighted": 0.7219428253584894
                      },
                      "91-100": {
                        "gradient_l2": 16.347670364379884,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7009239130434782,
                        "train_loss": 4.053371057839229,
                        "val_acc": 0.7331896551724139,
                        "val_ce_original": 0.7122949806849161,
                        "val_ce_sample_weighted": 0.7231996084081715
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.135144233703613,
                      "learning_rate": 0.001,
                      "train_acc": 0.6942934782608695,
                      "train_loss": 4.048025830038663,
                      "val_acc": 0.7510775862068966,
                      "val_ce_original": 0.6924835622310639,
                      "val_ce_sample_weighted": 0.7023146830756088
                    },
                    "selected_epoch": 86,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-K-BNCI2014001-seed2-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.219692087173462,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4825271739130434,
                        "train_loss": 5.749049644634642,
                        "val_acc": 0.5135775862068966,
                        "val_ce_original": 1.1808107233047487,
                        "val_ce_sample_weighted": 1.1832326601291525
                      },
                      "11-20": {
                        "gradient_l2": 13.462974071502686,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5904076086956522,
                        "train_loss": 5.0228653800898595,
                        "val_acc": 0.6148706896551724,
                        "val_ce_original": 0.9987161699930829,
                        "val_ce_sample_weighted": 1.0009688541806978
                      },
                      "21-30": {
                        "gradient_l2": 13.204837226867676,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6185869565217391,
                        "train_loss": 4.739911148054848,
                        "val_acc": 0.6530172413793103,
                        "val_ce_original": 0.9242783490816752,
                        "val_ce_sample_weighted": 0.9255879026034781
                      },
                      "81-90": {
                        "gradient_l2": 17.17936782836914,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6942663043478261,
                        "train_loss": 4.039066297843538,
                        "val_acc": 0.7129310344827585,
                        "val_ce_original": 0.7530869372685751,
                        "val_ce_sample_weighted": 0.753808068406993
                      },
                      "91-100": {
                        "gradient_l2": 15.603276252746582,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6984510869565218,
                        "train_loss": 3.9851434086931166,
                        "val_acc": 0.7157327586206897,
                        "val_ce_original": 0.7443663060665131,
                        "val_ce_sample_weighted": 0.7448239663551594
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.164161682128906,
                      "learning_rate": 0.001,
                      "train_acc": 0.6989130434782609,
                      "train_loss": 3.9872459132095863,
                      "val_acc": 0.7262931034482759,
                      "val_ce_original": 0.7393147110939026,
                      "val_ce_sample_weighted": 0.7405620422856561
                    },
                    "selected_epoch": 96,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed1-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.626107215881348,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4848641304347826,
                        "train_loss": 5.763851241407724,
                        "val_acc": 0.5487068965517241,
                        "val_ce_original": 1.1549833607673645,
                        "val_ce_sample_weighted": 1.1563831826736188
                      },
                      "11-20": {
                        "gradient_l2": 13.49885540008545,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5926902173913042,
                        "train_loss": 5.021615204317817,
                        "val_acc": 0.6436422413793104,
                        "val_ce_original": 0.963990213473638,
                        "val_ce_sample_weighted": 0.9663202953749689
                      },
                      "21-30": {
                        "gradient_l2": 14.955047607421875,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6302717391304349,
                        "train_loss": 4.712520766258241,
                        "val_acc": 0.6807112068965517,
                        "val_ce_original": 0.8749271255731582,
                        "val_ce_sample_weighted": 0.8774905957024671
                      },
                      "81-90": {
                        "gradient_l2": 15.763108730316162,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7008967391304347,
                        "train_loss": 4.058985981447944,
                        "val_acc": 0.7342672413793103,
                        "val_ce_original": 0.7218847600618998,
                        "val_ce_sample_weighted": 0.7251103964345208
                      },
                      "91-100": {
                        "gradient_l2": 14.955020809173584,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7040760869565218,
                        "train_loss": 4.024137163984364,
                        "val_acc": 0.7359913793103449,
                        "val_ce_original": 0.7174716792503993,
                        "val_ce_sample_weighted": 0.7206238308857226
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.047682762145996,
                      "learning_rate": 0.001,
                      "train_acc": 0.6983695652173914,
                      "train_loss": 4.0440590833795484,
                      "val_acc": 0.7543103448275862,
                      "val_ce_original": 0.7093723913033804,
                      "val_ce_sample_weighted": 0.7111875291528373
                    },
                    "selected_epoch": 97,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed1-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.144948863983155,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5069836956521739,
                        "train_loss": 5.609347217658471,
                        "val_acc": 0.5904094827586206,
                        "val_ce_original": 1.1131722156206767,
                        "val_ce_sample_weighted": 1.1139542805737466
                      },
                      "11-20": {
                        "gradient_l2": 15.655692291259765,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6164673913043479,
                        "train_loss": 4.833553520564375,
                        "val_acc": 0.6842672413793103,
                        "val_ce_original": 0.9041562596956888,
                        "val_ce_sample_weighted": 0.9047638893127441
                      },
                      "21-30": {
                        "gradient_l2": 14.62222661972046,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6508423913043477,
                        "train_loss": 4.535636463247497,
                        "val_acc": 0.710344827586207,
                        "val_ce_original": 0.8169391077756881,
                        "val_ce_sample_weighted": 0.8180511632869985
                      },
                      "81-90": {
                        "gradient_l2": 16.324221706390382,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7259782608695652,
                        "train_loss": 3.84593072060881,
                        "val_acc": 0.7690732758620691,
                        "val_ce_original": 0.6565440609057746,
                        "val_ce_sample_weighted": 0.6580302548819574
                      },
                      "91-100": {
                        "gradient_l2": 16.826695823669432,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.733070652173913,
                        "train_loss": 3.80400241037895,
                        "val_acc": 0.775646551724138,
                        "val_ce_original": 0.6429484087228775,
                        "val_ce_sample_weighted": 0.6441033468164246
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.432018280029297,
                      "learning_rate": 0.001,
                      "train_acc": 0.7304347826086957,
                      "train_loss": 3.810788335471318,
                      "val_acc": 0.7877155172413793,
                      "val_ce_original": 0.6266116400559744,
                      "val_ce_sample_weighted": 0.6279383610034811
                    },
                    "selected_epoch": 92,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed1-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.27800030708313,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.47176630434782607,
                        "train_loss": 5.798010091946042,
                        "val_acc": 0.5317887931034483,
                        "val_ce_original": 1.1735358166694643,
                        "val_ce_sample_weighted": 1.1749526188291353
                      },
                      "11-20": {
                        "gradient_l2": 12.482999324798584,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5773369565217391,
                        "train_loss": 5.105357720523045,
                        "val_acc": 0.634051724137931,
                        "val_ce_original": 0.9915183945496878,
                        "val_ce_sample_weighted": 0.9941433955883158
                      },
                      "21-30": {
                        "gradient_l2": 13.405072498321534,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.61125,
                        "train_loss": 4.8093804992478475,
                        "val_acc": 0.6653017241379311,
                        "val_ce_original": 0.9087625157833099,
                        "val_ce_sample_weighted": 0.9122747456205303
                      },
                      "81-90": {
                        "gradient_l2": 15.614186668395996,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6847826086956521,
                        "train_loss": 4.162954643677021,
                        "val_acc": 0.7272629310344828,
                        "val_ce_original": 0.7422738786538442,
                        "val_ce_sample_weighted": 0.7456057906150818
                      },
                      "91-100": {
                        "gradient_l2": 16.47758960723877,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6897010869565218,
                        "train_loss": 4.128401007734496,
                        "val_acc": 0.7264008620689656,
                        "val_ce_original": 0.7341975369056065,
                        "val_ce_sample_weighted": 0.7374075427137573
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.688551902770996,
                      "learning_rate": 0.001,
                      "train_acc": 0.6951086956521739,
                      "train_loss": 4.179010958507143,
                      "val_acc": 0.740301724137931,
                      "val_ce_original": 0.726163923740387,
                      "val_ce_sample_weighted": 0.7308955685845737
                    },
                    "selected_epoch": 86,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed1-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.536443996429444,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.49913043478260877,
                        "train_loss": 5.653596600170793,
                        "val_acc": 0.5546336206896552,
                        "val_ce_original": 1.133894200325012,
                        "val_ce_sample_weighted": 1.1346141060878492
                      },
                      "11-20": {
                        "gradient_l2": 13.349507045745849,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6167119565217392,
                        "train_loss": 4.8492489346142476,
                        "val_acc": 0.6726293103448275,
                        "val_ce_original": 0.921331844329834,
                        "val_ce_sample_weighted": 0.9224965348325925
                      },
                      "21-30": {
                        "gradient_l2": 13.469994831085206,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6510326086956522,
                        "train_loss": 4.535289532973849,
                        "val_acc": 0.696551724137931,
                        "val_ce_original": 0.8349801202615103,
                        "val_ce_sample_weighted": 0.8364515493656027
                      },
                      "81-90": {
                        "gradient_l2": 16.396678733825684,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.717391304347826,
                        "train_loss": 3.902824339373358,
                        "val_acc": 0.7526939655172413,
                        "val_ce_original": 0.6811161983013154,
                        "val_ce_sample_weighted": 0.6810658641930285
                      },
                      "91-100": {
                        "gradient_l2": 16.795877361297606,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7183152173913043,
                        "train_loss": 3.854937172347101,
                        "val_acc": 0.7585129310344827,
                        "val_ce_original": 0.6699252384901048,
                        "val_ce_sample_weighted": 0.6701262848130588
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.867446899414062,
                      "learning_rate": 0.001,
                      "train_acc": 0.7130434782608696,
                      "train_loss": 3.8468586411969414,
                      "val_acc": 0.7758620689655172,
                      "val_ce_original": 0.6571741620699565,
                      "val_ce_sample_weighted": 0.6572511771629597
                    },
                    "selected_epoch": 100,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed1-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.85026273727417,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.49807065217391305,
                        "train_loss": 5.638616844703412,
                        "val_acc": 0.5576508620689655,
                        "val_ce_original": 1.1250171061356862,
                        "val_ce_sample_weighted": 1.125953494063739
                      },
                      "11-20": {
                        "gradient_l2": 13.078543281555175,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6099184782608695,
                        "train_loss": 4.868817069612701,
                        "val_acc": 0.6627155172413793,
                        "val_ce_original": 0.9200380694866179,
                        "val_ce_sample_weighted": 0.9215952928723959
                      },
                      "21-30": {
                        "gradient_l2": 12.971959590911865,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6471467391304347,
                        "train_loss": 4.556005597525629,
                        "val_acc": 0.6911637931034483,
                        "val_ce_original": 0.8337256518999736,
                        "val_ce_sample_weighted": 0.8353277428396817
                      },
                      "81-90": {
                        "gradient_l2": 18.203175354003907,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7208152173913043,
                        "train_loss": 3.885618630770979,
                        "val_acc": 0.7662715517241379,
                        "val_ce_original": 0.6603185544411342,
                        "val_ce_sample_weighted": 0.6607832814085073
                      },
                      "91-100": {
                        "gradient_l2": 16.20346565246582,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7246739130434783,
                        "train_loss": 3.833120338670139,
                        "val_acc": 0.7699353448275862,
                        "val_ce_original": 0.6569214890400568,
                        "val_ce_sample_weighted": 0.6579842061832032
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.197020530700684,
                      "learning_rate": 0.001,
                      "train_acc": 0.73125,
                      "train_loss": 3.8268292114652436,
                      "val_acc": 0.7790948275862069,
                      "val_ce_original": 0.6442596197128296,
                      "val_ce_sample_weighted": 0.6450698725108442
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed1-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.145357036590577,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4979076086956522,
                        "train_loss": 5.646637863948428,
                        "val_acc": 0.5681034482758621,
                        "val_ce_original": 1.125364070336024,
                        "val_ce_sample_weighted": 1.1265337204111034
                      },
                      "11-20": {
                        "gradient_l2": 14.165624046325684,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6159510869565217,
                        "train_loss": 4.846303256626787,
                        "val_acc": 0.6815732758620691,
                        "val_ce_original": 0.9076537617047629,
                        "val_ce_sample_weighted": 0.9100256769821561
                      },
                      "21-30": {
                        "gradient_l2": 13.891290855407714,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6584510869565217,
                        "train_loss": 4.515009623971478,
                        "val_acc": 0.715948275862069,
                        "val_ce_original": 0.8117741521199544,
                        "val_ce_sample_weighted": 0.8146283647109722
                      },
                      "81-90": {
                        "gradient_l2": 18.389311695098876,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7275815217391304,
                        "train_loss": 3.810455018898537,
                        "val_acc": 0.7648706896551725,
                        "val_ce_original": 0.6520005828142167,
                        "val_ce_sample_weighted": 0.6539332348724891
                      },
                      "91-100": {
                        "gradient_l2": 17.29843406677246,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7330163043478262,
                        "train_loss": 3.770934788523049,
                        "val_acc": 0.7696120689655173,
                        "val_ce_original": 0.6395753914117812,
                        "val_ce_sample_weighted": 0.6417051481789556
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.951061248779297,
                      "learning_rate": 0.001,
                      "train_acc": 0.7336956521739131,
                      "train_loss": 3.7751276698605767,
                      "val_acc": 0.7801724137931034,
                      "val_ce_original": 0.630135973294576,
                      "val_ce_sample_weighted": 0.6321156497659355
                    },
                    "selected_epoch": 87,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed1-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.742547607421875,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.48567934782608696,
                        "train_loss": 5.701138199608901,
                        "val_acc": 0.5465517241379311,
                        "val_ce_original": 1.1412708365917204,
                        "val_ce_sample_weighted": 1.1428525153932898
                      },
                      "11-20": {
                        "gradient_l2": 12.439755058288574,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5945108695652175,
                        "train_loss": 4.9835451660485095,
                        "val_acc": 0.6476293103448276,
                        "val_ce_original": 0.9560014661153158,
                        "val_ce_sample_weighted": 0.9583870735661737
                      },
                      "21-30": {
                        "gradient_l2": 13.87832612991333,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6301358695652174,
                        "train_loss": 4.697630211402631,
                        "val_acc": 0.6786637931034483,
                        "val_ce_original": 0.871613781650861,
                        "val_ce_sample_weighted": 0.8737609441938071
                      },
                      "81-90": {
                        "gradient_l2": 15.5533278465271,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7012228260869565,
                        "train_loss": 4.0210836574949065,
                        "val_acc": 0.7336206896551725,
                        "val_ce_original": 0.7153481668233871,
                        "val_ce_sample_weighted": 0.7166700990035616
                      },
                      "91-100": {
                        "gradient_l2": 16.54119234085083,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7076630434782608,
                        "train_loss": 3.9808369467998377,
                        "val_acc": 0.7420258620689655,
                        "val_ce_original": 0.6932834521929423,
                        "val_ce_sample_weighted": 0.6947956777852157
                      }
                    },
                    "selected": {
                      "gradient_l2": 10.738236427307129,
                      "learning_rate": 0.001,
                      "train_acc": 0.7084239130434783,
                      "train_loss": 3.9803833632633605,
                      "val_acc": 0.75,
                      "val_ce_original": 0.6901648302872976,
                      "val_ce_sample_weighted": 0.6910825083995688
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed1-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.218156766891479,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.47347826086956524,
                        "train_loss": 5.805632777871757,
                        "val_acc": 0.5276939655172412,
                        "val_ce_original": 1.1734885982672374,
                        "val_ce_sample_weighted": 1.1747376478951552
                      },
                      "11-20": {
                        "gradient_l2": 12.510408687591553,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5783152173913043,
                        "train_loss": 5.116551522550912,
                        "val_acc": 0.6257543103448276,
                        "val_ce_original": 0.9943433984120686,
                        "val_ce_sample_weighted": 0.9968739678119792
                      },
                      "21-30": {
                        "gradient_l2": 13.03381290435791,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6177989130434783,
                        "train_loss": 4.814837958894928,
                        "val_acc": 0.6614224137931035,
                        "val_ce_original": 0.9056220408280691,
                        "val_ce_sample_weighted": 0.9082451557290965
                      },
                      "81-90": {
                        "gradient_l2": 16.657278060913086,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6948097826086956,
                        "train_loss": 4.120780705583506,
                        "val_acc": 0.7351293103448275,
                        "val_ce_original": 0.7317719493309657,
                        "val_ce_sample_weighted": 0.7354824653987226
                      },
                      "91-100": {
                        "gradient_l2": 14.617140960693359,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7030434782608695,
                        "train_loss": 4.0787036887530626,
                        "val_acc": 0.7420258620689656,
                        "val_ce_original": 0.7123736800750097,
                        "val_ce_sample_weighted": 0.7159243824153111
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.781253814697266,
                      "learning_rate": 0.001,
                      "train_acc": 0.7008152173913044,
                      "train_loss": 4.07809552242016,
                      "val_acc": 0.7521551724137931,
                      "val_ce_original": 0.6912081003189087,
                      "val_ce_sample_weighted": 0.6956012433972852
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed1-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.222744274139405,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.47866847826086956,
                        "train_loss": 5.772647932480122,
                        "val_acc": 0.5487068965517241,
                        "val_ce_original": 1.1595158751805623,
                        "val_ce_sample_weighted": 1.161403500006117
                      },
                      "11-20": {
                        "gradient_l2": 12.797116661071778,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5851902173913044,
                        "train_loss": 5.046925240549548,
                        "val_acc": 0.6363146551724138,
                        "val_ce_original": 0.9786887149016061,
                        "val_ce_sample_weighted": 0.9821177616201601
                      },
                      "21-30": {
                        "gradient_l2": 12.766888618469238,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6161956521739131,
                        "train_loss": 4.76450905758759,
                        "val_acc": 0.6705818965517241,
                        "val_ce_original": 0.8946636176109314,
                        "val_ce_sample_weighted": 0.8980511537913618
                      },
                      "81-90": {
                        "gradient_l2": 15.958013820648194,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6989945652173913,
                        "train_loss": 4.064049663625915,
                        "val_acc": 0.7307112068965518,
                        "val_ce_original": 0.7327652277549108,
                        "val_ce_sample_weighted": 0.7397989295679948
                      },
                      "91-100": {
                        "gradient_l2": 15.040804672241212,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7,
                        "train_loss": 4.023689425813741,
                        "val_acc": 0.7428879310344827,
                        "val_ce_original": 0.7144083793958028,
                        "val_ce_sample_weighted": 0.7211414787276038
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.888093948364258,
                      "learning_rate": 0.001,
                      "train_acc": 0.6953804347826087,
                      "train_loss": 4.007538894127155,
                      "val_acc": 0.7543103448275862,
                      "val_ce_original": 0.6898696978886922,
                      "val_ce_sample_weighted": 0.6962349003758924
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
                        "gradient_l2": 9.610065078735351,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.49138586956521746,
                        "train_loss": 5.718367314338684,
                        "val_acc": 0.528448275862069,
                        "val_ce_original": 1.161630507707596,
                        "val_ce_sample_weighted": 1.167708411298949
                      },
                      "11-20": {
                        "gradient_l2": 12.714265727996827,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6007336956521738,
                        "train_loss": 4.984187145890861,
                        "val_acc": 0.6360991379310346,
                        "val_ce_original": 0.9677529263496399,
                        "val_ce_sample_weighted": 0.976872688737409
                      },
                      "21-30": {
                        "gradient_l2": 13.393830585479737,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6325000000000001,
                        "train_loss": 4.663381679715782,
                        "val_acc": 0.6717672413793104,
                        "val_ce_original": 0.8817201681931813,
                        "val_ce_sample_weighted": 0.8919118336562454
                      },
                      "81-90": {
                        "gradient_l2": 14.223881244659424,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7022554347826085,
                        "train_loss": 4.033290373867955,
                        "val_acc": 0.7314655172413793,
                        "val_ce_original": 0.7133711798985799,
                        "val_ce_sample_weighted": 0.7246067375972353
                      },
                      "91-100": {
                        "gradient_l2": 14.531222248077393,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.705461956521739,
                        "train_loss": 4.0242634522503815,
                        "val_acc": 0.7254310344827586,
                        "val_ce_original": 0.715334983666738,
                        "val_ce_sample_weighted": 0.7267851911742113
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.046171188354492,
                      "learning_rate": 0.001,
                      "train_acc": 0.6994565217391304,
                      "train_loss": 4.046597246466012,
                      "val_acc": 0.7489224137931034,
                      "val_ce_original": 0.7011355598767598,
                      "val_ce_sample_weighted": 0.7124428975171057
                    },
                    "selected_epoch": 88,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed2-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.64394121170044,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5149728260869566,
                        "train_loss": 5.580901027547901,
                        "val_acc": 0.5639008620689656,
                        "val_ce_original": 1.1122434568405153,
                        "val_ce_sample_weighted": 1.1162826998480433
                      },
                      "11-20": {
                        "gradient_l2": 12.980002117156982,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6235326086956522,
                        "train_loss": 4.796874241171212,
                        "val_acc": 0.671228448275862,
                        "val_ce_original": 0.9065544056892396,
                        "val_ce_sample_weighted": 0.9124155311748898
                      },
                      "21-30": {
                        "gradient_l2": 14.060133266448975,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.659320652173913,
                        "train_loss": 4.474142489351076,
                        "val_acc": 0.7009698275862069,
                        "val_ce_original": 0.8181174866358439,
                        "val_ce_sample_weighted": 0.8253164953198926
                      },
                      "81-90": {
                        "gradient_l2": 15.773458576202392,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7366032608695652,
                        "train_loss": 3.7718909822661297,
                        "val_acc": 0.7588362068965517,
                        "val_ce_original": 0.6403052588303885,
                        "val_ce_sample_weighted": 0.6484725954203769
                      },
                      "91-100": {
                        "gradient_l2": 16.562478923797606,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7385326086956522,
                        "train_loss": 3.7444076447651304,
                        "val_acc": 0.7670258620689654,
                        "val_ce_original": 0.6270667016506195,
                        "val_ce_sample_weighted": 0.6348210651299049
                      }
                    },
                    "selected": {
                      "gradient_l2": 11.865534782409668,
                      "learning_rate": 0.001,
                      "train_acc": 0.725,
                      "train_loss": 3.7821188384088975,
                      "val_acc": 0.7844827586206896,
                      "val_ce_original": 0.6187492350737254,
                      "val_ce_sample_weighted": 0.6259676248862825
                    },
                    "selected_epoch": 88,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed2-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.969965982437134,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.47195652173913044,
                        "train_loss": 5.797034870345017,
                        "val_acc": 0.517780172413793,
                        "val_ce_original": 1.177156102259954,
                        "val_ce_sample_weighted": 1.1827322976342565
                      },
                      "11-20": {
                        "gradient_l2": 12.15938310623169,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5815760869565217,
                        "train_loss": 5.0965915367521095,
                        "val_acc": 0.622844827586207,
                        "val_ce_original": 0.9914057902495067,
                        "val_ce_sample_weighted": 1.0000722247978735
                      },
                      "21-30": {
                        "gradient_l2": 12.755025386810303,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6177717391304348,
                        "train_loss": 4.780258980290642,
                        "val_acc": 0.6515086206896552,
                        "val_ce_original": 0.9023466169834137,
                        "val_ce_sample_weighted": 0.9122921976549871
                      },
                      "81-90": {
                        "gradient_l2": 15.031160926818847,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.688641304347826,
                        "train_loss": 4.112060308456421,
                        "val_acc": 0.7173491379310345,
                        "val_ce_original": 0.7241522663831711,
                        "val_ce_sample_weighted": 0.7350474923849106
                      },
                      "91-100": {
                        "gradient_l2": 16.71882266998291,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6935326086956521,
                        "train_loss": 4.089885614247157,
                        "val_acc": 0.7246767241379312,
                        "val_ce_original": 0.7144252393643061,
                        "val_ce_sample_weighted": 0.7256317535351064
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.862157821655273,
                      "learning_rate": 0.001,
                      "train_acc": 0.7032608695652174,
                      "train_loss": 4.0801002691532,
                      "val_acc": 0.740301724137931,
                      "val_ce_original": 0.704323281844457,
                      "val_ce_sample_weighted": 0.7157708344788387
                    },
                    "selected_epoch": 99,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed2-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.132957410812377,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5077445652173913,
                        "train_loss": 5.612876690667251,
                        "val_acc": 0.5585129310344827,
                        "val_ce_original": 1.1265677547454835,
                        "val_ce_sample_weighted": 1.1312326310009793
                      },
                      "11-20": {
                        "gradient_l2": 13.662104320526122,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6160054347826087,
                        "train_loss": 4.846961836979307,
                        "val_acc": 0.6606681034482758,
                        "val_ce_original": 0.9273915155728657,
                        "val_ce_sample_weighted": 0.9344730192217332
                      },
                      "21-30": {
                        "gradient_l2": 13.747449970245361,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6520652173913044,
                        "train_loss": 4.538195704591685,
                        "val_acc": 0.6923491379310345,
                        "val_ce_original": 0.8400189467271169,
                        "val_ce_sample_weighted": 0.8478204955314768
                      },
                      "81-90": {
                        "gradient_l2": 18.73388042449951,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7228260869565217,
                        "train_loss": 3.870364361795886,
                        "val_acc": 0.7632543103448276,
                        "val_ce_original": 0.6628917495409647,
                        "val_ce_sample_weighted": 0.6723511062819383
                      },
                      "91-100": {
                        "gradient_l2": 15.868918514251709,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7220108695652174,
                        "train_loss": 3.8467692753364298,
                        "val_acc": 0.7626077586206896,
                        "val_ce_original": 0.655528545777003,
                        "val_ce_sample_weighted": 0.6648674579529926
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.99140167236328,
                      "learning_rate": 0.001,
                      "train_acc": 0.7239130434782609,
                      "train_loss": 3.8432187006391327,
                      "val_acc": 0.7769396551724138,
                      "val_ce_original": 0.6420872350533803,
                      "val_ce_sample_weighted": 0.6513213371408397
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed2-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.045335626602172,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5140217391304347,
                        "train_loss": 5.5559720499762175,
                        "val_acc": 0.5512931034482759,
                        "val_ce_original": 1.11800541361173,
                        "val_ce_sample_weighted": 1.122534791148942
                      },
                      "11-20": {
                        "gradient_l2": 12.929587936401367,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6126358695652174,
                        "train_loss": 4.839344094950578,
                        "val_acc": 0.6507543103448276,
                        "val_ce_original": 0.9347906263669332,
                        "val_ce_sample_weighted": 0.9413952488323737
                      },
                      "21-30": {
                        "gradient_l2": 12.171126461029052,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6512228260869565,
                        "train_loss": 4.534763620639669,
                        "val_acc": 0.6918103448275862,
                        "val_ce_original": 0.8465767125288645,
                        "val_ce_sample_weighted": 0.8543588258069136
                      },
                      "81-90": {
                        "gradient_l2": 17.352293491363525,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7201630434782609,
                        "train_loss": 3.850634302353037,
                        "val_acc": 0.7524784482758621,
                        "val_ce_original": 0.671659842133522,
                        "val_ce_sample_weighted": 0.6807485984317188
                      },
                      "91-100": {
                        "gradient_l2": 17.22634086608887,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7229619565217391,
                        "train_loss": 3.817612691994371,
                        "val_acc": 0.7494612068965517,
                        "val_ce_original": 0.6696359215180079,
                        "val_ce_sample_weighted": 0.6789484147367806
                      }
                    },
                    "selected": {
                      "gradient_l2": 27.268709182739258,
                      "learning_rate": 0.001,
                      "train_acc": 0.7168478260869565,
                      "train_loss": 3.858934973848277,
                      "val_acc": 0.7672413793103449,
                      "val_ce_original": 0.6618446270624797,
                      "val_ce_sample_weighted": 0.6714260732305461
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
                        "gradient_l2": 9.745988273620606,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5122282608695652,
                        "train_loss": 5.575289998383357,
                        "val_acc": 0.5554956896551724,
                        "val_ce_original": 1.1227762067317963,
                        "val_ce_sample_weighted": 1.1278507989028406
                      },
                      "11-20": {
                        "gradient_l2": 12.627289962768554,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6210869565217392,
                        "train_loss": 4.811031072715233,
                        "val_acc": 0.6718750000000001,
                        "val_ce_original": 0.9152196864287058,
                        "val_ce_sample_weighted": 0.9225355448393986
                      },
                      "21-30": {
                        "gradient_l2": 13.171599960327148,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6590760869565218,
                        "train_loss": 4.494238811936872,
                        "val_acc": 0.7093750000000001,
                        "val_ce_original": 0.8197762934366862,
                        "val_ce_sample_weighted": 0.8277745986806935
                      },
                      "81-90": {
                        "gradient_l2": 18.845458793640137,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7279076086956522,
                        "train_loss": 3.838179505693501,
                        "val_acc": 0.7641163793103448,
                        "val_ce_original": 0.6565511435270309,
                        "val_ce_sample_weighted": 0.6667750121190631
                      },
                      "91-100": {
                        "gradient_l2": 18.865737533569337,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7277445652173913,
                        "train_loss": 3.811079412493213,
                        "val_acc": 0.7676724137931035,
                        "val_ce_original": 0.6524786482254663,
                        "val_ce_sample_weighted": 0.6626709010066657
                      }
                    },
                    "selected": {
                      "gradient_l2": 25.931827545166016,
                      "learning_rate": 0.001,
                      "train_acc": 0.7375,
                      "train_loss": 3.8427818027035943,
                      "val_acc": 0.78125,
                      "val_ce_original": 0.6269517640272776,
                      "val_ce_sample_weighted": 0.6365960682260579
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
                        "gradient_l2": 9.035955953598023,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5019021739130435,
                        "train_loss": 5.627245479616626,
                        "val_acc": 0.5379310344827587,
                        "val_ce_original": 1.1372829329967498,
                        "val_ce_sample_weighted": 1.1417268919533696
                      },
                      "11-20": {
                        "gradient_l2": 10.407793617248535,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6019021739130436,
                        "train_loss": 4.936865381536813,
                        "val_acc": 0.6348060344827586,
                        "val_ce_original": 0.9627020645141601,
                        "val_ce_sample_weighted": 0.969446765965429
                      },
                      "21-30": {
                        "gradient_l2": 11.923342990875245,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6321467391304347,
                        "train_loss": 4.655395512334232,
                        "val_acc": 0.6660560344827586,
                        "val_ce_original": 0.8872004969914753,
                        "val_ce_sample_weighted": 0.8951782220396503
                      },
                      "81-90": {
                        "gradient_l2": 16.44607057571411,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7013858695652174,
                        "train_loss": 4.0077663072224325,
                        "val_acc": 0.7395474137931035,
                        "val_ce_original": 0.7055131288369496,
                        "val_ce_sample_weighted": 0.7161092033673977
                      },
                      "91-100": {
                        "gradient_l2": 14.461070728302001,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7005163043478261,
                        "train_loss": 3.9778253481305876,
                        "val_acc": 0.7418103448275862,
                        "val_ce_original": 0.6981799068053564,
                        "val_ce_sample_weighted": 0.7091415682743336
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.512883186340332,
                      "learning_rate": 0.001,
                      "train_acc": 0.7065217391304348,
                      "train_loss": 3.9625255362740877,
                      "val_acc": 0.7575431034482759,
                      "val_ce_original": 0.6800012707710266,
                      "val_ce_sample_weighted": 0.690319711792058
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed2-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 8.67585506439209,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.47771739130434787,
                        "train_loss": 5.780666314322373,
                        "val_acc": 0.5224137931034484,
                        "val_ce_original": 1.1713977042833963,
                        "val_ce_sample_weighted": 1.1756692740423929
                      },
                      "11-20": {
                        "gradient_l2": 11.281645965576171,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5803804347826087,
                        "train_loss": 5.106557072442154,
                        "val_acc": 0.6276939655172413,
                        "val_ce_original": 0.9915859039624533,
                        "val_ce_sample_weighted": 0.9976822158385967
                      },
                      "21-30": {
                        "gradient_l2": 12.448519802093506,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6208695652173913,
                        "train_loss": 4.7723014852096295,
                        "val_acc": 0.6610991379310345,
                        "val_ce_original": 0.908053948879242,
                        "val_ce_sample_weighted": 0.9152630135930817
                      },
                      "81-90": {
                        "gradient_l2": 16.395095539093017,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6944565217391305,
                        "train_loss": 4.090420903419626,
                        "val_acc": 0.7321120689655173,
                        "val_ce_original": 0.7172394120693206,
                        "val_ce_sample_weighted": 0.7270674639734728
                      },
                      "91-100": {
                        "gradient_l2": 17.084524822235107,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6993478260869564,
                        "train_loss": 4.041036766150902,
                        "val_acc": 0.7335129310344828,
                        "val_ce_original": 0.7037449147303899,
                        "val_ce_sample_weighted": 0.7134494308767647
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.346217155456543,
                      "learning_rate": 0.001,
                      "train_acc": 0.6866847826086957,
                      "train_loss": 4.055720703355197,
                      "val_acc": 0.7521551724137931,
                      "val_ce_original": 0.6923934578895569,
                      "val_ce_sample_weighted": 0.7017601029626255
                    },
                    "selected_epoch": 86,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed2-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 8.73216495513916,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4822826086956521,
                        "train_loss": 5.743007894220023,
                        "val_acc": 0.5170258620689656,
                        "val_ce_original": 1.1793431293964385,
                        "val_ce_sample_weighted": 1.1817012324415404
                      },
                      "11-20": {
                        "gradient_l2": 12.930460166931152,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5873097826086956,
                        "train_loss": 5.011612495060625,
                        "val_acc": 0.6178879310344827,
                        "val_ce_original": 0.9991591862837472,
                        "val_ce_sample_weighted": 1.00163673141907
                      },
                      "21-30": {
                        "gradient_l2": 12.655381107330323,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6198369565217391,
                        "train_loss": 4.710209203588551,
                        "val_acc": 0.6557112068965518,
                        "val_ce_original": 0.9167949859301249,
                        "val_ce_sample_weighted": 0.9186408252551637
                      },
                      "81-90": {
                        "gradient_l2": 16.891139221191406,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6942119565217391,
                        "train_loss": 4.036385530438917,
                        "val_acc": 0.7177801724137931,
                        "val_ce_original": 0.7469484386841456,
                        "val_ce_sample_weighted": 0.7474022460394892
                      },
                      "91-100": {
                        "gradient_l2": 15.849995231628418,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.701875,
                        "train_loss": 3.9821786428319994,
                        "val_acc": 0.7227370689655173,
                        "val_ce_original": 0.7394252588351566,
                        "val_ce_sample_weighted": 0.7392526867060826
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.624855995178223,
                      "learning_rate": 0.001,
                      "train_acc": 0.7078804347826086,
                      "train_loss": 3.9929405861887437,
                      "val_acc": 0.7392241379310345,
                      "val_ce_original": 0.7264703313509623,
                      "val_ce_sample_weighted": 0.725914766048563
                    },
                    "selected_epoch": 94,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed1-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.497706890106201,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.48847826086956514,
                        "train_loss": 5.739711467973118,
                        "val_acc": 0.5578663793103449,
                        "val_ce_original": 1.105707509915034,
                        "val_ce_sample_weighted": 1.109984835879556
                      },
                      "11-20": {
                        "gradient_l2": 14.944272232055663,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5999728260869566,
                        "train_loss": 4.997694410126785,
                        "val_acc": 0.653448275862069,
                        "val_ce_original": 0.9200858261187872,
                        "val_ce_sample_weighted": 0.9259000165709136
                      },
                      "21-30": {
                        "gradient_l2": 14.42096700668335,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6332065217391304,
                        "train_loss": 4.6950388267122465,
                        "val_acc": 0.675,
                        "val_ce_original": 0.8484494304656982,
                        "val_ce_sample_weighted": 0.8551124077418756
                      },
                      "81-90": {
                        "gradient_l2": 15.828497409820557,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6930163043478261,
                        "train_loss": 4.04135286684694,
                        "val_acc": 0.7224137931034483,
                        "val_ce_original": 0.7413637578487396,
                        "val_ce_sample_weighted": 0.7474999587083685
                      },
                      "91-100": {
                        "gradient_l2": 14.80894832611084,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6979076086956522,
                        "train_loss": 4.003454730839566,
                        "val_acc": 0.727155172413793,
                        "val_ce_original": 0.7314403182268142,
                        "val_ce_sample_weighted": 0.7372035192004566
                      }
                    },
                    "selected": {
                      "gradient_l2": 11.332267761230469,
                      "learning_rate": 0.001,
                      "train_acc": 0.6994565217391304,
                      "train_loss": 4.075500040218748,
                      "val_acc": 0.7392241379310345,
                      "val_ce_original": 0.7381001234054565,
                      "val_ce_sample_weighted": 0.7454647216303595
                    },
                    "selected_epoch": 75,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed1-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.810590314865113,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.511929347826087,
                        "train_loss": 5.5938265076999,
                        "val_acc": 0.5957974137931035,
                        "val_ce_original": 1.0672432311375935,
                        "val_ce_sample_weighted": 1.0702810180598292
                      },
                      "11-20": {
                        "gradient_l2": 14.610546112060547,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6258152173913043,
                        "train_loss": 4.813756374244033,
                        "val_acc": 0.6911637931034482,
                        "val_ce_original": 0.8707623996337255,
                        "val_ce_sample_weighted": 0.8744987405579666
                      },
                      "21-30": {
                        "gradient_l2": 14.565066051483154,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6602173913043479,
                        "train_loss": 4.489159810954127,
                        "val_acc": 0.7173491379310344,
                        "val_ce_original": 0.7963595267136891,
                        "val_ce_sample_weighted": 0.8013094610181348
                      },
                      "81-90": {
                        "gradient_l2": 17.242802619934082,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7254619565217392,
                        "train_loss": 3.801186766706664,
                        "val_acc": 0.7685344827586207,
                        "val_ce_original": 0.6765690551201502,
                        "val_ce_sample_weighted": 0.6790822670377533
                      },
                      "91-100": {
                        "gradient_l2": 16.429071140289306,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7297010869565217,
                        "train_loss": 3.7641980286302243,
                        "val_acc": 0.7737068965517242,
                        "val_ce_original": 0.6709809986750285,
                        "val_ce_sample_weighted": 0.6729129563117849
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.316662788391113,
                      "learning_rate": 0.001,
                      "train_acc": 0.7285326086956522,
                      "train_loss": 3.765303817288629,
                      "val_acc": 0.7866379310344828,
                      "val_ce_original": 0.6647896309693654,
                      "val_ce_sample_weighted": 0.6654895811245359
                    },
                    "selected_epoch": 92,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed1-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.274727249145508,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4758152173913044,
                        "train_loss": 5.773415698676273,
                        "val_acc": 0.5429956896551724,
                        "val_ce_original": 1.1274655803044638,
                        "val_ce_sample_weighted": 1.131220659716376
                      },
                      "11-20": {
                        "gradient_l2": 12.825778770446778,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5828260869565216,
                        "train_loss": 5.065113879894389,
                        "val_acc": 0.6375,
                        "val_ce_original": 0.9507159539063771,
                        "val_ce_sample_weighted": 0.9569431206275676
                      },
                      "21-30": {
                        "gradient_l2": 12.947595310211181,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6171467391304348,
                        "train_loss": 4.76815710191069,
                        "val_acc": 0.6639008620689655,
                        "val_ce_original": 0.8830513590574265,
                        "val_ce_sample_weighted": 0.8904658981438341
                      },
                      "81-90": {
                        "gradient_l2": 16.81602487564087,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6856521739130435,
                        "train_loss": 4.1308837902957,
                        "val_acc": 0.7306034482758621,
                        "val_ce_original": 0.757948722243309,
                        "val_ce_sample_weighted": 0.7639794557259001
                      },
                      "91-100": {
                        "gradient_l2": 16.882921981811524,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6867119565217392,
                        "train_loss": 4.0905704535287,
                        "val_acc": 0.7344827586206897,
                        "val_ce_original": 0.7500697898864745,
                        "val_ce_sample_weighted": 0.7561752374829918
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.056580543518066,
                      "learning_rate": 0.001,
                      "train_acc": 0.6804347826086956,
                      "train_loss": 4.078595625943151,
                      "val_acc": 0.7489224137931034,
                      "val_ce_original": 0.7418870707352956,
                      "val_ce_sample_weighted": 0.7468133301570498
                    },
                    "selected_epoch": 92,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed1-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.869016075134278,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.49760869565217386,
                        "train_loss": 5.652913563004855,
                        "val_acc": 0.5526939655172413,
                        "val_ce_original": 1.0967603039741518,
                        "val_ce_sample_weighted": 1.1000390895481766
                      },
                      "11-20": {
                        "gradient_l2": 13.617393112182617,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6202989130434783,
                        "train_loss": 4.860450981403218,
                        "val_acc": 0.6759698275862068,
                        "val_ce_original": 0.8872271637121838,
                        "val_ce_sample_weighted": 0.8922629720178143
                      },
                      "21-30": {
                        "gradient_l2": 13.485147476196289,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6548641304347826,
                        "train_loss": 4.540876060929792,
                        "val_acc": 0.7,
                        "val_ce_original": 0.8143270140886306,
                        "val_ce_sample_weighted": 0.8191415809351822
                      },
                      "81-90": {
                        "gradient_l2": 16.099752712249757,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7109782608695652,
                        "train_loss": 3.8921093837968237,
                        "val_acc": 0.7546336206896551,
                        "val_ce_original": 0.7062118911743164,
                        "val_ce_sample_weighted": 0.7065160447153551
                      },
                      "91-100": {
                        "gradient_l2": 16.391279792785646,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7145380434782609,
                        "train_loss": 3.8701020734063514,
                        "val_acc": 0.7577586206896553,
                        "val_ce_original": 0.7005950303872426,
                        "val_ce_sample_weighted": 0.7011499022615368
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.53488540649414,
                      "learning_rate": 0.001,
                      "train_acc": 0.7271739130434782,
                      "train_loss": 3.84696979769345,
                      "val_acc": 0.7661637931034483,
                      "val_ce_original": 0.6959743479887645,
                      "val_ce_sample_weighted": 0.6970408928805384
                    },
                    "selected_epoch": 94,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed1-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.708931016921998,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.49959239130434785,
                        "train_loss": 5.641523099767751,
                        "val_acc": 0.564116379310345,
                        "val_ce_original": 1.0925218586126966,
                        "val_ce_sample_weighted": 1.095546245369418
                      },
                      "11-20": {
                        "gradient_l2": 12.10770902633667,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.607961956521739,
                        "train_loss": 4.889571281959272,
                        "val_acc": 0.6684267241379309,
                        "val_ce_original": 0.9010890569289526,
                        "val_ce_sample_weighted": 0.9061399916122699
                      },
                      "21-30": {
                        "gradient_l2": 12.2154616355896,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6420923913043478,
                        "train_loss": 4.593922412806544,
                        "val_acc": 0.7022629310344828,
                        "val_ce_original": 0.8263541982571285,
                        "val_ce_sample_weighted": 0.8327316800068164
                      },
                      "81-90": {
                        "gradient_l2": 15.813508224487304,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7086956521739131,
                        "train_loss": 3.907135372326292,
                        "val_acc": 0.7603448275862069,
                        "val_ce_original": 0.696975246667862,
                        "val_ce_sample_weighted": 0.7007643839408612
                      },
                      "91-100": {
                        "gradient_l2": 15.351433753967285,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7139130434782609,
                        "train_loss": 3.8712454343664233,
                        "val_acc": 0.7630387931034484,
                        "val_ce_original": 0.688815892736117,
                        "val_ce_sample_weighted": 0.6922799229621888
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.139575004577637,
                      "learning_rate": 0.001,
                      "train_acc": 0.7084239130434783,
                      "train_loss": 3.8856603482673906,
                      "val_acc": 0.7737068965517241,
                      "val_ce_original": 0.6906093815962474,
                      "val_ce_sample_weighted": 0.6950261695631619
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed1-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.336972618103028,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5010597826086957,
                        "train_loss": 5.6294372320175174,
                        "val_acc": 0.5767241379310344,
                        "val_ce_original": 1.0834833228588105,
                        "val_ce_sample_weighted": 1.087355890150728
                      },
                      "11-20": {
                        "gradient_l2": 13.411353874206544,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6229619565217391,
                        "train_loss": 4.8086562279997205,
                        "val_acc": 0.6895474137931035,
                        "val_ce_original": 0.8684281980991363,
                        "val_ce_sample_weighted": 0.8745673935988855
                      },
                      "21-30": {
                        "gradient_l2": 13.772616004943847,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6604619565217391,
                        "train_loss": 4.4754986993197745,
                        "val_acc": 0.7225215517241379,
                        "val_ce_original": 0.7886602779229481,
                        "val_ce_sample_weighted": 0.7950096728472873
                      },
                      "81-90": {
                        "gradient_l2": 18.84363956451416,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7230706521739131,
                        "train_loss": 3.7911188470906225,
                        "val_acc": 0.7601293103448276,
                        "val_ce_original": 0.666790442665418,
                        "val_ce_sample_weighted": 0.66832178296714
                      },
                      "91-100": {
                        "gradient_l2": 15.504399013519286,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.728016304347826,
                        "train_loss": 3.7309050148931044,
                        "val_acc": 0.7716594827586207,
                        "val_ce_original": 0.6534894373019536,
                        "val_ce_sample_weighted": 0.6550668796588635
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.991595268249512,
                      "learning_rate": 0.001,
                      "train_acc": 0.7320652173913044,
                      "train_loss": 3.7568048978674002,
                      "val_acc": 0.7769396551724138,
                      "val_ce_original": 0.6501776715119679,
                      "val_ce_sample_weighted": 0.6518393816619084
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed1-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.25748348236084,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4885597826086957,
                        "train_loss": 5.692306479914434,
                        "val_acc": 0.5491379310344827,
                        "val_ce_original": 1.1087963112195331,
                        "val_ce_sample_weighted": 1.1116734303277114
                      },
                      "11-20": {
                        "gradient_l2": 11.840108489990234,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5947010869565217,
                        "train_loss": 4.985230260059752,
                        "val_acc": 0.6391163793103448,
                        "val_ce_original": 0.9301315458615621,
                        "val_ce_sample_weighted": 0.9351181145372062
                      },
                      "21-30": {
                        "gradient_l2": 12.57374677658081,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6316576086956521,
                        "train_loss": 4.685095818700461,
                        "val_acc": 0.6739224137931034,
                        "val_ce_original": 0.8584538402160009,
                        "val_ce_sample_weighted": 0.8641175502333149
                      },
                      "81-90": {
                        "gradient_l2": 14.420290279388428,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.695788043478261,
                        "train_loss": 3.994014707515979,
                        "val_acc": 0.7341594827586208,
                        "val_ce_original": 0.7382919267813366,
                        "val_ce_sample_weighted": 0.7427045715266261
                      },
                      "91-100": {
                        "gradient_l2": 14.370487117767334,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7025000000000001,
                        "train_loss": 3.9489128260776916,
                        "val_acc": 0.7432112068965517,
                        "val_ce_original": 0.7217790748675663,
                        "val_ce_sample_weighted": 0.7262263061671421
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.091498374938965,
                      "learning_rate": 0.001,
                      "train_acc": 0.7005434782608696,
                      "train_loss": 3.9576929108849885,
                      "val_acc": 0.7510775862068966,
                      "val_ce_original": 0.7141339937845866,
                      "val_ce_sample_weighted": 0.7191465558676884
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed1-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.370939254760742,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4724728260869565,
                        "train_loss": 5.810567046856058,
                        "val_acc": 0.5386853448275862,
                        "val_ce_original": 1.1462735009193419,
                        "val_ce_sample_weighted": 1.1497588056942512
                      },
                      "11-20": {
                        "gradient_l2": 12.933785915374756,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5787771739130434,
                        "train_loss": 5.116683954206007,
                        "val_acc": 0.6308189655172414,
                        "val_ce_original": 0.9699711902936299,
                        "val_ce_sample_weighted": 0.9761452479609126
                      },
                      "21-30": {
                        "gradient_l2": 12.981891441345216,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6169021739130434,
                        "train_loss": 4.810351274753439,
                        "val_acc": 0.6704741379310344,
                        "val_ce_original": 0.8975172356764476,
                        "val_ce_sample_weighted": 0.9047485626977065
                      },
                      "81-90": {
                        "gradient_l2": 14.850939178466797,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6877717391304348,
                        "train_loss": 4.11949422893853,
                        "val_acc": 0.7317887931034482,
                        "val_ce_original": 0.757947946190834,
                        "val_ce_sample_weighted": 0.7651220195252318
                      },
                      "91-100": {
                        "gradient_l2": 14.32701244354248,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.693125,
                        "train_loss": 4.07260541628147,
                        "val_acc": 0.7335129310344828,
                        "val_ce_original": 0.7504277139902115,
                        "val_ce_sample_weighted": 0.7571051128979387
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.73629379272461,
                      "learning_rate": 0.001,
                      "train_acc": 0.689945652173913,
                      "train_loss": 4.050786392442111,
                      "val_acc": 0.7446120689655172,
                      "val_ce_original": 0.7458094596862793,
                      "val_ce_sample_weighted": 0.7523894659404097
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed1-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.979513692855836,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4875,
                        "train_loss": 5.749572334618405,
                        "val_acc": 0.5549568965517241,
                        "val_ce_original": 1.1198768575986224,
                        "val_ce_sample_weighted": 1.1239916195129527
                      },
                      "11-20": {
                        "gradient_l2": 13.360483837127685,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5911684782608696,
                        "train_loss": 5.028762258332351,
                        "val_acc": 0.6387931034482759,
                        "val_ce_original": 0.9440432433287302,
                        "val_ce_sample_weighted": 0.9497530396642355
                      },
                      "21-30": {
                        "gradient_l2": 13.729422092437744,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6233967391304348,
                        "train_loss": 4.737218883119781,
                        "val_acc": 0.6681034482758621,
                        "val_ce_original": 0.8806353141864139,
                        "val_ce_sample_weighted": 0.8861346312637988
                      },
                      "81-90": {
                        "gradient_l2": 14.752164363861084,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6896467391304348,
                        "train_loss": 4.031257263545333,
                        "val_acc": 0.730926724137931,
                        "val_ce_original": 0.7485794619719187,
                        "val_ce_sample_weighted": 0.7577359493436484
                      },
                      "91-100": {
                        "gradient_l2": 13.954196453094482,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6927717391304348,
                        "train_loss": 4.009218273902761,
                        "val_acc": 0.7336206896551725,
                        "val_ce_original": 0.7412817724545796,
                        "val_ce_sample_weighted": 0.7505092902430173
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.892802238464355,
                      "learning_rate": 0.001,
                      "train_acc": 0.6801630434782608,
                      "train_loss": 4.068966063959845,
                      "val_acc": 0.7467672413793104,
                      "val_ce_original": 0.7398281196753184,
                      "val_ce_sample_weighted": 0.7481524245492344
                    },
                    "selected_epoch": 92,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed2-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.085979175567626,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4945380434782608,
                        "train_loss": 5.697175964815863,
                        "val_acc": 0.5307112068965518,
                        "val_ce_original": 1.1213994030157726,
                        "val_ce_sample_weighted": 1.1319326258938889
                      },
                      "11-20": {
                        "gradient_l2": 12.578807640075684,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6025,
                        "train_loss": 4.981573177206106,
                        "val_acc": 0.6399784482758621,
                        "val_ce_original": 0.9315074314673742,
                        "val_ce_sample_weighted": 0.9477660050679898
                      },
                      "21-30": {
                        "gradient_l2": 13.404583263397218,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6330434782608696,
                        "train_loss": 4.6825592115007595,
                        "val_acc": 0.6641163793103448,
                        "val_ce_original": 0.8717109992106755,
                        "val_ce_sample_weighted": 0.8902547837331378
                      },
                      "81-90": {
                        "gradient_l2": 14.03185682296753,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6987500000000001,
                        "train_loss": 4.009164238798207,
                        "val_acc": 0.7184267241379311,
                        "val_ce_original": 0.7492531855901083,
                        "val_ce_sample_weighted": 0.768150053147612
                      },
                      "91-100": {
                        "gradient_l2": 14.843983459472657,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6989130434782609,
                        "train_loss": 4.0012206447535545,
                        "val_acc": 0.7211206896551724,
                        "val_ce_original": 0.746662121017774,
                        "val_ce_sample_weighted": 0.76526055901215
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.064556121826172,
                      "learning_rate": 0.001,
                      "train_acc": 0.7067934782608696,
                      "train_loss": 4.011496190367074,
                      "val_acc": 0.7316810344827587,
                      "val_ce_original": 0.733908799290657,
                      "val_ce_sample_weighted": 0.7527971766118345
                    },
                    "selected_epoch": 97,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed2-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.76295576095581,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5122826086956521,
                        "train_loss": 5.56828062452119,
                        "val_acc": 0.5645474137931036,
                        "val_ce_original": 1.0801086441675822,
                        "val_ce_sample_weighted": 1.0874241493899248
                      },
                      "11-20": {
                        "gradient_l2": 13.570481395721435,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6276630434782609,
                        "train_loss": 4.789583820721199,
                        "val_acc": 0.6717672413793103,
                        "val_ce_original": 0.8858171055714289,
                        "val_ce_sample_weighted": 0.8972831032399474
                      },
                      "21-30": {
                        "gradient_l2": 14.573105335235596,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6630978260869564,
                        "train_loss": 4.4668684355143835,
                        "val_acc": 0.6973060344827586,
                        "val_ce_original": 0.8191368114948274,
                        "val_ce_sample_weighted": 0.833346962106639
                      },
                      "81-90": {
                        "gradient_l2": 16.10874652862549,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7309510869565217,
                        "train_loss": 3.7638714621806963,
                        "val_acc": 0.7507543103448275,
                        "val_ce_original": 0.6844212665160496,
                        "val_ce_sample_weighted": 0.6983807606943723
                      },
                      "91-100": {
                        "gradient_l2": 14.453376770019531,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7342663043478261,
                        "train_loss": 3.7304813648092336,
                        "val_acc": 0.7625,
                        "val_ce_original": 0.6775415991743405,
                        "val_ce_sample_weighted": 0.6911247019623887
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.03884506225586,
                      "learning_rate": 0.001,
                      "train_acc": 0.7331521739130434,
                      "train_loss": 3.731386562873577,
                      "val_acc": 0.7769396551724138,
                      "val_ce_original": 0.6602514028549195,
                      "val_ce_sample_weighted": 0.6744382032032671
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed2-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.868522024154663,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4731521739130435,
                        "train_loss": 5.775305114121272,
                        "val_acc": 0.5257543103448276,
                        "val_ce_original": 1.1377609006563822,
                        "val_ce_sample_weighted": 1.1471907786254225
                      },
                      "11-20": {
                        "gradient_l2": 12.739681148529053,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5847554347826087,
                        "train_loss": 5.0669970726144715,
                        "val_acc": 0.6214439655172415,
                        "val_ce_original": 0.9575956616799036,
                        "val_ce_sample_weighted": 0.9726931608956436
                      },
                      "21-30": {
                        "gradient_l2": 12.927719497680664,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6174184782608696,
                        "train_loss": 4.769440425264424,
                        "val_acc": 0.6530172413793103,
                        "val_ce_original": 0.8958469913403194,
                        "val_ce_sample_weighted": 0.9126444949158307
                      },
                      "81-90": {
                        "gradient_l2": 14.544063282012939,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6841032608695652,
                        "train_loss": 4.093454286558875,
                        "val_acc": 0.7092672413793102,
                        "val_ce_original": 0.7639341402053832,
                        "val_ce_sample_weighted": 0.7808225816693799
                      },
                      "91-100": {
                        "gradient_l2": 15.460682487487793,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6896467391304347,
                        "train_loss": 4.052300000190734,
                        "val_acc": 0.7154094827586206,
                        "val_ce_original": 0.754157125155131,
                        "val_ce_sample_weighted": 0.7709162778895478
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.349355697631836,
                      "learning_rate": 0.001,
                      "train_acc": 0.6891304347826087,
                      "train_loss": 4.054222259028204,
                      "val_acc": 0.7327586206896551,
                      "val_ce_original": 0.7404048323631287,
                      "val_ce_sample_weighted": 0.7572297536093613
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed2-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.502599573135376,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.509891304347826,
                        "train_loss": 5.597524407814289,
                        "val_acc": 0.5615301724137931,
                        "val_ce_original": 1.087050625483195,
                        "val_ce_sample_weighted": 1.095544992438678
                      },
                      "11-20": {
                        "gradient_l2": 13.822493648529052,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6202989130434784,
                        "train_loss": 4.842066576152012,
                        "val_acc": 0.6661637931034482,
                        "val_ce_original": 0.8933030138413113,
                        "val_ce_sample_weighted": 0.905555272410656
                      },
                      "21-30": {
                        "gradient_l2": 13.873154067993164,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6517391304347826,
                        "train_loss": 4.546095798755514,
                        "val_acc": 0.6949353448275863,
                        "val_ce_original": 0.8315434368451436,
                        "val_ce_sample_weighted": 0.8453676694426043
                      },
                      "81-90": {
                        "gradient_l2": 15.880149269104004,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7120108695652174,
                        "train_loss": 3.8819069722603112,
                        "val_acc": 0.7477370689655173,
                        "val_ce_original": 0.7060195147991181,
                        "val_ce_sample_weighted": 0.7212255394664304
                      },
                      "91-100": {
                        "gradient_l2": 15.25057020187378,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7171195652173912,
                        "train_loss": 3.846591211598495,
                        "val_acc": 0.7489224137931034,
                        "val_ce_original": 0.6967035100857417,
                        "val_ce_sample_weighted": 0.7115890539925674
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.098804473876953,
                      "learning_rate": 0.001,
                      "train_acc": 0.7241847826086957,
                      "train_loss": 3.8551744633707505,
                      "val_acc": 0.7618534482758621,
                      "val_ce_original": 0.6926784118016561,
                      "val_ce_sample_weighted": 0.7074678437463169
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed2-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.28345742225647,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5147010869565218,
                        "train_loss": 5.5597423561688135,
                        "val_acc": 0.554418103448276,
                        "val_ce_original": 1.0826016302903494,
                        "val_ce_sample_weighted": 1.0903331435959913
                      },
                      "11-20": {
                        "gradient_l2": 13.448090744018554,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6213315217391304,
                        "train_loss": 4.813486333551078,
                        "val_acc": 0.6535560344827586,
                        "val_ce_original": 0.89893741329511,
                        "val_ce_sample_weighted": 0.9106845451840039
                      },
                      "21-30": {
                        "gradient_l2": 12.960270118713378,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6522010869565218,
                        "train_loss": 4.5230482089108435,
                        "val_acc": 0.6832974137931035,
                        "val_ce_original": 0.844147657752037,
                        "val_ce_sample_weighted": 0.8576034079337942
                      },
                      "81-90": {
                        "gradient_l2": 15.186206436157226,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7139673913043479,
                        "train_loss": 3.850165052249514,
                        "val_acc": 0.7391163793103448,
                        "val_ce_original": 0.7139796458681424,
                        "val_ce_sample_weighted": 0.7293711778932604
                      },
                      "91-100": {
                        "gradient_l2": 15.064310264587402,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7163586956521739,
                        "train_loss": 3.809359150919421,
                        "val_acc": 0.7367456896551723,
                        "val_ce_original": 0.7098800739645958,
                        "val_ce_sample_weighted": 0.7254850200024144
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.584207534790039,
                      "learning_rate": 0.001,
                      "train_acc": 0.7125,
                      "train_loss": 3.8250115863208114,
                      "val_acc": 0.7478448275862069,
                      "val_ce_original": 0.7062846839427948,
                      "val_ce_sample_weighted": 0.7221489302043257
                    },
                    "selected_epoch": 89,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed2-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.111384153366089,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5101630434782608,
                        "train_loss": 5.562714446824172,
                        "val_acc": 0.5557112068965517,
                        "val_ce_original": 1.0824764585494995,
                        "val_ce_sample_weighted": 1.0916550870599417
                      },
                      "11-20": {
                        "gradient_l2": 12.428394889831543,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6235326086956522,
                        "train_loss": 4.7858924869833315,
                        "val_acc": 0.665948275862069,
                        "val_ce_original": 0.8773460525274277,
                        "val_ce_sample_weighted": 0.8917351099951514
                      },
                      "21-30": {
                        "gradient_l2": 12.992185688018798,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6585597826086956,
                        "train_loss": 4.468894536741849,
                        "val_acc": 0.6973060344827585,
                        "val_ce_original": 0.8030475042263667,
                        "val_ce_sample_weighted": 0.8187771743741529
                      },
                      "81-90": {
                        "gradient_l2": 18.07345314025879,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7208967391304346,
                        "train_loss": 3.7769533317664576,
                        "val_acc": 0.7580818965517241,
                        "val_ce_original": 0.67036404500405,
                        "val_ce_sample_weighted": 0.6865537538096822
                      },
                      "91-100": {
                        "gradient_l2": 17.958225440979003,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7249728260869566,
                        "train_loss": 3.7397131508794326,
                        "val_acc": 0.7606681034482758,
                        "val_ce_original": 0.661188498735428,
                        "val_ce_sample_weighted": 0.67700404956423
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.984933853149414,
                      "learning_rate": 0.001,
                      "train_acc": 0.7252717391304347,
                      "train_loss": 3.7285956678719354,
                      "val_acc": 0.7823275862068966,
                      "val_ce_original": 0.6540630877017974,
                      "val_ce_sample_weighted": 0.6691413460106685
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed2-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.414294052124024,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5013315217391303,
                        "train_loss": 5.616079500625874,
                        "val_acc": 0.5363146551724138,
                        "val_ce_original": 1.1029555193583171,
                        "val_ce_sample_weighted": 1.111041897535324
                      },
                      "11-20": {
                        "gradient_l2": 10.576456356048585,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5979347826086957,
                        "train_loss": 4.942534391633396,
                        "val_acc": 0.6262931034482759,
                        "val_ce_original": 0.9481083500385286,
                        "val_ce_sample_weighted": 0.9601599835116288
                      },
                      "21-30": {
                        "gradient_l2": 11.29855375289917,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6239673913043478,
                        "train_loss": 4.674358792551632,
                        "val_acc": 0.6487068965517242,
                        "val_ce_original": 0.8911313716570536,
                        "val_ce_sample_weighted": 0.9059571762537134
                      },
                      "81-90": {
                        "gradient_l2": 14.585748195648193,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6944565217391305,
                        "train_loss": 3.980521703177485,
                        "val_acc": 0.7228448275862067,
                        "val_ce_original": 0.7488093733787536,
                        "val_ce_sample_weighted": 0.7658865063354887
                      },
                      "91-100": {
                        "gradient_l2": 14.31390323638916,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6985869565217392,
                        "train_loss": 3.9428406111125285,
                        "val_acc": 0.7240301724137931,
                        "val_ce_original": 0.7357095562418302,
                        "val_ce_sample_weighted": 0.753249981639714
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.52879524230957,
                      "learning_rate": 0.001,
                      "train_acc": 0.7073369565217391,
                      "train_loss": 3.93825273267154,
                      "val_acc": 0.7424568965517241,
                      "val_ce_original": 0.733146744966507,
                      "val_ce_sample_weighted": 0.7496795746786841
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed2-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.358172130584716,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.47739130434782606,
                        "train_loss": 5.777388723143216,
                        "val_acc": 0.5215517241379309,
                        "val_ce_original": 1.1443407746156058,
                        "val_ce_sample_weighted": 1.1513470840865168
                      },
                      "11-20": {
                        "gradient_l2": 11.170886325836182,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5830434782608696,
                        "train_loss": 5.109341137984703,
                        "val_acc": 0.6269396551724137,
                        "val_ce_original": 0.9756893837451935,
                        "val_ce_sample_weighted": 0.9863595818651134
                      },
                      "21-30": {
                        "gradient_l2": 11.974000358581543,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6204619565217392,
                        "train_loss": 4.785105072629863,
                        "val_acc": 0.6561422413793103,
                        "val_ce_original": 0.9045605633656184,
                        "val_ce_sample_weighted": 0.9179016309565512
                      },
                      "81-90": {
                        "gradient_l2": 14.950464057922364,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6901902173913043,
                        "train_loss": 4.077266674206174,
                        "val_acc": 0.721551724137931,
                        "val_ce_original": 0.7639659351110458,
                        "val_ce_sample_weighted": 0.7800631092540148
                      },
                      "91-100": {
                        "gradient_l2": 14.517109489440918,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6969836956521738,
                        "train_loss": 4.038565390685509,
                        "val_acc": 0.7172413793103448,
                        "val_ce_original": 0.7584051769971848,
                        "val_ce_sample_weighted": 0.7745651774365327
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.52582550048828,
                      "learning_rate": 0.001,
                      "train_acc": 0.7008152173913044,
                      "train_loss": 4.048963707068871,
                      "val_acc": 0.7349137931034483,
                      "val_ce_original": 0.7523260792096456,
                      "val_ce_sample_weighted": 0.7681532204151154
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed2-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.902420997619629,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4900543478260869,
                        "train_loss": 5.709116136616673,
                        "val_acc": 0.5229525862068966,
                        "val_ce_original": 1.1391096615791318,
                        "val_ce_sample_weighted": 1.1429682893999693
                      },
                      "11-20": {
                        "gradient_l2": 13.600224876403809,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5940489130434783,
                        "train_loss": 4.995712498960824,
                        "val_acc": 0.6226293103448276,
                        "val_ce_original": 0.9761710655689241,
                        "val_ce_sample_weighted": 0.9799126781266312
                      },
                      "21-30": {
                        "gradient_l2": 13.546904373168946,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6251902173913042,
                        "train_loss": 4.700682744486578,
                        "val_acc": 0.6549568965517241,
                        "val_ce_original": 0.9175521465142568,
                        "val_ce_sample_weighted": 0.9204063357978031
                      },
                      "81-90": {
                        "gradient_l2": 16.638247966766357,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6933423913043478,
                        "train_loss": 4.000644803458246,
                        "val_acc": 0.7049568965517241,
                        "val_ce_original": 0.7897326870759329,
                        "val_ce_sample_weighted": 0.7914349588854559
                      },
                      "91-100": {
                        "gradient_l2": 14.736530208587647,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6979891304347827,
                        "train_loss": 3.9402852909318336,
                        "val_acc": 0.7056034482758621,
                        "val_ce_original": 0.7830482363700867,
                        "val_ce_sample_weighted": 0.7843441504856636
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.24994659423828,
                      "learning_rate": 0.001,
                      "train_acc": 0.6972826086956522,
                      "train_loss": 4.021858083790746,
                      "val_acc": 0.7219827586206896,
                      "val_ce_original": 0.7857123653093974,
                      "val_ce_sample_weighted": 0.7876528933130461
                    },
                    "selected_epoch": 84,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  }
                }
              },
              "disposition": "STOP_FIXED_METHOD",
              "distinct_folds": {
                "1": 9,
                "2": 9
              },
              "fold_metrics": {
                "seed1-outer0": {
                  "C": {
                    "confusion": [
                      [
                        97,
                        27,
                        11,
                        9
                      ],
                      [
                        26,
                        109,
                        4,
                        5
                      ],
                      [
                        8,
                        6,
                        94,
                        36
                      ],
                      [
                        11,
                        1,
                        26,
                        106
                      ]
                    ],
                    "correct": 406,
                    "denominator": 576,
                    "macro_f1_pct": 70.46013379923687,
                    "nll": 0.7668507512819814,
                    "pairwise_auc": {
                      "0-1": 0.8937596450617284,
                      "0-2": 0.9555844907407407,
                      "0-3": 0.9453125,
                      "1-2": 0.9796971450617284,
                      "1-3": 0.9912712191358025,
                      "2-3": 0.8015528549382716
                    },
                    "recall_pct": {
                      "0": 67.36111111111111,
                      "1": 75.69444444444444,
                      "2": 65.27777777777777,
                      "3": 73.61111111111111
                    }
                  },
                  "K": {
                    "confusion": [
                      [
                        102,
                        20,
                        16,
                        6
                      ],
                      [
                        28,
                        106,
                        6,
                        4
                      ],
                      [
                        8,
                        8,
                        98,
                        30
                      ],
                      [
                        13,
                        1,
                        35,
                        95
                      ]
                    ],
                    "correct": 401,
                    "denominator": 576,
                    "macro_f1_pct": 69.69760083578515,
                    "nll": 0.7651069636093221,
                    "pairwise_auc": {
                      "0-1": 0.9043692129629629,
                      "0-2": 0.9557291666666666,
                      "0-3": 0.9470968364197531,
                      "1-2": 0.9831211419753086,
                      "1-3": 0.9907407407407407,
                      "2-3": 0.80078125
                    },
                    "recall_pct": {
                      "0": 70.83333333333333,
                      "1": 73.61111111111111,
                      "2": 68.05555555555556,
                      "3": 65.97222222222223
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        101,
                        20,
                        20,
                        3
                      ],
                      [
                        26,
                        111,
                        7,
                        0
                      ],
                      [
                        11,
                        7,
                        103,
                        23
                      ],
                      [
                        17,
                        2,
                        52,
                        73
                      ]
                    ],
                    "correct": 388,
                    "denominator": 576,
                    "macro_f1_pct": 67.25000777210735,
                    "nll": 0.8114549280343307,
                    "pairwise_auc": {
                      "0-1": 0.9142554012345679,
                      "0-2": 0.947241512345679,
                      "0-3": 0.9514371141975309,
                      "1-2": 0.9807581018518519,
                      "1-3": 0.9886188271604939,
                      "2-3": 0.7847704475308642
                    },
                    "recall_pct": {
                      "0": 70.13888888888889,
                      "1": 77.08333333333333,
                      "2": 71.52777777777777,
                      "3": 50.69444444444444
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        109,
                        16,
                        15,
                        4
                      ],
                      [
                        29,
                        103,
                        11,
                        1
                      ],
                      [
                        7,
                        7,
                        104,
                        26
                      ],
                      [
                        13,
                        1,
                        41,
                        89
                      ]
                    ],
                    "correct": 405,
                    "denominator": 576,
                    "macro_f1_pct": 70.41404476679153,
                    "nll": 0.82849128102591,
                    "pairwise_auc": {
                      "0-1": 0.8964120370370371,
                      "0-2": 0.9533661265432098,
                      "0-3": 0.9457465277777778,
                      "1-2": 0.9741030092592593,
                      "1-3": 0.9786844135802469,
                      "2-3": 0.8127411265432098
                    },
                    "recall_pct": {
                      "0": 75.69444444444444,
                      "1": 71.52777777777777,
                      "2": 72.22222222222223,
                      "3": 61.80555555555556
                    }
                  }
                },
                "seed1-outer1": {
                  "C": {
                    "confusion": [
                      [
                        29,
                        18,
                        55,
                        42
                      ],
                      [
                        6,
                        44,
                        45,
                        49
                      ],
                      [
                        4,
                        10,
                        97,
                        33
                      ],
                      [
                        11,
                        19,
                        20,
                        94
                      ]
                    ],
                    "correct": 264,
                    "denominator": 576,
                    "macro_f1_pct": 43.254257393239335,
                    "nll": 1.4542624603522354,
                    "pairwise_auc": {
                      "0-1": 0.7618634259259259,
                      "0-2": 0.7524112654320988,
                      "0-3": 0.7315779320987654,
                      "1-2": 0.785108024691358,
                      "1-3": 0.7096354166666666,
                      "2-3": 0.8361304012345679
                    },
                    "recall_pct": {
                      "0": 20.13888888888889,
                      "1": 30.555555555555557,
                      "2": 67.36111111111111,
                      "3": 65.27777777777777
                    }
                  },
                  "K": {
                    "confusion": [
                      [
                        32,
                        17,
                        52,
                        43
                      ],
                      [
                        11,
                        46,
                        39,
                        48
                      ],
                      [
                        6,
                        11,
                        97,
                        30
                      ],
                      [
                        15,
                        18,
                        16,
                        95
                      ]
                    ],
                    "correct": 270,
                    "denominator": 576,
                    "macro_f1_pct": 44.569296457811944,
                    "nll": 1.4158379388114424,
                    "pairwise_auc": {
                      "0-1": 0.7466242283950617,
                      "0-2": 0.7434413580246914,
                      "0-3": 0.7181712962962963,
                      "1-2": 0.7875675154320988,
                      "1-3": 0.7152295524691358,
                      "2-3": 0.8567708333333334
                    },
                    "recall_pct": {
                      "0": 22.22222222222222,
                      "1": 31.944444444444443,
                      "2": 67.36111111111111,
                      "3": 65.97222222222223
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        26,
                        13,
                        54,
                        51
                      ],
                      [
                        6,
                        49,
                        37,
                        52
                      ],
                      [
                        2,
                        13,
                        93,
                        36
                      ],
                      [
                        12,
                        24,
                        16,
                        92
                      ]
                    ],
                    "correct": 260,
                    "denominator": 576,
                    "macro_f1_pct": 42.708518317038646,
                    "nll": 1.4359078129484457,
                    "pairwise_auc": {
                      "0-1": 0.7676986882716049,
                      "0-2": 0.7481192129629629,
                      "0-3": 0.7116608796296297,
                      "1-2": 0.7872299382716049,
                      "1-3": 0.7173996913580247,
                      "2-3": 0.8435088734567902
                    },
                    "recall_pct": {
                      "0": 18.055555555555557,
                      "1": 34.02777777777778,
                      "2": 64.58333333333333,
                      "3": 63.888888888888886
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        38,
                        11,
                        45,
                        50
                      ],
                      [
                        13,
                        42,
                        36,
                        53
                      ],
                      [
                        8,
                        10,
                        88,
                        38
                      ],
                      [
                        16,
                        14,
                        15,
                        99
                      ]
                    ],
                    "correct": 267,
                    "denominator": 576,
                    "macro_f1_pct": 44.48332067653837,
                    "nll": 1.2494756683332942,
                    "pairwise_auc": {
                      "0-1": 0.7679398148148148,
                      "0-2": 0.7342303240740741,
                      "0-3": 0.6971932870370371,
                      "1-2": 0.7877604166666666,
                      "1-3": 0.718798225308642,
                      "2-3": 0.8409529320987654
                    },
                    "recall_pct": {
                      "0": 26.38888888888889,
                      "1": 29.166666666666668,
                      "2": 61.111111111111114,
                      "3": 68.75
                    }
                  }
                },
                "seed1-outer2": {
                  "C": {
                    "confusion": [
                      [
                        130,
                        5,
                        6,
                        3
                      ],
                      [
                        22,
                        111,
                        8,
                        3
                      ],
                      [
                        18,
                        6,
                        109,
                        11
                      ],
                      [
                        12,
                        8,
                        11,
                        113
                      ]
                    ],
                    "correct": 463,
                    "denominator": 576,
                    "macro_f1_pct": 80.41887926227018,
                    "nll": 0.5566500883978212,
                    "pairwise_auc": {
                      "0-1": 0.9735725308641975,
                      "0-2": 0.9695698302469136,
                      "0-3": 0.974633487654321,
                      "1-2": 0.9825906635802469,
                      "1-3": 0.9806616512345679,
                      "2-3": 0.9577064043209876
                    },
                    "recall_pct": {
                      "0": 90.27777777777777,
                      "1": 77.08333333333333,
                      "2": 75.69444444444444,
                      "3": 78.47222222222223
                    }
                  },
                  "K": {
                    "confusion": [
                      [
                        129,
                        5,
                        8,
                        2
                      ],
                      [
                        29,
                        101,
                        9,
                        5
                      ],
                      [
                        21,
                        5,
                        110,
                        8
                      ],
                      [
                        13,
                        4,
                        13,
                        114
                      ]
                    ],
                    "correct": 454,
                    "denominator": 576,
                    "macro_f1_pct": 78.93981613171755,
                    "nll": 0.5566568100254281,
                    "pairwise_auc": {
                      "0-1": 0.9734278549382716,
                      "0-2": 0.9676408179012346,
                      "0-3": 0.9808545524691358,
                      "1-2": 0.9814814814814815,
                      "1-3": 0.9859182098765432,
                      "2-3": 0.9656635802469136
                    },
                    "recall_pct": {
                      "0": 89.58333333333333,
                      "1": 70.13888888888889,
                      "2": 76.38888888888889,
                      "3": 79.16666666666667
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        127,
                        5,
                        9,
                        3
                      ],
                      [
                        13,
                        118,
                        8,
                        5
                      ],
                      [
                        11,
                        4,
                        120,
                        9
                      ],
                      [
                        10,
                        7,
                        12,
                        115
                      ]
                    ],
                    "correct": 480,
                    "denominator": 576,
                    "macro_f1_pct": 83.3538427468734,
                    "nll": 0.5348227699449167,
                    "pairwise_auc": {
                      "0-1": 0.976610725308642,
                      "0-2": 0.9678819444444444,
                      "0-3": 0.9783468364197531,
                      "1-2": 0.9837962962962963,
                      "1-3": 0.9858217592592593,
                      "2-3": 0.9630594135802469
                    },
                    "recall_pct": {
                      "0": 88.19444444444444,
                      "1": 81.94444444444444,
                      "2": 83.33333333333333,
                      "3": 79.86111111111111
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        125,
                        6,
                        9,
                        4
                      ],
                      [
                        19,
                        111,
                        8,
                        6
                      ],
                      [
                        15,
                        3,
                        118,
                        8
                      ],
                      [
                        10,
                        6,
                        11,
                        117
                      ]
                    ],
                    "correct": 471,
                    "denominator": 576,
                    "macro_f1_pct": 81.83617619545718,
                    "nll": 0.6148063063830524,
                    "pairwise_auc": {
                      "0-1": 0.9682677469135802,
                      "0-2": 0.9718846450617284,
                      "0-3": 0.9710165895061729,
                      "1-2": 0.9872202932098766,
                      "1-3": 0.9725597993827161,
                      "2-3": 0.9658082561728395
                    },
                    "recall_pct": {
                      "0": 86.80555555555556,
                      "1": 77.08333333333333,
                      "2": 81.94444444444444,
                      "3": 81.25
                    }
                  }
                },
                "seed1-outer3": {
                  "C": {
                    "confusion": [
                      [
                        49,
                        15,
                        74,
                        6
                      ],
                      [
                        8,
                        81,
                        52,
                        3
                      ],
                      [
                        12,
                        14,
                        107,
                        11
                      ],
                      [
                        3,
                        23,
                        45,
                        73
                      ]
                    ],
                    "correct": 310,
                    "denominator": 576,
                    "macro_f1_pct": 54.042100221091395,
                    "nll": 1.1693599013899643,
                    "pairwise_auc": {
                      "0-1": 0.8628954475308642,
                      "0-2": 0.7923418209876543,
                      "0-3": 0.9320023148148148,
                      "1-2": 0.8312596450617284,
                      "1-3": 0.8877797067901234,
                      "2-3": 0.8490065586419753
                    },
                    "recall_pct": {
                      "0": 34.02777777777778,
                      "1": 56.25,
                      "2": 74.30555555555556,
                      "3": 50.69444444444444
                    }
                  },
                  "K": {
                    "confusion": [
                      [
                        25,
                        36,
                        72,
                        11
                      ],
                      [
                        5,
                        97,
                        37,
                        5
                      ],
                      [
                        8,
                        20,
                        104,
                        12
                      ],
                      [
                        0,
                        36,
                        38,
                        70
                      ]
                    ],
                    "correct": 296,
                    "denominator": 576,
                    "macro_f1_pct": 49.06006331207712,
                    "nll": 1.3732613099742508,
                    "pairwise_auc": {
                      "0-1": 0.8200231481481481,
                      "0-2": 0.7403549382716049,
                      "0-3": 0.9138213734567902,
                      "1-2": 0.8283661265432098,
                      "1-3": 0.8758680555555556,
                      "2-3": 0.8348283179012346
                    },
                    "recall_pct": {
                      "0": 17.36111111111111,
                      "1": 67.36111111111111,
                      "2": 72.22222222222223,
                      "3": 48.611111111111114
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        41,
                        30,
                        69,
                        4
                      ],
                      [
                        7,
                        102,
                        32,
                        3
                      ],
                      [
                        7,
                        29,
                        93,
                        15
                      ],
                      [
                        2,
                        34,
                        42,
                        66
                      ]
                    ],
                    "correct": 302,
                    "denominator": 576,
                    "macro_f1_pct": 51.70423279903263,
                    "nll": 1.2275866787303122,
                    "pairwise_auc": {
                      "0-1": 0.8451485339506173,
                      "0-2": 0.7626350308641975,
                      "0-3": 0.9182098765432098,
                      "1-2": 0.824266975308642,
                      "1-3": 0.8924093364197531,
                      "2-3": 0.8464988425925926
                    },
                    "recall_pct": {
                      "0": 28.47222222222222,
                      "1": 70.83333333333333,
                      "2": 64.58333333333333,
                      "3": 45.833333333333336
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        38,
                        36,
                        62,
                        8
                      ],
                      [
                        5,
                        103,
                        32,
                        4
                      ],
                      [
                        9,
                        32,
                        87,
                        16
                      ],
                      [
                        1,
                        38,
                        29,
                        76
                      ]
                    ],
                    "correct": 304,
                    "denominator": 576,
                    "macro_f1_pct": 51.844621416621806,
                    "nll": 1.111022471240049,
                    "pairwise_auc": {
                      "0-1": 0.8599054783950617,
                      "0-2": 0.7731481481481481,
                      "0-3": 0.9298804012345679,
                      "1-2": 0.8129822530864198,
                      "1-3": 0.8957368827160493,
                      "2-3": 0.8417245370370371
                    },
                    "recall_pct": {
                      "0": 26.38888888888889,
                      "1": 71.52777777777777,
                      "2": 60.416666666666664,
                      "3": 52.77777777777778
                    }
                  }
                },
                "seed1-outer4": {
                  "C": {
                    "confusion": [
                      [
                        134,
                        10,
                        0,
                        0
                      ],
                      [
                        30,
                        113,
                        0,
                        1
                      ],
                      [
                        90,
                        34,
                        20,
                        0
                      ],
                      [
                        104,
                        38,
                        0,
                        2
                      ]
                    ],
                    "correct": 269,
                    "denominator": 576,
                    "macro_f1_pct": 36.791113296936686,
                    "nll": 1.4943130430493743,
                    "pairwise_auc": {
                      "0-1": 0.9419367283950617,
                      "0-2": 0.9215374228395061,
                      "0-3": 0.8231095679012346,
                      "1-2": 0.9156057098765432,
                      "1-3": 0.8175636574074074,
                      "2-3": 0.9184992283950617
                    },
                    "recall_pct": {
                      "0": 93.05555555555556,
                      "1": 78.47222222222223,
                      "2": 13.88888888888889,
                      "3": 1.3888888888888888
                    }
                  },
                  "K": {
                    "confusion": [
                      [
                        138,
                        6,
                        0,
                        0
                      ],
                      [
                        42,
                        99,
                        2,
                        1
                      ],
                      [
                        103,
                        28,
                        13,
                        0
                      ],
                      [
                        116,
                        22,
                        1,
                        5
                      ]
                    ],
                    "correct": 255,
                    "denominator": 576,
                    "macro_f1_pct": 34.99153293359695,
                    "nll": 1.5831496651816486,
                    "pairwise_auc": {
                      "0-1": 0.9300733024691358,
                      "0-2": 0.9016203703703703,
                      "0-3": 0.8058931327160493,
                      "1-2": 0.8913483796296297,
                      "1-3": 0.8324170524691358,
                      "2-3": 0.9206211419753086
                    },
                    "recall_pct": {
                      "0": 95.83333333333333,
                      "1": 68.75,
                      "2": 9.027777777777779,
                      "3": 3.4722222222222223
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        137,
                        7,
                        0,
                        0
                      ],
                      [
                        29,
                        115,
                        0,
                        0
                      ],
                      [
                        89,
                        45,
                        10,
                        0
                      ],
                      [
                        102,
                        41,
                        0,
                        1
                      ]
                    ],
                    "correct": 263,
                    "denominator": 576,
                    "macro_f1_pct": 33.599462796306184,
                    "nll": 1.7373400840496827,
                    "pairwise_auc": {
                      "0-1": 0.9469521604938271,
                      "0-2": 0.9168595679012346,
                      "0-3": 0.7961516203703703,
                      "1-2": 0.9122299382716049,
                      "1-3": 0.8109085648148148,
                      "2-3": 0.9177758487654321
                    },
                    "recall_pct": {
                      "0": 95.13888888888889,
                      "1": 79.86111111111111,
                      "2": 6.944444444444445,
                      "3": 0.6944444444444444
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        140,
                        4,
                        0,
                        0
                      ],
                      [
                        25,
                        114,
                        2,
                        3
                      ],
                      [
                        68,
                        51,
                        24,
                        1
                      ],
                      [
                        105,
                        34,
                        0,
                        5
                      ]
                    ],
                    "correct": 283,
                    "denominator": 576,
                    "macro_f1_pct": 39.64214500257954,
                    "nll": 1.2370997043899135,
                    "pairwise_auc": {
                      "0-1": 0.9630594135802469,
                      "0-2": 0.9373070987654321,
                      "0-3": 0.8287519290123457,
                      "1-2": 0.8774594907407407,
                      "1-3": 0.800733024691358,
                      "2-3": 0.9035976080246914
                    },
                    "recall_pct": {
                      "0": 97.22222222222223,
                      "1": 79.16666666666667,
                      "2": 16.666666666666668,
                      "3": 3.4722222222222223
                    }
                  }
                },
                "seed1-outer5": {
                  "C": {
                    "confusion": [
                      [
                        18,
                        8,
                        40,
                        78
                      ],
                      [
                        5,
                        20,
                        39,
                        80
                      ],
                      [
                        3,
                        2,
                        80,
                        59
                      ],
                      [
                        6,
                        1,
                        20,
                        117
                      ]
                    ],
                    "correct": 235,
                    "denominator": 576,
                    "macro_f1_pct": 35.450316730564026,
                    "nll": 1.750656663909234,
                    "pairwise_auc": {
                      "0-1": 0.8709008487654321,
                      "0-2": 0.8781828703703703,
                      "0-3": 0.8348765432098766,
                      "1-2": 0.8393614969135802,
                      "1-3": 0.8057484567901234,
                      "2-3": 0.789110725308642
                    },
                    "recall_pct": {
                      "0": 12.5,
                      "1": 13.88888888888889,
                      "2": 55.55555555555556,
                      "3": 81.25
                    }
                  },
                  "K": {
                    "confusion": [
                      [
                        16,
                        7,
                        36,
                        85
                      ],
                      [
                        2,
                        17,
                        41,
                        84
                      ],
                      [
                        2,
                        3,
                        74,
                        65
                      ],
                      [
                        2,
                        2,
                        16,
                        124
                      ]
                    ],
                    "correct": 231,
                    "denominator": 576,
                    "macro_f1_pct": 33.98027562500811,
                    "nll": 1.9530854047568436,
                    "pairwise_auc": {
                      "0-1": 0.8704185956790124,
                      "0-2": 0.8761574074074074,
                      "0-3": 0.8274016203703703,
                      "1-2": 0.8283179012345679,
                      "1-3": 0.8028549382716049,
                      "2-3": 0.7635513117283951
                    },
                    "recall_pct": {
                      "0": 11.11111111111111,
                      "1": 11.805555555555555,
                      "2": 51.388888888888886,
                      "3": 86.11111111111111
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        22,
                        6,
                        53,
                        63
                      ],
                      [
                        5,
                        17,
                        57,
                        65
                      ],
                      [
                        4,
                        1,
                        98,
                        41
                      ],
                      [
                        4,
                        1,
                        25,
                        114
                      ]
                    ],
                    "correct": 251,
                    "denominator": 576,
                    "macro_f1_pct": 37.521130811402095,
                    "nll": 1.7299574877379307,
                    "pairwise_auc": {
                      "0-1": 0.8846932870370371,
                      "0-2": 0.8933256172839507,
                      "0-3": 0.8373842592592593,
                      "1-2": 0.8529610339506173,
                      "1-3": 0.8037712191358025,
                      "2-3": 0.8234471450617284
                    },
                    "recall_pct": {
                      "0": 15.277777777777779,
                      "1": 11.805555555555555,
                      "2": 68.05555555555556,
                      "3": 79.16666666666667
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        31,
                        9,
                        55,
                        49
                      ],
                      [
                        6,
                        33,
                        52,
                        53
                      ],
                      [
                        3,
                        3,
                        111,
                        27
                      ],
                      [
                        8,
                        5,
                        41,
                        90
                      ]
                    ],
                    "correct": 265,
                    "denominator": 576,
                    "macro_f1_pct": 42.7464776795269,
                    "nll": 1.8749558630520486,
                    "pairwise_auc": {
                      "0-1": 0.8735532407407407,
                      "0-2": 0.8973283179012346,
                      "0-3": 0.8458719135802469,
                      "1-2": 0.8570119598765432,
                      "1-3": 0.8096547067901234,
                      "2-3": 0.8050733024691358
                    },
                    "recall_pct": {
                      "0": 21.52777777777778,
                      "1": 22.916666666666668,
                      "2": 77.08333333333333,
                      "3": 62.5
                    }
                  }
                },
                "seed1-outer6": {
                  "C": {
                    "confusion": [
                      [
                        122,
                        11,
                        9,
                        2
                      ],
                      [
                        17,
                        120,
                        3,
                        4
                      ],
                      [
                        55,
                        23,
                        63,
                        3
                      ],
                      [
                        47,
                        30,
                        5,
                        62
                      ]
                    ],
                    "correct": 367,
                    "denominator": 576,
                    "macro_f1_pct": 62.6179434221479,
                    "nll": 0.9310995607882949,
                    "pairwise_auc": {
                      "0-1": 0.9401041666666666,
                      "0-2": 0.8586998456790124,
                      "0-3": 0.9053337191358025,
                      "1-2": 0.9284818672839507,
                      "1-3": 0.9092881944444444,
                      "2-3": 0.9318576388888888
                    },
                    "recall_pct": {
                      "0": 84.72222222222223,
                      "1": 83.33333333333333,
                      "2": 43.75,
                      "3": 43.05555555555556
                    }
                  },
                  "K": {
                    "confusion": [
                      [
                        126,
                        11,
                        6,
                        1
                      ],
                      [
                        18,
                        117,
                        5,
                        4
                      ],
                      [
                        50,
                        28,
                        63,
                        3
                      ],
                      [
                        45,
                        35,
                        7,
                        57
                      ]
                    ],
                    "correct": 363,
                    "denominator": 576,
                    "macro_f1_pct": 61.548136365407714,
                    "nll": 0.9740080068603724,
                    "pairwise_auc": {
                      "0-1": 0.9508101851851852,
                      "0-2": 0.874951774691358,
                      "0-3": 0.9105420524691358,
                      "1-2": 0.9182581018518519,
                      "1-3": 0.9033082561728395,
                      "2-3": 0.9204282407407407
                    },
                    "recall_pct": {
                      "0": 87.5,
                      "1": 81.25,
                      "2": 43.75,
                      "3": 39.583333333333336
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        126,
                        10,
                        8,
                        0
                      ],
                      [
                        16,
                        123,
                        3,
                        2
                      ],
                      [
                        55,
                        26,
                        60,
                        3
                      ],
                      [
                        53,
                        38,
                        7,
                        46
                      ]
                    ],
                    "correct": 355,
                    "denominator": 576,
                    "macro_f1_pct": 59.333423639957125,
                    "nll": 0.9908104795283624,
                    "pairwise_auc": {
                      "0-1": 0.9495563271604939,
                      "0-2": 0.8639564043209876,
                      "0-3": 0.9129050925925926,
                      "1-2": 0.9256365740740741,
                      "1-3": 0.9226466049382716,
                      "2-3": 0.9197530864197531
                    },
                    "recall_pct": {
                      "0": 87.5,
                      "1": 85.41666666666667,
                      "2": 41.666666666666664,
                      "3": 31.944444444444443
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        125,
                        10,
                        7,
                        2
                      ],
                      [
                        23,
                        112,
                        6,
                        3
                      ],
                      [
                        52,
                        19,
                        69,
                        4
                      ],
                      [
                        46,
                        29,
                        7,
                        62
                      ]
                    ],
                    "correct": 368,
                    "denominator": 576,
                    "macro_f1_pct": 63.08550753405211,
                    "nll": 0.9077297145656694,
                    "pairwise_auc": {
                      "0-1": 0.9577064043209876,
                      "0-2": 0.8622202932098766,
                      "0-3": 0.9095293209876543,
                      "1-2": 0.9261670524691358,
                      "1-3": 0.9255883487654321,
                      "2-3": 0.949170524691358
                    },
                    "recall_pct": {
                      "0": 86.80555555555556,
                      "1": 77.77777777777777,
                      "2": 47.916666666666664,
                      "3": 43.05555555555556
                    }
                  }
                },
                "seed1-outer7": {
                  "C": {
                    "confusion": [
                      [
                        105,
                        10,
                        13,
                        16
                      ],
                      [
                        0,
                        128,
                        2,
                        14
                      ],
                      [
                        9,
                        45,
                        67,
                        23
                      ],
                      [
                        1,
                        12,
                        7,
                        124
                      ]
                    ],
                    "correct": 424,
                    "denominator": 576,
                    "macro_f1_pct": 72.84165046544967,
                    "nll": 0.6886346860009351,
                    "pairwise_auc": {
                      "0-1": 0.9895833333333334,
                      "0-2": 0.929639274691358,
                      "0-3": 0.9761766975308642,
                      "1-2": 0.9502314814814815,
                      "1-3": 0.9640721450617284,
                      "2-3": 0.9444444444444444
                    },
                    "recall_pct": {
                      "0": 72.91666666666667,
                      "1": 88.88888888888889,
                      "2": 46.52777777777778,
                      "3": 86.11111111111111
                    }
                  },
                  "K": {
                    "confusion": [
                      [
                        105,
                        11,
                        12,
                        16
                      ],
                      [
                        0,
                        130,
                        1,
                        13
                      ],
                      [
                        8,
                        53,
                        60,
                        23
                      ],
                      [
                        1,
                        14,
                        4,
                        125
                      ]
                    ],
                    "correct": 420,
                    "denominator": 576,
                    "macro_f1_pct": 71.85981191811925,
                    "nll": 0.7040259362330666,
                    "pairwise_auc": {
                      "0-1": 0.9927179783950617,
                      "0-2": 0.9279031635802469,
                      "0-3": 0.9756944444444444,
                      "1-2": 0.9419367283950617,
                      "1-3": 0.9606963734567902,
                      "2-3": 0.9478202160493827
                    },
                    "recall_pct": {
                      "0": 72.91666666666667,
                      "1": 90.27777777777777,
                      "2": 41.666666666666664,
                      "3": 86.80555555555556
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        105,
                        9,
                        9,
                        21
                      ],
                      [
                        0,
                        124,
                        2,
                        18
                      ],
                      [
                        9,
                        41,
                        68,
                        26
                      ],
                      [
                        0,
                        12,
                        5,
                        127
                      ]
                    ],
                    "correct": 424,
                    "denominator": 576,
                    "macro_f1_pct": 72.94780622274503,
                    "nll": 0.6840231336192283,
                    "pairwise_auc": {
                      "0-1": 0.9888117283950617,
                      "0-2": 0.9268422067901234,
                      "0-3": 0.9771412037037037,
                      "1-2": 0.943383487654321,
                      "1-3": 0.9628182870370371,
                      "2-3": 0.9545717592592593
                    },
                    "recall_pct": {
                      "0": 72.91666666666667,
                      "1": 86.11111111111111,
                      "2": 47.22222222222222,
                      "3": 88.19444444444444
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        106,
                        6,
                        10,
                        22
                      ],
                      [
                        1,
                        123,
                        2,
                        18
                      ],
                      [
                        8,
                        39,
                        75,
                        22
                      ],
                      [
                        3,
                        9,
                        7,
                        125
                      ]
                    ],
                    "correct": 429,
                    "denominator": 576,
                    "macro_f1_pct": 74.02636388585519,
                    "nll": 0.6707608792076905,
                    "pairwise_auc": {
                      "0-1": 0.9862557870370371,
                      "0-2": 0.9295910493827161,
                      "0-3": 0.9749228395061729,
                      "1-2": 0.9395736882716049,
                      "1-3": 0.9653742283950617,
                      "2-3": 0.9536072530864198
                    },
                    "recall_pct": {
                      "0": 73.61111111111111,
                      "1": 85.41666666666667,
                      "2": 52.083333333333336,
                      "3": 86.80555555555556
                    }
                  }
                },
                "seed1-outer8": {
                  "C": {
                    "confusion": [
                      [
                        101,
                        37,
                        5,
                        1
                      ],
                      [
                        3,
                        90,
                        29,
                        22
                      ],
                      [
                        12,
                        24,
                        86,
                        22
                      ],
                      [
                        4,
                        2,
                        9,
                        129
                      ]
                    ],
                    "correct": 406,
                    "denominator": 576,
                    "macro_f1_pct": 70.31423764914331,
                    "nll": 0.8064801078473575,
                    "pairwise_auc": {
                      "0-1": 0.9209587191358025,
                      "0-2": 0.9646508487654321,
                      "0-3": 0.9924768518518519,
                      "1-2": 0.8517071759259259,
                      "1-3": 0.9449749228395061,
                      "2-3": 0.9272762345679012
                    },
                    "recall_pct": {
                      "0": 70.13888888888889,
                      "1": 62.5,
                      "2": 59.72222222222222,
                      "3": 89.58333333333333
                    }
                  },
                  "K": {
                    "confusion": [
                      [
                        92,
                        48,
                        3,
                        1
                      ],
                      [
                        4,
                        94,
                        24,
                        22
                      ],
                      [
                        10,
                        27,
                        89,
                        18
                      ],
                      [
                        4,
                        2,
                        10,
                        128
                      ]
                    ],
                    "correct": 403,
                    "denominator": 576,
                    "macro_f1_pct": 69.95963696763677,
                    "nll": 0.7868650168123242,
                    "pairwise_auc": {
                      "0-1": 0.9242380401234568,
                      "0-2": 0.9705825617283951,
                      "0-3": 0.9931520061728395,
                      "1-2": 0.8578800154320988,
                      "1-3": 0.9450713734567902,
                      "2-3": 0.9396219135802469
                    },
                    "recall_pct": {
                      "0": 63.888888888888886,
                      "1": 65.27777777777777,
                      "2": 61.80555555555556,
                      "3": 88.88888888888889
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        99,
                        41,
                        3,
                        1
                      ],
                      [
                        3,
                        93,
                        30,
                        18
                      ],
                      [
                        10,
                        23,
                        94,
                        17
                      ],
                      [
                        4,
                        1,
                        14,
                        125
                      ]
                    ],
                    "correct": 411,
                    "denominator": 576,
                    "macro_f1_pct": 71.41884388070298,
                    "nll": 0.8039687472651713,
                    "pairwise_auc": {
                      "0-1": 0.9228877314814815,
                      "0-2": 0.9662422839506173,
                      "0-3": 0.9931037808641975,
                      "1-2": 0.8553240740740741,
                      "1-3": 0.9443479938271605,
                      "2-3": 0.9325327932098766
                    },
                    "recall_pct": {
                      "0": 68.75,
                      "1": 64.58333333333333,
                      "2": 65.27777777777777,
                      "3": 86.80555555555556
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        103,
                        34,
                        6,
                        1
                      ],
                      [
                        3,
                        88,
                        35,
                        18
                      ],
                      [
                        13,
                        23,
                        84,
                        24
                      ],
                      [
                        5,
                        1,
                        16,
                        122
                      ]
                    ],
                    "correct": 397,
                    "denominator": 576,
                    "macro_f1_pct": 68.86677413243896,
                    "nll": 1.0277160047912488,
                    "pairwise_auc": {
                      "0-1": 0.9135802469135802,
                      "0-2": 0.9650848765432098,
                      "0-3": 0.9945987654320988,
                      "1-2": 0.84375,
                      "1-3": 0.9529320987654321,
                      "2-3": 0.8978587962962963
                    },
                    "recall_pct": {
                      "0": 71.52777777777777,
                      "1": 61.111111111111114,
                      "2": 58.333333333333336,
                      "3": 84.72222222222223
                    }
                  }
                },
                "seed2-outer0": {
                  "C": {
                    "confusion": [
                      [
                        94,
                        27,
                        21,
                        2
                      ],
                      [
                        17,
                        109,
                        16,
                        2
                      ],
                      [
                        7,
                        7,
                        108,
                        22
                      ],
                      [
                        15,
                        3,
                        57,
                        69
                      ]
                    ],
                    "correct": 380,
                    "denominator": 576,
                    "macro_f1_pct": 65.80269533324623,
                    "nll": 0.8514691772990016,
                    "pairwise_auc": {
                      "0-1": 0.8966049382716049,
                      "0-2": 0.9454571759259259,
                      "0-3": 0.9327256944444444,
                      "1-2": 0.9701967592592593,
                      "1-3": 0.9889564043209876,
                      "2-3": 0.7947048611111112
                    },
                    "recall_pct": {
                      "0": 65.27777777777777,
                      "1": 75.69444444444444,
                      "2": 75.0,
                      "3": 47.916666666666664
                    }
                  },
                  "K": {
                    "confusion": [
                      [
                        115,
                        14,
                        12,
                        3
                      ],
                      [
                        30,
                        103,
                        9,
                        2
                      ],
                      [
                        8,
                        8,
                        106,
                        22
                      ],
                      [
                        22,
                        4,
                        40,
                        78
                      ]
                    ],
                    "correct": 402,
                    "denominator": 576,
                    "macro_f1_pct": 69.59399847987126,
                    "nll": 0.771103230736977,
                    "pairwise_auc": {
                      "0-1": 0.9109760802469136,
                      "0-2": 0.9547164351851852,
                      "0-3": 0.9447820216049383,
                      "1-2": 0.9753568672839507,
                      "1-3": 0.9892939814814815,
                      "2-3": 0.8186246141975309
                    },
                    "recall_pct": {
                      "0": 79.86111111111111,
                      "1": 71.52777777777777,
                      "2": 73.61111111111111,
                      "3": 54.166666666666664
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        113,
                        18,
                        10,
                        3
                      ],
                      [
                        27,
                        104,
                        9,
                        4
                      ],
                      [
                        7,
                        8,
                        108,
                        21
                      ],
                      [
                        19,
                        4,
                        37,
                        84
                      ]
                    ],
                    "correct": 409,
                    "denominator": 576,
                    "macro_f1_pct": 70.86955995530346,
                    "nll": 0.759130119277946,
                    "pairwise_auc": {
                      "0-1": 0.9176793981481481,
                      "0-2": 0.9582368827160493,
                      "0-3": 0.9477719907407407,
                      "1-2": 0.9734278549382716,
                      "1-3": 0.9889081790123457,
                      "2-3": 0.8172260802469136
                    },
                    "recall_pct": {
                      "0": 78.47222222222223,
                      "1": 72.22222222222223,
                      "2": 75.0,
                      "3": 58.333333333333336
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        118,
                        10,
                        10,
                        6
                      ],
                      [
                        47,
                        82,
                        10,
                        5
                      ],
                      [
                        9,
                        8,
                        98,
                        29
                      ],
                      [
                        16,
                        3,
                        34,
                        91
                      ]
                    ],
                    "correct": 389,
                    "denominator": 576,
                    "macro_f1_pct": 67.36336954159205,
                    "nll": 0.8286526583540871,
                    "pairwise_auc": {
                      "0-1": 0.9018132716049383,
                      "0-2": 0.9615644290123457,
                      "0-3": 0.9431423611111112,
                      "1-2": 0.956983024691358,
                      "1-3": 0.9832658179012346,
                      "2-3": 0.8078221450617284
                    },
                    "recall_pct": {
                      "0": 81.94444444444444,
                      "1": 56.94444444444444,
                      "2": 68.05555555555556,
                      "3": 63.19444444444444
                    }
                  }
                },
                "seed2-outer1": {
                  "C": {
                    "confusion": [
                      [
                        30,
                        20,
                        48,
                        46
                      ],
                      [
                        7,
                        43,
                        38,
                        56
                      ],
                      [
                        5,
                        15,
                        89,
                        35
                      ],
                      [
                        12,
                        27,
                        14,
                        91
                      ]
                    ],
                    "correct": 253,
                    "denominator": 576,
                    "macro_f1_pct": 41.804841887430314,
                    "nll": 1.510645725218882,
                    "pairwise_auc": {
                      "0-1": 0.7647087191358025,
                      "0-2": 0.7306134259259259,
                      "0-3": 0.7117091049382716,
                      "1-2": 0.7828896604938271,
                      "1-3": 0.6999903549382716,
                      "2-3": 0.8305362654320988
                    },
                    "recall_pct": {
                      "0": 20.833333333333332,
                      "1": 29.86111111111111,
                      "2": 61.80555555555556,
                      "3": 63.19444444444444
                    }
                  },
                  "K": {
                    "confusion": [
                      [
                        17,
                        24,
                        53,
                        50
                      ],
                      [
                        1,
                        50,
                        39,
                        54
                      ],
                      [
                        2,
                        19,
                        85,
                        38
                      ],
                      [
                        5,
                        33,
                        13,
                        93
                      ]
                    ],
                    "correct": 245,
                    "denominator": 576,
                    "macro_f1_pct": 39.28252524387836,
                    "nll": 1.690511153818935,
                    "pairwise_auc": {
                      "0-1": 0.7330729166666666,
                      "0-2": 0.7289255401234568,
                      "0-3": 0.6825327932098766,
                      "1-2": 0.7795621141975309,
                      "1-3": 0.6926601080246914,
                      "2-3": 0.8210358796296297
                    },
                    "recall_pct": {
                      "0": 11.805555555555555,
                      "1": 34.72222222222222,
                      "2": 59.02777777777778,
                      "3": 64.58333333333333
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        30,
                        24,
                        55,
                        35
                      ],
                      [
                        8,
                        44,
                        45,
                        47
                      ],
                      [
                        6,
                        18,
                        91,
                        29
                      ],
                      [
                        17,
                        26,
                        18,
                        83
                      ]
                    ],
                    "correct": 248,
                    "denominator": 576,
                    "macro_f1_pct": 41.07844809320518,
                    "nll": 1.5335962469754216,
                    "pairwise_auc": {
                      "0-1": 0.7425250771604939,
                      "0-2": 0.7398726851851852,
                      "0-3": 0.6862943672839507,
                      "1-2": 0.7637924382716049,
                      "1-3": 0.6871141975308642,
                      "2-3": 0.8090760030864198
                    },
                    "recall_pct": {
                      "0": 20.833333333333332,
                      "1": 30.555555555555557,
                      "2": 63.19444444444444,
                      "3": 57.638888888888886
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        28,
                        22,
                        49,
                        45
                      ],
                      [
                        5,
                        44,
                        43,
                        52
                      ],
                      [
                        4,
                        11,
                        92,
                        37
                      ],
                      [
                        17,
                        23,
                        17,
                        87
                      ]
                    ],
                    "correct": 251,
                    "denominator": 576,
                    "macro_f1_pct": 41.338242065841435,
                    "nll": 1.289072900744607,
                    "pairwise_auc": {
                      "0-1": 0.7591145833333334,
                      "0-2": 0.7332175925925926,
                      "0-3": 0.6529706790123457,
                      "1-2": 0.7853491512345679,
                      "1-3": 0.6905864197530864,
                      "2-3": 0.8272087191358025
                    },
                    "recall_pct": {
                      "0": 19.444444444444443,
                      "1": 30.555555555555557,
                      "2": 63.888888888888886,
                      "3": 60.416666666666664
                    }
                  }
                },
                "seed2-outer2": {
                  "C": {
                    "confusion": [
                      [
                        109,
                        10,
                        19,
                        6
                      ],
                      [
                        9,
                        118,
                        9,
                        8
                      ],
                      [
                        8,
                        3,
                        127,
                        6
                      ],
                      [
                        5,
                        3,
                        16,
                        120
                      ]
                    ],
                    "correct": 474,
                    "denominator": 576,
                    "macro_f1_pct": 82.32669412302607,
                    "nll": 0.5055521082503769,
                    "pairwise_auc": {
                      "0-1": 0.9723186728395061,
                      "0-2": 0.9614197530864198,
                      "0-3": 0.9829282407407407,
                      "1-2": 0.9851466049382716,
                      "1-3": 0.9881365740740741,
                      "2-3": 0.9744888117283951
                    },
                    "recall_pct": {
                      "0": 75.69444444444444,
                      "1": 81.94444444444444,
                      "2": 88.19444444444444,
                      "3": 83.33333333333333
                    }
                  },
                  "K": {
                    "confusion": [
                      [
                        117,
                        6,
                        19,
                        2
                      ],
                      [
                        15,
                        116,
                        11,
                        2
                      ],
                      [
                        7,
                        2,
                        132,
                        3
                      ],
                      [
                        8,
                        4,
                        16,
                        116
                      ]
                    ],
                    "correct": 481,
                    "denominator": 576,
                    "macro_f1_pct": 83.6463630471553,
                    "nll": 0.5373882275618781,
                    "pairwise_auc": {
                      "0-1": 0.9723186728395061,
                      "0-2": 0.9635416666666666,
                      "0-3": 0.9778163580246914,
                      "1-2": 0.9829282407407407,
                      "1-3": 0.9835551697530864,
                      "2-3": 0.9743441358024691
                    },
                    "recall_pct": {
                      "0": 81.25,
                      "1": 80.55555555555556,
                      "2": 91.66666666666667,
                      "3": 80.55555555555556
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        112,
                        6,
                        17,
                        9
                      ],
                      [
                        17,
                        98,
                        18,
                        11
                      ],
                      [
                        9,
                        0,
                        128,
                        7
                      ],
                      [
                        8,
                        2,
                        14,
                        120
                      ]
                    ],
                    "correct": 458,
                    "denominator": 576,
                    "macro_f1_pct": 79.46659623266699,
                    "nll": 0.5305742053511077,
                    "pairwise_auc": {
                      "0-1": 0.9770447530864198,
                      "0-2": 0.9691358024691358,
                      "0-3": 0.9758391203703703,
                      "1-2": 0.9846161265432098,
                      "1-3": 0.9822530864197531,
                      "2-3": 0.9729938271604939
                    },
                    "recall_pct": {
                      "0": 77.77777777777777,
                      "1": 68.05555555555556,
                      "2": 88.88888888888889,
                      "3": 83.33333333333333
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        124,
                        4,
                        12,
                        4
                      ],
                      [
                        26,
                        91,
                        15,
                        12
                      ],
                      [
                        15,
                        1,
                        123,
                        5
                      ],
                      [
                        8,
                        2,
                        12,
                        122
                      ]
                    ],
                    "correct": 460,
                    "denominator": 576,
                    "macro_f1_pct": 79.71240713039623,
                    "nll": 0.6218388518009792,
                    "pairwise_auc": {
                      "0-1": 0.9644097222222222,
                      "0-2": 0.9644097222222222,
                      "0-3": 0.9743441358024691,
                      "1-2": 0.988233024691358,
                      "1-3": 0.9844714506172839,
                      "2-3": 0.9735243055555556
                    },
                    "recall_pct": {
                      "0": 86.11111111111111,
                      "1": 63.19444444444444,
                      "2": 85.41666666666667,
                      "3": 84.72222222222223
                    }
                  }
                },
                "seed2-outer3": {
                  "C": {
                    "confusion": [
                      [
                        31,
                        33,
                        75,
                        5
                      ],
                      [
                        5,
                        96,
                        40,
                        3
                      ],
                      [
                        11,
                        22,
                        103,
                        8
                      ],
                      [
                        6,
                        33,
                        51,
                        54
                      ]
                    ],
                    "correct": 284,
                    "denominator": 576,
                    "macro_f1_pct": 47.58872273211281,
                    "nll": 1.38172310049053,
                    "pairwise_auc": {
                      "0-1": 0.8483314043209876,
                      "0-2": 0.7307098765432098,
                      "0-3": 0.9063946759259259,
                      "1-2": 0.8190586419753086,
                      "1-3": 0.8923611111111112,
                      "2-3": 0.8465952932098766
                    },
                    "recall_pct": {
                      "0": 21.52777777777778,
                      "1": 66.66666666666667,
                      "2": 71.52777777777777,
                      "3": 37.5
                    }
                  },
                  "K": {
                    "confusion": [
                      [
                        35,
                        34,
                        71,
                        4
                      ],
                      [
                        3,
                        98,
                        41,
                        2
                      ],
                      [
                        6,
                        24,
                        105,
                        9
                      ],
                      [
                        3,
                        39,
                        51,
                        51
                      ]
                    ],
                    "correct": 289,
                    "denominator": 576,
                    "macro_f1_pct": 48.502156540516246,
                    "nll": 1.402174517388616,
                    "pairwise_auc": {
                      "0-1": 0.8449074074074074,
                      "0-2": 0.7487943672839507,
                      "0-3": 0.9172453703703703,
                      "1-2": 0.8219039351851852,
                      "1-3": 0.8951099537037037,
                      "2-3": 0.841772762345679
                    },
                    "recall_pct": {
                      "0": 24.305555555555557,
                      "1": 68.05555555555556,
                      "2": 72.91666666666667,
                      "3": 35.416666666666664
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        34,
                        33,
                        72,
                        5
                      ],
                      [
                        4,
                        99,
                        39,
                        2
                      ],
                      [
                        6,
                        21,
                        110,
                        7
                      ],
                      [
                        4,
                        33,
                        51,
                        56
                      ]
                    ],
                    "correct": 299,
                    "denominator": 576,
                    "macro_f1_pct": 50.15943266235322,
                    "nll": 1.3382280682022212,
                    "pairwise_auc": {
                      "0-1": 0.857397762345679,
                      "0-2": 0.7757523148148148,
                      "0-3": 0.9158950617283951,
                      "1-2": 0.8405671296296297,
                      "1-3": 0.9017168209876543,
                      "2-3": 0.8416763117283951
                    },
                    "recall_pct": {
                      "0": 23.61111111111111,
                      "1": 68.75,
                      "2": 76.38888888888889,
                      "3": 38.888888888888886
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        34,
                        35,
                        68,
                        7
                      ],
                      [
                        2,
                        101,
                        37,
                        4
                      ],
                      [
                        8,
                        27,
                        96,
                        13
                      ],
                      [
                        2,
                        37,
                        39,
                        66
                      ]
                    ],
                    "correct": 297,
                    "denominator": 576,
                    "macro_f1_pct": 50.23016508175626,
                    "nll": 1.1275621030847138,
                    "pairwise_auc": {
                      "0-1": 0.8577353395061729,
                      "0-2": 0.7578125,
                      "0-3": 0.9110725308641975,
                      "1-2": 0.8157793209876543,
                      "1-3": 0.9068287037037037,
                      "2-3": 0.8448109567901234
                    },
                    "recall_pct": {
                      "0": 23.61111111111111,
                      "1": 70.13888888888889,
                      "2": 66.66666666666667,
                      "3": 45.833333333333336
                    }
                  }
                },
                "seed2-outer4": {
                  "C": {
                    "confusion": [
                      [
                        140,
                        4,
                        0,
                        0
                      ],
                      [
                        36,
                        104,
                        3,
                        1
                      ],
                      [
                        98,
                        29,
                        17,
                        0
                      ],
                      [
                        116,
                        28,
                        0,
                        0
                      ]
                    ],
                    "correct": 261,
                    "denominator": 576,
                    "macro_f1_pct": 35.12002002587932,
                    "nll": 1.7023138558563298,
                    "pairwise_auc": {
                      "0-1": 0.9413097993827161,
                      "0-2": 0.8976658950617284,
                      "0-3": 0.7950424382716049,
                      "1-2": 0.8852719907407407,
                      "1-3": 0.8187692901234568,
                      "2-3": 0.9195119598765432
                    },
                    "recall_pct": {
                      "0": 97.22222222222223,
                      "1": 72.22222222222223,
                      "2": 11.805555555555555,
                      "3": 0.0
                    }
                  },
                  "K": {
                    "confusion": [
                      [
                        142,
                        2,
                        0,
                        0
                      ],
                      [
                        54,
                        89,
                        0,
                        1
                      ],
                      [
                        109,
                        22,
                        13,
                        0
                      ],
                      [
                        127,
                        17,
                        0,
                        0
                      ]
                    ],
                    "correct": 244,
                    "denominator": 576,
                    "macro_f1_pct": 32.70739218983268,
                    "nll": 1.765345045302627,
                    "pairwise_auc": {
                      "0-1": 0.9488811728395061,
                      "0-2": 0.9078896604938271,
                      "0-3": 0.8192997685185185,
                      "1-2": 0.8881172839506173,
                      "1-3": 0.8229166666666666,
                      "2-3": 0.9286747685185185
                    },
                    "recall_pct": {
                      "0": 98.61111111111111,
                      "1": 61.80555555555556,
                      "2": 9.027777777777779,
                      "3": 0.0
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        143,
                        1,
                        0,
                        0
                      ],
                      [
                        72,
                        72,
                        0,
                        0
                      ],
                      [
                        125,
                        14,
                        5,
                        0
                      ],
                      [
                        129,
                        15,
                        0,
                        0
                      ]
                    ],
                    "correct": 220,
                    "denominator": 576,
                    "macro_f1_pct": 27.97594648817285,
                    "nll": 2.028283880026064,
                    "pairwise_auc": {
                      "0-1": 0.9352334104938271,
                      "0-2": 0.8896122685185185,
                      "0-3": 0.8234953703703703,
                      "1-2": 0.8970389660493827,
                      "1-3": 0.8191068672839507,
                      "2-3": 0.9249614197530864
                    },
                    "recall_pct": {
                      "0": 99.30555555555556,
                      "1": 50.0,
                      "2": 3.4722222222222223,
                      "3": 0.0
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        142,
                        2,
                        0,
                        0
                      ],
                      [
                        55,
                        88,
                        1,
                        0
                      ],
                      [
                        104,
                        27,
                        13,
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
                    "denominator": 576,
                    "macro_f1_pct": 32.35384959271673,
                    "nll": 1.3710213736797747,
                    "pairwise_auc": {
                      "0-1": 0.9497492283950617,
                      "0-2": 0.9088541666666666,
                      "0-3": 0.8405671296296297,
                      "1-2": 0.8798225308641975,
                      "1-3": 0.8158757716049383,
                      "2-3": 0.9217785493827161
                    },
                    "recall_pct": {
                      "0": 98.61111111111111,
                      "1": 61.111111111111114,
                      "2": 9.027777777777779,
                      "3": 0.0
                    }
                  }
                },
                "seed2-outer5": {
                  "C": {
                    "confusion": [
                      [
                        17,
                        11,
                        64,
                        52
                      ],
                      [
                        5,
                        28,
                        56,
                        55
                      ],
                      [
                        2,
                        1,
                        114,
                        27
                      ],
                      [
                        5,
                        3,
                        48,
                        88
                      ]
                    ],
                    "correct": 247,
                    "denominator": 576,
                    "macro_f1_pct": 37.80206542736876,
                    "nll": 1.6209087151942834,
                    "pairwise_auc": {
                      "0-1": 0.8667534722222222,
                      "0-2": 0.8810281635802469,
                      "0-3": 0.8194444444444444,
                      "1-2": 0.8599054783950617,
                      "1-3": 0.7969714506172839,
                      "2-3": 0.8001543209876543
                    },
                    "recall_pct": {
                      "0": 11.805555555555555,
                      "1": 19.444444444444443,
                      "2": 79.16666666666667,
                      "3": 61.111111111111114
                    }
                  },
                  "K": {
                    "confusion": [
                      [
                        17,
                        8,
                        61,
                        58
                      ],
                      [
                        3,
                        27,
                        58,
                        56
                      ],
                      [
                        2,
                        3,
                        109,
                        30
                      ],
                      [
                        4,
                        5,
                        45,
                        90
                      ]
                    ],
                    "correct": 243,
                    "denominator": 576,
                    "macro_f1_pct": 37.193557606168696,
                    "nll": 1.7033498896799688,
                    "pairwise_auc": {
                      "0-1": 0.8659336419753086,
                      "0-2": 0.8815104166666666,
                      "0-3": 0.8152488425925926,
                      "1-2": 0.8575424382716049,
                      "1-3": 0.7985628858024691,
                      "2-3": 0.7989969135802469
                    },
                    "recall_pct": {
                      "0": 11.805555555555555,
                      "1": 18.75,
                      "2": 75.69444444444444,
                      "3": 62.5
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        22,
                        6,
                        67,
                        49
                      ],
                      [
                        3,
                        21,
                        62,
                        58
                      ],
                      [
                        3,
                        3,
                        108,
                        30
                      ],
                      [
                        7,
                        4,
                        40,
                        93
                      ]
                    ],
                    "correct": 244,
                    "denominator": 576,
                    "macro_f1_pct": 37.303886206772006,
                    "nll": 1.6756119529452405,
                    "pairwise_auc": {
                      "0-1": 0.8782793209876543,
                      "0-2": 0.8887924382716049,
                      "0-3": 0.8233506944444444,
                      "1-2": 0.86328125,
                      "1-3": 0.8029513888888888,
                      "2-3": 0.8227237654320988
                    },
                    "recall_pct": {
                      "0": 15.277777777777779,
                      "1": 14.583333333333334,
                      "2": 75.0,
                      "3": 64.58333333333333
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        16,
                        5,
                        64,
                        59
                      ],
                      [
                        3,
                        13,
                        68,
                        60
                      ],
                      [
                        1,
                        1,
                        110,
                        32
                      ],
                      [
                        3,
                        1,
                        38,
                        102
                      ]
                    ],
                    "correct": 241,
                    "denominator": 576,
                    "macro_f1_pct": 34.571879516083435,
                    "nll": 2.29133150615894,
                    "pairwise_auc": {
                      "0-1": 0.8801601080246914,
                      "0-2": 0.9134837962962963,
                      "0-3": 0.8347800925925926,
                      "1-2": 0.8614969135802469,
                      "1-3": 0.8034336419753086,
                      "2-3": 0.8200231481481481
                    },
                    "recall_pct": {
                      "0": 11.11111111111111,
                      "1": 9.027777777777779,
                      "2": 76.38888888888889,
                      "3": 70.83333333333333
                    }
                  }
                },
                "seed2-outer6": {
                  "C": {
                    "confusion": [
                      [
                        130,
                        10,
                        4,
                        0
                      ],
                      [
                        23,
                        113,
                        2,
                        6
                      ],
                      [
                        61,
                        27,
                        54,
                        2
                      ],
                      [
                        45,
                        31,
                        7,
                        61
                      ]
                    ],
                    "correct": 358,
                    "denominator": 576,
                    "macro_f1_pct": 60.62910499977667,
                    "nll": 0.9687126704244196,
                    "pairwise_auc": {
                      "0-1": 0.9408275462962963,
                      "0-2": 0.8799672067901234,
                      "0-3": 0.9159432870370371,
                      "1-2": 0.9163290895061729,
                      "1-3": 0.9142554012345679,
                      "2-3": 0.9279513888888888
                    },
                    "recall_pct": {
                      "0": 90.27777777777777,
                      "1": 78.47222222222223,
                      "2": 37.5,
                      "3": 42.361111111111114
                    }
                  },
                  "K": {
                    "confusion": [
                      [
                        125,
                        9,
                        8,
                        2
                      ],
                      [
                        18,
                        114,
                        6,
                        6
                      ],
                      [
                        47,
                        22,
                        72,
                        3
                      ],
                      [
                        46,
                        24,
                        15,
                        59
                      ]
                    ],
                    "correct": 370,
                    "denominator": 576,
                    "macro_f1_pct": 63.13715532085331,
                    "nll": 0.9241540627297667,
                    "pairwise_auc": {
                      "0-1": 0.9421778549382716,
                      "0-2": 0.8746624228395061,
                      "0-3": 0.9065393518518519,
                      "1-2": 0.9091435185185185,
                      "1-3": 0.9326774691358025,
                      "2-3": 0.9371624228395061
                    },
                    "recall_pct": {
                      "0": 86.80555555555556,
                      "1": 79.16666666666667,
                      "2": 50.0,
                      "3": 40.97222222222222
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        132,
                        5,
                        7,
                        0
                      ],
                      [
                        22,
                        116,
                        2,
                        4
                      ],
                      [
                        60,
                        21,
                        61,
                        2
                      ],
                      [
                        62,
                        33,
                        5,
                        44
                      ]
                    ],
                    "correct": 353,
                    "denominator": 576,
                    "macro_f1_pct": 59.16325072094032,
                    "nll": 1.0007553325171534,
                    "pairwise_auc": {
                      "0-1": 0.9501350308641975,
                      "0-2": 0.8875385802469136,
                      "0-3": 0.9064429012345679,
                      "1-2": 0.9234182098765432,
                      "1-3": 0.9174382716049383,
                      "2-3": 0.9286265432098766
                    },
                    "recall_pct": {
                      "0": 91.66666666666667,
                      "1": 80.55555555555556,
                      "2": 42.361111111111114,
                      "3": 30.555555555555557
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        129,
                        8,
                        7,
                        0
                      ],
                      [
                        26,
                        106,
                        9,
                        3
                      ],
                      [
                        58,
                        20,
                        64,
                        2
                      ],
                      [
                        55,
                        40,
                        9,
                        40
                      ]
                    ],
                    "correct": 339,
                    "denominator": 576,
                    "macro_f1_pct": 56.63792263390164,
                    "nll": 0.9713699878618751,
                    "pairwise_auc": {
                      "0-1": 0.9550057870370371,
                      "0-2": 0.8674286265432098,
                      "0-3": 0.9144965277777778,
                      "1-2": 0.9109760802469136,
                      "1-3": 0.9129533179012346,
                      "2-3": 0.9365354938271605
                    },
                    "recall_pct": {
                      "0": 89.58333333333333,
                      "1": 73.61111111111111,
                      "2": 44.44444444444444,
                      "3": 27.77777777777778
                    }
                  }
                },
                "seed2-outer7": {
                  "C": {
                    "confusion": [
                      [
                        108,
                        6,
                        12,
                        18
                      ],
                      [
                        0,
                        131,
                        2,
                        11
                      ],
                      [
                        11,
                        45,
                        69,
                        19
                      ],
                      [
                        1,
                        13,
                        5,
                        125
                      ]
                    ],
                    "correct": 433,
                    "denominator": 576,
                    "macro_f1_pct": 74.36285736109741,
                    "nll": 0.6987834291708102,
                    "pairwise_auc": {
                      "0-1": 0.990210262345679,
                      "0-2": 0.9235146604938271,
                      "0-3": 0.9767554012345679,
                      "1-2": 0.9449266975308642,
                      "1-3": 0.9606481481481481,
                      "2-3": 0.9451195987654321
                    },
                    "recall_pct": {
                      "0": 75.0,
                      "1": 90.97222222222223,
                      "2": 47.916666666666664,
                      "3": 86.80555555555556
                    }
                  },
                  "K": {
                    "confusion": [
                      [
                        107,
                        6,
                        11,
                        20
                      ],
                      [
                        0,
                        126,
                        3,
                        15
                      ],
                      [
                        14,
                        32,
                        76,
                        22
                      ],
                      [
                        1,
                        10,
                        4,
                        129
                      ]
                    ],
                    "correct": 438,
                    "denominator": 576,
                    "macro_f1_pct": 75.4359438096806,
                    "nll": 0.6720635708480555,
                    "pairwise_auc": {
                      "0-1": 0.9878954475308642,
                      "0-2": 0.9226948302469136,
                      "0-3": 0.9787808641975309,
                      "1-2": 0.9490740740740741,
                      "1-3": 0.9619020061728395,
                      "2-3": 0.956983024691358
                    },
                    "recall_pct": {
                      "0": 74.30555555555556,
                      "1": 87.5,
                      "2": 52.77777777777778,
                      "3": 89.58333333333333
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        112,
                        6,
                        10,
                        16
                      ],
                      [
                        2,
                        122,
                        2,
                        18
                      ],
                      [
                        15,
                        33,
                        73,
                        23
                      ],
                      [
                        2,
                        10,
                        5,
                        127
                      ]
                    ],
                    "correct": 434,
                    "denominator": 576,
                    "macro_f1_pct": 74.6867624245673,
                    "nll": 0.6669562793261772,
                    "pairwise_auc": {
                      "0-1": 0.9862075617283951,
                      "0-2": 0.9210551697530864,
                      "0-3": 0.9770929783950617,
                      "1-2": 0.9408275462962963,
                      "1-3": 0.9629629629629629,
                      "2-3": 0.9562114197530864
                    },
                    "recall_pct": {
                      "0": 77.77777777777777,
                      "1": 84.72222222222223,
                      "2": 50.69444444444444,
                      "3": 88.19444444444444
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        95,
                        4,
                        18,
                        27
                      ],
                      [
                        1,
                        109,
                        7,
                        27
                      ],
                      [
                        11,
                        23,
                        86,
                        24
                      ],
                      [
                        1,
                        5,
                        11,
                        127
                      ]
                    ],
                    "correct": 417,
                    "denominator": 576,
                    "macro_f1_pct": 72.33226930746159,
                    "nll": 0.7067374767535226,
                    "pairwise_auc": {
                      "0-1": 0.9828800154320988,
                      "0-2": 0.919897762345679,
                      "0-3": 0.9751639660493827,
                      "1-2": 0.9405864197530864,
                      "1-3": 0.9656153549382716,
                      "2-3": 0.9454571759259259
                    },
                    "recall_pct": {
                      "0": 65.97222222222223,
                      "1": 75.69444444444444,
                      "2": 59.72222222222222,
                      "3": 88.19444444444444
                    }
                  }
                },
                "seed2-outer8": {
                  "C": {
                    "confusion": [
                      [
                        96,
                        43,
                        4,
                        1
                      ],
                      [
                        3,
                        95,
                        38,
                        8
                      ],
                      [
                        11,
                        26,
                        93,
                        14
                      ],
                      [
                        9,
                        4,
                        29,
                        102
                      ]
                    ],
                    "correct": 386,
                    "denominator": 576,
                    "macro_f1_pct": 67.53181994879523,
                    "nll": 0.8288428137475448,
                    "pairwise_auc": {
                      "0-1": 0.9237075617283951,
                      "0-2": 0.9604552469135802,
                      "0-3": 0.9936824845679012,
                      "1-2": 0.8348283179012346,
                      "1-3": 0.9422743055555556,
                      "2-3": 0.9142554012345679
                    },
                    "recall_pct": {
                      "0": 66.66666666666667,
                      "1": 65.97222222222223,
                      "2": 64.58333333333333,
                      "3": 70.83333333333333
                    }
                  },
                  "K": {
                    "confusion": [
                      [
                        95,
                        43,
                        5,
                        1
                      ],
                      [
                        2,
                        92,
                        37,
                        13
                      ],
                      [
                        9,
                        22,
                        95,
                        18
                      ],
                      [
                        6,
                        3,
                        21,
                        114
                      ]
                    ],
                    "correct": 396,
                    "denominator": 576,
                    "macro_f1_pct": 69.06991568235357,
                    "nll": 0.8407426045026676,
                    "pairwise_auc": {
                      "0-1": 0.914110725308642,
                      "0-2": 0.9603105709876543,
                      "0-3": 0.9923804012345679,
                      "1-2": 0.839891975308642,
                      "1-3": 0.9317611882716049,
                      "2-3": 0.9234182098765432
                    },
                    "recall_pct": {
                      "0": 65.97222222222223,
                      "1": 63.888888888888886,
                      "2": 65.97222222222223,
                      "3": 79.16666666666667
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        89,
                        49,
                        5,
                        1
                      ],
                      [
                        2,
                        88,
                        43,
                        11
                      ],
                      [
                        8,
                        25,
                        95,
                        16
                      ],
                      [
                        6,
                        2,
                        31,
                        105
                      ]
                    ],
                    "correct": 377,
                    "denominator": 576,
                    "macro_f1_pct": 66.04737573978613,
                    "nll": 0.8906752682081781,
                    "pairwise_auc": {
                      "0-1": 0.9068287037037037,
                      "0-2": 0.9569347993827161,
                      "0-3": 0.9933449074074074,
                      "1-2": 0.824170524691358,
                      "1-3": 0.9381751543209876,
                      "2-3": 0.9088541666666666
                    },
                    "recall_pct": {
                      "0": 61.80555555555556,
                      "1": 61.111111111111114,
                      "2": 65.97222222222223,
                      "3": 72.91666666666667
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        82,
                        55,
                        6,
                        1
                      ],
                      [
                        2,
                        91,
                        41,
                        10
                      ],
                      [
                        12,
                        25,
                        83,
                        24
                      ],
                      [
                        5,
                        4,
                        26,
                        109
                      ]
                    ],
                    "correct": 365,
                    "denominator": 576,
                    "macro_f1_pct": 63.75496120600801,
                    "nll": 1.0962279910379251,
                    "pairwise_auc": {
                      "0-1": 0.9173418209876543,
                      "0-2": 0.9510513117283951,
                      "0-3": 0.9958043981481481,
                      "1-2": 0.8301986882716049,
                      "1-3": 0.9451678240740741,
                      "2-3": 0.9012345679012346
                    },
                    "recall_pct": {
                      "0": 56.94444444444444,
                      "1": 63.19444444444444,
                      "2": 57.638888888888886,
                      "3": 75.69444444444444
                    }
                  }
                }
              },
              "gates": {
                "P-C_LOO": false,
                "P-K_LOO": false,
                "P-S0_LOO": false,
                "P_C_accuracy": false,
                "P_C_each_seed_positive": false,
                "P_K_accuracy": false,
                "P_K_each_seed_positive": false,
                "P_S0_accuracy": false,
                "P_S0_each_seed_positive": false,
                "P_S0_individual_harm": true,
                "distinguishable": true
              },
              "outcome": "NO_SIGNAL",
              "people_harmed_at_least_10pp": [],
              "people_harmed_at_least_5pp": [],
              "utility": false
            }
          },
          "fit_count": 72,
          "fit_seal_sha256": "b9e9eaf3f93d65d3d1da7e2b2b6ff3efcfdf262c10d8a0903c310af2f95e03d4",
          "hosts_sha256": "e4845bad54f7ccf287cffc7b5a1f16e3e6eff14b63221faf2453a1100a3b1d00",
          "intake_proof": {
            "analysis_receipt_sha256": "b71e3daec280e5d2315b8bfb00a91f1991bf35ebf305ab9b063ad37edcd289d1",
            "artifact_manifest_sha256": "58d6ea60d25892cd2e615391eea72715460c58e621bbb29ac021edc791412ebd",
            "contract_sha256": "263462a61d0d86163c03eeecee639b635b1b56a0cd1896d5cfc36e2424c41ba2",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-17_mvcnet_allocation_rms_lab10-full-w1",
            "transaction_id": "2026-12-17_mvcnet_allocation_rms_lab10-tx",
            "transfer_bytes": 23475815,
            "verified": true
          },
          "outcome": "NO_SIGNAL",
          "round_id": "mvcnet-allocation-rms-001-v1",
          "run_id": "2026-12-17_mvcnet_allocation_rms_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [],
          "transaction_id": "2026-12-17_mvcnet_allocation_rms_lab10-tx",
          "utility": false
        },
        "next_training_authorized": false,
        "reason": "STOP_FIXED_METHOD",
        "round_id": "mvcnet-allocation-rms-001-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-allocation-rms-001-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-allocation-rms-001-v1",
      "round_id": "mvcnet-allocation-rms-001-v1",
      "run": {
        "bundle_id": "2026-12-17_mvcnet_allocation_rms_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 33.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 148,
        "recorded_at": "2026-12-16T17:32:44.899503+00:00",
        "round_id": "mvcnet-allocation-rms-001-v1",
        "run_prefix": "2026-12-17_mvcnet_allocation_rms_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-16T17:33:56.214518+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-17_mvcnet_allocation_rms_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-16T17:34:03.621034+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-17_mvcnet_allocation_rms_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-16T17:34:28.715894+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-17_mvcnet_allocation_rms_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "263462a61d0d86163c03eeecee639b635b1b56a0cd1896d5cfc36e2424c41ba2",
                "execution_seconds": 19.356430292129517,
                "queue_seconds": 3.633864641189575,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-17_mvcnet_allocation_rms_lab10-full-w1",
                "transaction_id": "2026-12-17_mvcnet_allocation_rms_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 22.990294933319092
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-17T03:46:03.160668+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-17_mvcnet_allocation_rms_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "263462a61d0d86163c03eeecee639b635b1b56a0cd1896d5cfc36e2424c41ba2",
                "execution_seconds": 35227.08835506439,
                "queue_seconds": 1491.3911480903625,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-17_mvcnet_allocation_rms_lab10-full-w1",
                "transaction_id": "2026-12-17_mvcnet_allocation_rms_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 36718.479503154755
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-17T04:35:06.189718+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "science",
              "run_id": "2026-12-17_mvcnet_allocation_rms_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "263462a61d0d86163c03eeecee639b635b1b56a0cd1896d5cfc36e2424c41ba2",
                "execution_seconds": 38086.632956027985,
                "queue_seconds": 1574.9801230430603,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-17_mvcnet_allocation_rms_lab10-full-w1",
                "transaction_id": "2026-12-17_mvcnet_allocation_rms_lab10-tx",
                "waiting_for_resources": true,
                "wall_seconds": 39661.613079071045
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-17T07:20:07.260727+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-17_mvcnet_allocation_rms_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "263462a61d0d86163c03eeecee639b635b1b56a0cd1896d5cfc36e2424c41ba2",
                "execution_seconds": 43032.14788842201,
                "queue_seconds": 6153.070322751999,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-17_mvcnet_allocation_rms_lab10-full-w1",
                "transaction_id": "2026-12-17_mvcnet_allocation_rms_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 49185.21821117401
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-17T07:42:16.914100+00:00",
            "result": {
              "analysis_receipt_sha256": "b71e3daec280e5d2315b8bfb00a91f1991bf35ebf305ab9b063ad37edcd289d1",
              "artifact_manifest_sha256": "58d6ea60d25892cd2e615391eea72715460c58e621bbb29ac021edc791412ebd",
              "contract_sha256": "263462a61d0d86163c03eeecee639b635b1b56a0cd1896d5cfc36e2424c41ba2",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-17_mvcnet_allocation_rms_lab10-full-w1",
              "transaction_id": "2026-12-17_mvcnet_allocation_rms_lab10-tx",
              "transfer_bytes": 23475815,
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
        "mvcnet_002_development_analysis": {
          "arm_accuracy_pct": {
            "C": 66.42857142857143,
            "P": 68.25892857142857,
            "S0": 69.48660714285714
          },
          "check_count": 58,
          "compared_pairs": 84,
          "contract_sha256": "4855bd998b1b711a5941af8fbc658734316be4c3bb647f135ca8a4dde3a76a4d",
          "contrasts_pp": {
            "C-S0": {
              "by_person": {
                "0": 1.25,
                "1": -5.9375,
                "10": -6.5625,
                "11": -1.875,
                "12": 1.25,
                "13": 4.0625,
                "2": 1.875,
                "3": -7.8125,
                "4": 0.625,
                "5": -7.1875,
                "6": -10.3125,
                "7": 0.9375,
                "8": -14.0625,
                "9": 0.9375
              },
              "by_seed": {
                "0": -4.196428571428571,
                "4": -1.9196428571428572
              },
              "largest_gain_person": 13,
              "mean": -3.0580357142857144,
              "mean_excluding_largest_gain_person": -3.605769230769231,
              "new_correct": 325,
              "new_wrong": 462
            },
            "P-C": {
              "by_person": {
                "0": -0.625,
                "1": 3.4375,
                "10": 5.0,
                "11": 0.3125,
                "12": -0.625,
                "13": -0.9375,
                "2": -0.9375,
                "3": 2.5,
                "4": 1.5625,
                "5": 5.0,
                "6": 8.125,
                "7": 0.625,
                "8": 2.5,
                "9": -0.3125
              },
              "by_seed": {
                "0": 1.2053571428571428,
                "4": 2.455357142857143
              },
              "largest_gain_person": 6,
              "mean": 1.8303571428571428,
              "mean_excluding_largest_gain_person": 1.3461538461538463,
              "new_correct": 393,
              "new_wrong": 311
            },
            "P-S0": {
              "by_person": {
                "0": 0.625,
                "1": -2.5,
                "10": -1.5625,
                "11": -1.5625,
                "12": 0.625,
                "13": 3.125,
                "2": 0.9375,
                "3": -5.3125,
                "4": 2.1875,
                "5": -2.1875,
                "6": -2.1875,
                "7": 1.5625,
                "8": -11.5625,
                "9": 0.625
              },
              "by_seed": {
                "0": -2.9910714285714284,
                "4": 0.5357142857142857
              },
              "largest_gain_person": 13,
              "mean": -1.2276785714285714,
              "mean_excluding_largest_gain_person": -1.5625,
              "new_correct": 349,
              "new_wrong": 404
            }
          },
          "exact_reference": {
            "arm": "S0",
            "independent_repeat": false,
            "onsite_reference_pairs": 2,
            "onsite_seed_person_zero_based": [
              [
                0,
                1
              ],
              [
                4,
                1
              ]
            ],
            "origin": {
              "contract": "bdde3f89496923b526709c321a4e0495668d284fa1cccb20c46051ed35b49fc0",
              "core_files": {
                "ai4s/programs/mvcnet/development_utility/training_trace.py": "b5078380af55446bcc50a2f826d577b16fea0b58c57ea0587eaaa852fa62cc7c",
                "ai4s/programs/mvcnet/development_utility/worker.py": "1a55760f78d4cf2c628805e70906aa2ebd8fda832a0c0f226a2fc4b0ee32fda6",
                "ai4s/programs/mvcnet/research/ifnet_view_ce_balance_xdataset_20261128/science_worker_repair.py": "7fa2e3edfc7b7a61a8b444c561a6ea12bda4ba219ec468b6a53f9d7505a06c15"
              },
              "decision": "d9639aa8b597eb34d78fde4bc38231fec61624b796debd2459beda2c21519159",
              "manifest": "96c1b25f0b030595ffb03bfa1499989e0a0ced8f10a786b1a139a7079201ba7e",
              "marker": "814000acfb4e1e3e05013219078088598e998d402c95d361cb3c2e18b6cb23b7",
              "old_analyzer": "cbc9eb2fd2819f865d8b1d75edf1ce4a2551864dddcd0afa6ee269e962ceed87",
              "profile": "52ca1df8482db937c9cb825e8f8ce15f39603fb0e7a4addbfdaf01f1dbda6993",
              "receipt": "007bfc44a79dddfe71e0c4dd396fc13de98f68367edb23a690a77a9a529ba11b",
              "round_id": "mvcnet-002-utility-raw-gradient-allocation-v1",
              "run_id": "2026-12-15_mvcnet_raw_gradient_allocation_002_lab10-full-w1",
              "source_manifest": "4717d65ae978e5c39c18914219bb6128d9e4c2ba516ecbeeb23d4a7d463b90e2"
            },
            "policy_sha256": "8718f4f1c5114de5699863d08a0c2fcbc2e20292d75f2eaaf6493293181fdef3",
            "reuse_pairs": 26,
            "schema": "paired-development-reference-v1",
            "uses": [
              "verified_predictions",
              "verified_fit_receipts"
            ]
          },
          "fit_count": 58,
          "fit_seal_sha256": "1fec1c795f4b0722b34d5160af5ae42a52876eea08107780bbbab925026c36e3",
          "fold_metrics": {
            "seed0-outer0": {
              "C": {
                "correct": 80,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 93.33333333333333,
                  "E_1": 6.666666666666667,
                  "T_0": 96.0,
                  "T_1": 4.0
                }
              },
              "P": {
                "correct": 79,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 96.66666666666667,
                  "E_1": 0.0,
                  "T_0": 100.0,
                  "T_1": 0.0
                }
              },
              "S0": {
                "correct": 78,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 96.66666666666667,
                  "E_1": 0.0,
                  "T_0": 98.0,
                  "T_1": 0.0
                }
              }
            },
            "seed0-outer1": {
              "C": {
                "correct": 119,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 83.33333333333333,
                  "E_1": 86.66666666666667,
                  "T_0": 64.0,
                  "T_1": 72.0
                }
              },
              "P": {
                "correct": 127,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 100.0,
                  "E_1": 66.66666666666667,
                  "T_0": 92.0,
                  "T_1": 62.0
                }
              },
              "S0": {
                "correct": 131,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 100.0,
                  "E_1": 63.333333333333336,
                  "T_0": 96.0,
                  "T_1": 68.0
                }
              }
            },
            "seed0-outer10": {
              "C": {
                "correct": 108,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 90.0,
                  "E_1": 30.0,
                  "T_0": 70.0,
                  "T_1": 74.0
                }
              },
              "P": {
                "correct": 113,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 83.33333333333333,
                  "E_1": 46.666666666666664,
                  "T_0": 58.0,
                  "T_1": 90.0
                }
              },
              "S0": {
                "correct": 119,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 100.0,
                  "E_1": 23.333333333333332,
                  "T_0": 92.0,
                  "T_1": 72.0
                }
              }
            },
            "seed0-outer11": {
              "C": {
                "correct": 96,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 53.333333333333336,
                  "E_1": 73.33333333333333,
                  "T_0": 34.0,
                  "T_1": 82.0
                }
              },
              "P": {
                "correct": 94,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 50.0,
                  "E_1": 86.66666666666667,
                  "T_0": 22.0,
                  "T_1": 84.0
                }
              },
              "S0": {
                "correct": 104,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 66.66666666666667,
                  "E_1": 66.66666666666667,
                  "T_0": 46.0,
                  "T_1": 82.0
                }
              }
            },
            "seed0-outer12": {
              "C": {
                "correct": 98,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 56.666666666666664,
                  "E_1": 76.66666666666667,
                  "T_0": 56.0,
                  "T_1": 60.0
                }
              },
              "P": {
                "correct": 93,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 40.0,
                  "E_1": 76.66666666666667,
                  "T_0": 48.0,
                  "T_1": 68.0
                }
              },
              "S0": {
                "correct": 91,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 33.333333333333336,
                  "E_1": 83.33333333333333,
                  "T_0": 50.0,
                  "T_1": 62.0
                }
              }
            },
            "seed0-outer13": {
              "C": {
                "correct": 77,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 93.33333333333333,
                  "E_1": 10.0,
                  "T_0": 84.0,
                  "T_1": 8.0
                }
              },
              "P": {
                "correct": 79,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 80.0,
                  "E_1": 30.0,
                  "T_0": 62.0,
                  "T_1": 30.0
                }
              },
              "S0": {
                "correct": 72,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 90.0,
                  "E_1": 6.666666666666667,
                  "T_0": 70.0,
                  "T_1": 16.0
                }
              }
            },
            "seed0-outer2": {
              "C": {
                "correct": 135,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 76.66666666666667,
                  "E_1": 93.33333333333333,
                  "T_0": 78.0,
                  "T_1": 90.0
                }
              },
              "P": {
                "correct": 136,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 86.66666666666667,
                  "E_1": 93.33333333333333,
                  "T_0": 78.0,
                  "T_1": 86.0
                }
              },
              "S0": {
                "correct": 142,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 83.33333333333333,
                  "E_1": 100.0,
                  "T_0": 88.0,
                  "T_1": 86.0
                }
              }
            },
            "seed0-outer3": {
              "C": {
                "correct": 121,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 53.333333333333336,
                  "E_1": 96.66666666666667,
                  "T_0": 54.0,
                  "T_1": 98.0
                }
              },
              "P": {
                "correct": 130,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 80.0,
                  "E_1": 86.66666666666667,
                  "T_0": 76.0,
                  "T_1": 84.0
                }
              },
              "S0": {
                "correct": 138,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 96.66666666666667,
                  "E_1": 80.0,
                  "T_0": 88.0,
                  "T_1": 82.0
                }
              }
            },
            "seed0-outer4": {
              "C": {
                "correct": 97,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 40.0,
                  "E_1": 86.66666666666667,
                  "T_0": 22.0,
                  "T_1": 96.0
                }
              },
              "P": {
                "correct": 106,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 70.0,
                  "E_1": 56.666666666666664,
                  "T_0": 48.0,
                  "T_1": 88.0
                }
              },
              "S0": {
                "correct": 102,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 53.333333333333336,
                  "E_1": 90.0,
                  "T_0": 22.0,
                  "T_1": 96.0
                }
              }
            },
            "seed0-outer5": {
              "C": {
                "correct": 113,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 53.333333333333336,
                  "E_1": 93.33333333333333,
                  "T_0": 48.0,
                  "T_1": 90.0
                }
              },
              "P": {
                "correct": 120,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 93.33333333333333,
                  "E_1": 76.66666666666667,
                  "T_0": 60.0,
                  "T_1": 78.0
                }
              },
              "S0": {
                "correct": 124,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 96.66666666666667,
                  "E_1": 70.0,
                  "T_0": 76.0,
                  "T_1": 72.0
                }
              }
            },
            "seed0-outer6": {
              "C": {
                "correct": 136,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 86.66666666666667,
                  "E_1": 100.0,
                  "T_0": 60.0,
                  "T_1": 100.0
                }
              },
              "P": {
                "correct": 140,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 86.66666666666667,
                  "E_1": 100.0,
                  "T_0": 74.0,
                  "T_1": 94.0
                }
              },
              "S0": {
                "correct": 147,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 96.66666666666667,
                  "E_1": 96.66666666666667,
                  "T_0": 78.0,
                  "T_1": 100.0
                }
              }
            },
            "seed0-outer7": {
              "C": {
                "correct": 92,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 80.0,
                  "E_1": 56.666666666666664,
                  "T_0": 2.0,
                  "T_1": 100.0
                }
              },
              "P": {
                "correct": 90,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 100.0,
                  "E_1": 23.333333333333332,
                  "T_0": 6.0,
                  "T_1": 100.0
                }
              },
              "S0": {
                "correct": 87,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 96.66666666666667,
                  "E_1": 26.666666666666668,
                  "T_0": 0.0,
                  "T_1": 100.0
                }
              }
            },
            "seed0-outer8": {
              "C": {
                "correct": 107,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 10.0,
                  "E_1": 100.0,
                  "T_0": 52.0,
                  "T_1": 96.0
                }
              },
              "P": {
                "correct": 102,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 6.666666666666667,
                  "E_1": 100.0,
                  "T_0": 44.0,
                  "T_1": 96.0
                }
              },
              "S0": {
                "correct": 139,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 53.333333333333336,
                  "E_1": 100.0,
                  "T_0": 92.0,
                  "T_1": 94.0
                }
              }
            },
            "seed0-outer9": {
              "C": {
                "correct": 99,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 66.66666666666667,
                  "E_1": 33.333333333333336,
                  "T_0": 96.0,
                  "T_1": 42.0
                }
              },
              "P": {
                "correct": 96,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 100.0,
                  "E_1": 6.666666666666667,
                  "T_0": 76.0,
                  "T_1": 52.0
                }
              },
              "S0": {
                "correct": 98,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 76.66666666666667,
                  "E_1": 23.333333333333332,
                  "T_0": 88.0,
                  "T_1": 48.0
                }
              }
            },
            "seed4-outer0": {
              "C": {
                "correct": 81,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 96.66666666666667,
                  "E_1": 6.666666666666667,
                  "T_0": 98.0,
                  "T_1": 2.0
                }
              },
              "P": {
                "correct": 80,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 96.66666666666667,
                  "E_1": 3.3333333333333335,
                  "T_0": 100.0,
                  "T_1": 0.0
                }
              },
              "S0": {
                "correct": 79,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 96.66666666666667,
                  "E_1": 0.0,
                  "T_0": 100.0,
                  "T_1": 0.0
                }
              }
            },
            "seed4-outer1": {
              "C": {
                "correct": 125,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 90.0,
                  "E_1": 80.0,
                  "T_0": 74.0,
                  "T_1": 74.0
                }
              },
              "P": {
                "correct": 128,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 93.33333333333333,
                  "E_1": 76.66666666666667,
                  "T_0": 92.0,
                  "T_1": 62.0
                }
              },
              "S0": {
                "correct": 132,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 96.66666666666667,
                  "E_1": 70.0,
                  "T_0": 96.0,
                  "T_1": 68.0
                }
              }
            },
            "seed4-outer10": {
              "C": {
                "correct": 101,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 96.66666666666667,
                  "E_1": 10.0,
                  "T_0": 68.0,
                  "T_1": 70.0
                }
              },
              "P": {
                "correct": 112,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 90.0,
                  "E_1": 30.0,
                  "T_0": 72.0,
                  "T_1": 80.0
                }
              },
              "S0": {
                "correct": 111,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 100.0,
                  "E_1": 16.666666666666668,
                  "T_0": 92.0,
                  "T_1": 60.0
                }
              }
            },
            "seed4-outer11": {
              "C": {
                "correct": 96,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 53.333333333333336,
                  "E_1": 80.0,
                  "T_0": 36.0,
                  "T_1": 76.0
                }
              },
              "P": {
                "correct": 99,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 83.33333333333333,
                  "E_1": 63.333333333333336,
                  "T_0": 52.0,
                  "T_1": 58.0
                }
              },
              "S0": {
                "correct": 94,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 26.666666666666668,
                  "E_1": 86.66666666666667,
                  "T_0": 28.0,
                  "T_1": 92.0
                }
              }
            },
            "seed4-outer12": {
              "C": {
                "correct": 91,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 46.666666666666664,
                  "E_1": 63.333333333333336,
                  "T_0": 60.0,
                  "T_1": 56.0
                }
              },
              "P": {
                "correct": 94,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 36.666666666666664,
                  "E_1": 80.0,
                  "T_0": 46.0,
                  "T_1": 72.0
                }
              },
              "S0": {
                "correct": 94,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 33.333333333333336,
                  "E_1": 76.66666666666667,
                  "T_0": 56.0,
                  "T_1": 66.0
                }
              }
            },
            "seed4-outer13": {
              "C": {
                "correct": 82,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 86.66666666666667,
                  "E_1": 16.666666666666668,
                  "T_0": 72.0,
                  "T_1": 30.0
                }
              },
              "P": {
                "correct": 77,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 93.33333333333333,
                  "E_1": 10.0,
                  "T_0": 82.0,
                  "T_1": 10.0
                }
              },
              "S0": {
                "correct": 74,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 100.0,
                  "E_1": 3.3333333333333335,
                  "T_0": 80.0,
                  "T_1": 6.0
                }
              }
            },
            "seed4-outer2": {
              "C": {
                "correct": 146,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 96.66666666666667,
                  "E_1": 86.66666666666667,
                  "T_0": 96.0,
                  "T_1": 86.0
                }
              },
              "P": {
                "correct": 142,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 90.0,
                  "E_1": 96.66666666666667,
                  "T_0": 84.0,
                  "T_1": 88.0
                }
              },
              "S0": {
                "correct": 133,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 73.33333333333333,
                  "E_1": 96.66666666666667,
                  "T_0": 70.0,
                  "T_1": 94.0
                }
              }
            },
            "seed4-outer3": {
              "C": {
                "correct": 137,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 80.0,
                  "E_1": 96.66666666666667,
                  "T_0": 74.0,
                  "T_1": 94.0
                }
              },
              "P": {
                "correct": 136,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 90.0,
                  "E_1": 80.0,
                  "T_0": 76.0,
                  "T_1": 94.0
                }
              },
              "S0": {
                "correct": 145,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 96.66666666666667,
                  "E_1": 96.66666666666667,
                  "T_0": 86.0,
                  "T_1": 88.0
                }
              }
            },
            "seed4-outer4": {
              "C": {
                "correct": 111,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 63.333333333333336,
                  "E_1": 76.66666666666667,
                  "T_0": 52.0,
                  "T_1": 86.0
                }
              },
              "P": {
                "correct": 107,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 50.0,
                  "E_1": 83.33333333333333,
                  "T_0": 42.0,
                  "T_1": 92.0
                }
              },
              "S0": {
                "correct": 104,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 63.333333333333336,
                  "E_1": 80.0,
                  "T_0": 26.0,
                  "T_1": 96.0
                }
              }
            },
            "seed4-outer5": {
              "C": {
                "correct": 111,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 80.0,
                  "E_1": 73.33333333333333,
                  "T_0": 42.0,
                  "T_1": 88.0
                }
              },
              "P": {
                "correct": 120,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 70.0,
                  "E_1": 90.0,
                  "T_0": 54.0,
                  "T_1": 90.0
                }
              },
              "S0": {
                "correct": 123,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 93.33333333333333,
                  "E_1": 73.33333333333333,
                  "T_0": 70.0,
                  "T_1": 76.0
                }
              }
            },
            "seed4-outer6": {
              "C": {
                "correct": 121,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 56.666666666666664,
                  "E_1": 100.0,
                  "T_0": 48.0,
                  "T_1": 100.0
                }
              },
              "P": {
                "correct": 143,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 90.0,
                  "E_1": 100.0,
                  "T_0": 74.0,
                  "T_1": 98.0
                }
              },
              "S0": {
                "correct": 143,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 90.0,
                  "E_1": 100.0,
                  "T_0": 78.0,
                  "T_1": 94.0
                }
              }
            },
            "seed4-outer7": {
              "C": {
                "correct": 90,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 86.66666666666667,
                  "E_1": 33.333333333333336,
                  "T_0": 14.0,
                  "T_1": 94.0
                }
              },
              "P": {
                "correct": 94,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 73.33333333333333,
                  "E_1": 66.66666666666667,
                  "T_0": 12.0,
                  "T_1": 92.0
                }
              },
              "S0": {
                "correct": 92,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 83.33333333333333,
                  "E_1": 53.333333333333336,
                  "T_0": 2.0,
                  "T_1": 100.0
                }
              }
            },
            "seed4-outer8": {
              "C": {
                "correct": 106,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 10.0,
                  "E_1": 100.0,
                  "T_0": 52.0,
                  "T_1": 94.0
                }
              },
              "P": {
                "correct": 119,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 23.333333333333332,
                  "E_1": 100.0,
                  "T_0": 68.0,
                  "T_1": 96.0
                }
              },
              "S0": {
                "correct": 119,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 20.0,
                  "E_1": 100.0,
                  "T_0": 72.0,
                  "T_1": 94.0
                }
              }
            },
            "seed4-outer9": {
              "C": {
                "correct": 100,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 100.0,
                  "E_1": 3.3333333333333335,
                  "T_0": 86.0,
                  "T_1": 52.0
                }
              },
              "P": {
                "correct": 102,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 96.66666666666667,
                  "E_1": 6.666666666666667,
                  "T_0": 80.0,
                  "T_1": 62.0
                }
              },
              "S0": {
                "correct": 98,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 100.0,
                  "E_1": 0.0,
                  "T_0": 98.0,
                  "T_1": 38.0
                }
              }
            }
          },
          "gates": {
            "P_C_accuracy": true,
            "P_C_each_seed_positive": true,
            "P_S0_accuracy": false,
            "P_S0_each_seed_positive": false,
            "P_S0_individual_harm": false
          },
          "intake_proof": {
            "analysis_receipt_sha256": "0f662fa5009ab1f75f5ef8f3396e5ca671544bed2972fa75e51cd1440f0d0a6f",
            "artifact_manifest_sha256": "38cebf45ea254dfcada2cc16bd68461132880ecd7f66ed4b66aea4f4ddb59bed",
            "contract_sha256": "4855bd998b1b711a5941af8fbc658734316be4c3bb647f135ca8a4dde3a76a4d",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-17_mvcnet_remote_interval_002_r1_lab10-full-w1",
            "transaction_id": "2026-12-17_mvcnet_remote_interval_002_r1_lab10-tx",
            "transfer_bytes": 15458083,
            "verified": true
          },
          "metadata_sha256": "85931e8cc69f2d4864372fd051c89e552dfbfe755cda69b3c7386a467b8b9d1d",
          "onsite_verified_outer": 1,
          "outcome": "NO_SIGNAL",
          "people_harmed_at_least_10pp": [
            8
          ],
          "people_harmed_at_least_5pp": [
            3,
            8
          ],
          "purpose": "mechanism",
          "reused_fit_ids": [
            "fit-S0-BNCI2014002-seed0-outer0",
            "fit-S0-BNCI2014002-seed0-outer2",
            "fit-S0-BNCI2014002-seed0-outer3",
            "fit-S0-BNCI2014002-seed0-outer4",
            "fit-S0-BNCI2014002-seed0-outer5",
            "fit-S0-BNCI2014002-seed0-outer6",
            "fit-S0-BNCI2014002-seed0-outer7",
            "fit-S0-BNCI2014002-seed0-outer8",
            "fit-S0-BNCI2014002-seed0-outer9",
            "fit-S0-BNCI2014002-seed0-outer10",
            "fit-S0-BNCI2014002-seed0-outer11",
            "fit-S0-BNCI2014002-seed0-outer12",
            "fit-S0-BNCI2014002-seed0-outer13",
            "fit-S0-BNCI2014002-seed4-outer0",
            "fit-S0-BNCI2014002-seed4-outer2",
            "fit-S0-BNCI2014002-seed4-outer3",
            "fit-S0-BNCI2014002-seed4-outer4",
            "fit-S0-BNCI2014002-seed4-outer5",
            "fit-S0-BNCI2014002-seed4-outer6",
            "fit-S0-BNCI2014002-seed4-outer7",
            "fit-S0-BNCI2014002-seed4-outer8",
            "fit-S0-BNCI2014002-seed4-outer9",
            "fit-S0-BNCI2014002-seed4-outer10",
            "fit-S0-BNCI2014002-seed4-outer11",
            "fit-S0-BNCI2014002-seed4-outer12",
            "fit-S0-BNCI2014002-seed4-outer13"
          ],
          "round_id": "mvcnet-002-utility-remote-interval-v1-r1",
          "run_id": "2026-12-17_mvcnet_remote_interval_002_r1_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "S0",
              "origin": "shared",
              "outer": 2,
              "primary_acc_ties": 2,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 46,
              "seed": 4,
              "source_only_shadow_epoch": 56,
              "task_id": "fit-S0-BNCI2014002-seed4-outer2"
            }
          ],
          "split_indices_sha256": "f3048ebf5ab55093802acb2e007d53c13cdacfc55e1c21468460597c010a2353",
          "transaction_id": "2026-12-17_mvcnet_remote_interval_002_r1_lab10-tx"
        },
        "next_training_authorized": false,
        "prediction_review_status": "NO_EXACT_ALERT",
        "reason": "FROZEN_GATES_NOT_PASSED",
        "round_id": "mvcnet-002-utility-remote-interval-v1-r1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-002-utility-remote-interval-v1-r1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-002-utility-remote-interval-v1-r1",
      "round_id": "mvcnet-002-utility-remote-interval-v1-r1",
      "run": {
        "bundle_id": "2026-12-17_mvcnet_remote_interval_002_r1_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 26.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 119,
        "recorded_at": "2026-12-17T08:16:43.464594+00:00",
        "round_id": "mvcnet-002-utility-remote-interval-v1-r1",
        "run_prefix": "2026-12-17_mvcnet_remote_interval_002_r1_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-17T08:22:17.060565+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-17_mvcnet_remote_interval_002_r1_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-17T08:22:39.624809+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-17_mvcnet_remote_interval_002_r1_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-17T08:23:24.544638+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-17_mvcnet_remote_interval_002_r1_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "4855bd998b1b711a5941af8fbc658734316be4c3bb647f135ca8a4dde3a76a4d",
                "execution_seconds": 31.02832317352295,
                "queue_seconds": 11.026623249053955,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-17_mvcnet_remote_interval_002_r1_lab10-full-w1",
                "transaction_id": "2026-12-17_mvcnet_remote_interval_002_r1_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 42.054946422576904
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-17T08:26:08.160633+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-17_mvcnet_remote_interval_002_r1_lab10-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "4855bd998b1b711a5941af8fbc658734316be4c3bb647f135ca8a4dde3a76a4d",
                "execution_seconds": 115.48089981079102,
                "queue_seconds": 33.68645095825195,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-17_mvcnet_remote_interval_002_r1_lab10-full-w1",
                "transaction_id": "2026-12-17_mvcnet_remote_interval_002_r1_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 149.16735076904297
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-17T13:13:07.886546+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-17_mvcnet_remote_interval_002_r1_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "4855bd998b1b711a5941af8fbc658734316be4c3bb647f135ca8a4dde3a76a4d",
                "execution_seconds": 6647.318875074387,
                "queue_seconds": 10775.779076099396,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-17_mvcnet_remote_interval_002_r1_lab10-full-w1",
                "transaction_id": "2026-12-17_mvcnet_remote_interval_002_r1_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 17423.097951173782
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-18T03:08:08.116206+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-17_mvcnet_remote_interval_002_r1_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "4855bd998b1b711a5941af8fbc658734316be4c3bb647f135ca8a4dde3a76a4d",
                "execution_seconds": 37158.64933013916,
                "queue_seconds": 30366.074067115784,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-17_mvcnet_remote_interval_002_r1_lab10-full-w1",
                "transaction_id": "2026-12-17_mvcnet_remote_interval_002_r1_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 67524.72339725494
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-18T05:30:09.659128+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-17_mvcnet_remote_interval_002_r1_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "4855bd998b1b711a5941af8fbc658734316be4c3bb647f135ca8a4dde3a76a4d",
                "execution_seconds": 38618.96495985985,
                "queue_seconds": 37427.57431268692,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-17_mvcnet_remote_interval_002_r1_lab10-full-w1",
                "transaction_id": "2026-12-17_mvcnet_remote_interval_002_r1_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 76046.53927254677
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-18T08:26:00.276267+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-17_mvcnet_remote_interval_002_r1_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "4855bd998b1b711a5941af8fbc658734316be4c3bb647f135ca8a4dde3a76a4d",
                "execution_seconds": 40362.39771771431,
                "queue_seconds": 37427.57431268692,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-17_mvcnet_remote_interval_002_r1_lab10-full-w1",
                "transaction_id": "2026-12-17_mvcnet_remote_interval_002_r1_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 77789.97203040123
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-18T08:32:44.793238+00:00",
            "result": {
              "analysis_receipt_sha256": "0f662fa5009ab1f75f5ef8f3396e5ca671544bed2972fa75e51cd1440f0d0a6f",
              "artifact_manifest_sha256": "38cebf45ea254dfcada2cc16bd68461132880ecd7f66ed4b66aea4f4ddb59bed",
              "contract_sha256": "4855bd998b1b711a5941af8fbc658734316be4c3bb647f135ca8a4dde3a76a4d",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-17_mvcnet_remote_interval_002_r1_lab10-full-w1",
              "transaction_id": "2026-12-17_mvcnet_remote_interval_002_r1_lab10-tx",
              "transfer_bytes": 15458083,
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
        "mvcnet_002_development_analysis": {
          "arm_accuracy_pct": {
            "C": 64.77678571428571,
            "P": 63.72767857142857,
            "S0": 69.48660714285714
          },
          "check_count": 58,
          "compared_pairs": 84,
          "contract_sha256": "412f33421a4605961c99bedf85b913464586331353345a75d0a44cea94b2de33",
          "contrasts_pp": {
            "C-S0": {
              "by_person": {
                "0": 6.5625,
                "1": -12.1875,
                "10": 2.5,
                "11": -4.6875,
                "12": 0.3125,
                "13": 6.25,
                "2": -23.75,
                "3": -16.5625,
                "4": 0.3125,
                "5": -16.25,
                "6": -12.8125,
                "7": -2.5,
                "8": 3.125,
                "9": 3.75
              },
              "by_seed": {
                "0": -6.428571428571429,
                "4": -2.9910714285714284
              },
              "largest_gain_person": 0,
              "mean": -4.709821428571429,
              "mean_excluding_largest_gain_person": -5.576923076923077,
              "new_correct": 456,
              "new_wrong": 667
            },
            "P-C": {
              "by_person": {
                "0": -1.875,
                "1": -0.9375,
                "10": -0.625,
                "11": -1.5625,
                "12": -0.3125,
                "13": -0.3125,
                "2": 2.1875,
                "3": -4.375,
                "4": -2.8125,
                "5": -1.25,
                "6": -1.25,
                "7": 3.75,
                "8": -3.4375,
                "9": -1.875
              },
              "by_seed": {
                "0": -1.25,
                "4": -0.8482142857142857
              },
              "largest_gain_person": 7,
              "mean": -1.0491071428571428,
              "mean_excluding_largest_gain_person": -1.4182692307692308,
              "new_correct": 325,
              "new_wrong": 372
            },
            "P-S0": {
              "by_person": {
                "0": 4.6875,
                "1": -13.125,
                "10": 1.875,
                "11": -6.25,
                "12": 0.0,
                "13": 5.9375,
                "2": -21.5625,
                "3": -20.9375,
                "4": -2.5,
                "5": -17.5,
                "6": -14.0625,
                "7": 1.25,
                "8": -0.3125,
                "9": 1.875
              },
              "by_seed": {
                "0": -7.678571428571429,
                "4": -3.8392857142857144
              },
              "largest_gain_person": 13,
              "mean": -5.758928571428571,
              "mean_excluding_largest_gain_person": -6.658653846153846,
              "new_correct": 466,
              "new_wrong": 724
            }
          },
          "exact_reference": {
            "arm": "S0",
            "independent_repeat": false,
            "onsite_reference_pairs": 2,
            "onsite_seed_person_zero_based": [
              [
                0,
                1
              ],
              [
                4,
                1
              ]
            ],
            "origin": {
              "contract": "bdde3f89496923b526709c321a4e0495668d284fa1cccb20c46051ed35b49fc0",
              "core_files": {
                "ai4s/programs/mvcnet/development_utility/training_trace.py": "b5078380af55446bcc50a2f826d577b16fea0b58c57ea0587eaaa852fa62cc7c",
                "ai4s/programs/mvcnet/development_utility/worker.py": "1a55760f78d4cf2c628805e70906aa2ebd8fda832a0c0f226a2fc4b0ee32fda6",
                "ai4s/programs/mvcnet/research/ifnet_view_ce_balance_xdataset_20261128/science_worker_repair.py": "7fa2e3edfc7b7a61a8b444c561a6ea12bda4ba219ec468b6a53f9d7505a06c15"
              },
              "decision": "d9639aa8b597eb34d78fde4bc38231fec61624b796debd2459beda2c21519159",
              "manifest": "96c1b25f0b030595ffb03bfa1499989e0a0ced8f10a786b1a139a7079201ba7e",
              "marker": "814000acfb4e1e3e05013219078088598e998d402c95d361cb3c2e18b6cb23b7",
              "old_analyzer": "cbc9eb2fd2819f865d8b1d75edf1ce4a2551864dddcd0afa6ee269e962ceed87",
              "profile": "52ca1df8482db937c9cb825e8f8ce15f39603fb0e7a4addbfdaf01f1dbda6993",
              "receipt": "007bfc44a79dddfe71e0c4dd396fc13de98f68367edb23a690a77a9a529ba11b",
              "round_id": "mvcnet-002-utility-raw-gradient-allocation-v1",
              "run_id": "2026-12-15_mvcnet_raw_gradient_allocation_002_lab10-full-w1",
              "source_manifest": "4717d65ae978e5c39c18914219bb6128d9e4c2ba516ecbeeb23d4a7d463b90e2"
            },
            "policy_sha256": "8718f4f1c5114de5699863d08a0c2fcbc2e20292d75f2eaaf6493293181fdef3",
            "reuse_pairs": 26,
            "schema": "paired-development-reference-v1",
            "uses": [
              "verified_predictions",
              "verified_fit_receipts"
            ]
          },
          "fit_count": 58,
          "fit_seal_sha256": "5b161e0f648f7b9b4700ecea256c6fbce83e1793c76c1f16a0a1898558e28aa7",
          "fold_metrics": {
            "seed0-outer0": {
              "C": {
                "correct": 92,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 90.0,
                  "E_1": 23.333333333333332,
                  "T_0": 80.0,
                  "T_1": 36.0
                }
              },
              "P": {
                "correct": 87,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 83.33333333333333,
                  "E_1": 23.333333333333332,
                  "T_0": 72.0,
                  "T_1": 38.0
                }
              },
              "S0": {
                "correct": 78,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 96.66666666666667,
                  "E_1": 0.0,
                  "T_0": 98.0,
                  "T_1": 0.0
                }
              }
            },
            "seed0-outer1": {
              "C": {
                "correct": 108,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 80.0,
                  "E_1": 63.333333333333336,
                  "T_0": 60.0,
                  "T_1": 70.0
                }
              },
              "P": {
                "correct": 105,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 66.66666666666667,
                  "E_1": 60.0,
                  "T_0": 68.0,
                  "T_1": 66.0
                }
              },
              "S0": {
                "correct": 131,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 100.0,
                  "E_1": 63.333333333333336,
                  "T_0": 96.0,
                  "T_1": 68.0
                }
              }
            },
            "seed0-outer10": {
              "C": {
                "correct": 120,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 93.33333333333333,
                  "E_1": 50.0,
                  "T_0": 86.0,
                  "T_1": 68.0
                }
              },
              "P": {
                "correct": 118,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 90.0,
                  "E_1": 40.0,
                  "T_0": 90.0,
                  "T_1": 68.0
                }
              },
              "S0": {
                "correct": 119,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 100.0,
                  "E_1": 23.333333333333332,
                  "T_0": 92.0,
                  "T_1": 72.0
                }
              }
            },
            "seed0-outer11": {
              "C": {
                "correct": 92,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 90.0,
                  "E_1": 40.0,
                  "T_0": 52.0,
                  "T_1": 54.0
                }
              },
              "P": {
                "correct": 90,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 86.66666666666667,
                  "E_1": 40.0,
                  "T_0": 58.0,
                  "T_1": 46.0
                }
              },
              "S0": {
                "correct": 104,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 66.66666666666667,
                  "E_1": 66.66666666666667,
                  "T_0": 46.0,
                  "T_1": 82.0
                }
              }
            },
            "seed0-outer12": {
              "C": {
                "correct": 95,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 43.333333333333336,
                  "E_1": 83.33333333333333,
                  "T_0": 46.0,
                  "T_1": 68.0
                }
              },
              "P": {
                "correct": 90,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 43.333333333333336,
                  "E_1": 73.33333333333333,
                  "T_0": 48.0,
                  "T_1": 62.0
                }
              },
              "S0": {
                "correct": 91,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 33.333333333333336,
                  "E_1": 83.33333333333333,
                  "T_0": 50.0,
                  "T_1": 62.0
                }
              }
            },
            "seed0-outer13": {
              "C": {
                "correct": 88,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 86.66666666666667,
                  "E_1": 23.333333333333332,
                  "T_0": 78.0,
                  "T_1": 32.0
                }
              },
              "P": {
                "correct": 85,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 80.0,
                  "E_1": 20.0,
                  "T_0": 78.0,
                  "T_1": 32.0
                }
              },
              "S0": {
                "correct": 72,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 90.0,
                  "E_1": 6.666666666666667,
                  "T_0": 70.0,
                  "T_1": 16.0
                }
              }
            },
            "seed0-outer2": {
              "C": {
                "correct": 89,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 33.333333333333336,
                  "E_1": 73.33333333333333,
                  "T_0": 32.0,
                  "T_1": 82.0
                }
              },
              "P": {
                "correct": 97,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 76.66666666666667,
                  "E_1": 56.666666666666664,
                  "T_0": 50.0,
                  "T_1": 64.0
                }
              },
              "S0": {
                "correct": 142,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 83.33333333333333,
                  "E_1": 100.0,
                  "T_0": 88.0,
                  "T_1": 86.0
                }
              }
            },
            "seed0-outer3": {
              "C": {
                "correct": 116,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 63.333333333333336,
                  "E_1": 90.0,
                  "T_0": 44.0,
                  "T_1": 96.0
                }
              },
              "P": {
                "correct": 103,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 50.0,
                  "E_1": 70.0,
                  "T_0": 56.0,
                  "T_1": 78.0
                }
              },
              "S0": {
                "correct": 138,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 96.66666666666667,
                  "E_1": 80.0,
                  "T_0": 88.0,
                  "T_1": 82.0
                }
              }
            },
            "seed0-outer4": {
              "C": {
                "correct": 100,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 53.333333333333336,
                  "E_1": 76.66666666666667,
                  "T_0": 38.0,
                  "T_1": 84.0
                }
              },
              "P": {
                "correct": 96,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 53.333333333333336,
                  "E_1": 63.333333333333336,
                  "T_0": 42.0,
                  "T_1": 80.0
                }
              },
              "S0": {
                "correct": 102,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 53.333333333333336,
                  "E_1": 90.0,
                  "T_0": 22.0,
                  "T_1": 96.0
                }
              }
            },
            "seed0-outer5": {
              "C": {
                "correct": 92,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 70.0,
                  "E_1": 46.666666666666664,
                  "T_0": 78.0,
                  "T_1": 36.0
                }
              },
              "P": {
                "correct": 92,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 80.0,
                  "E_1": 43.333333333333336,
                  "T_0": 80.0,
                  "T_1": 30.0
                }
              },
              "S0": {
                "correct": 124,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 96.66666666666667,
                  "E_1": 70.0,
                  "T_0": 76.0,
                  "T_1": 72.0
                }
              }
            },
            "seed0-outer6": {
              "C": {
                "correct": 114,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 73.33333333333333,
                  "E_1": 83.33333333333333,
                  "T_0": 54.0,
                  "T_1": 80.0
                }
              },
              "P": {
                "correct": 107,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 63.333333333333336,
                  "E_1": 73.33333333333333,
                  "T_0": 64.0,
                  "T_1": 68.0
                }
              },
              "S0": {
                "correct": 147,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 96.66666666666667,
                  "E_1": 96.66666666666667,
                  "T_0": 78.0,
                  "T_1": 100.0
                }
              }
            },
            "seed0-outer7": {
              "C": {
                "correct": 87,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 73.33333333333333,
                  "E_1": 40.0,
                  "T_0": 14.0,
                  "T_1": 92.0
                }
              },
              "P": {
                "correct": 90,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 83.33333333333333,
                  "E_1": 36.666666666666664,
                  "T_0": 22.0,
                  "T_1": 86.0
                }
              },
              "S0": {
                "correct": 87,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 96.66666666666667,
                  "E_1": 26.666666666666668,
                  "T_0": 0.0,
                  "T_1": 100.0
                }
              }
            },
            "seed0-outer8": {
              "C": {
                "correct": 130,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 53.333333333333336,
                  "E_1": 100.0,
                  "T_0": 74.0,
                  "T_1": 94.0
                }
              },
              "P": {
                "correct": 138,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 63.333333333333336,
                  "E_1": 100.0,
                  "T_0": 84.0,
                  "T_1": 94.0
                }
              },
              "S0": {
                "correct": 139,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 53.333333333333336,
                  "E_1": 100.0,
                  "T_0": 92.0,
                  "T_1": 94.0
                }
              }
            },
            "seed0-outer9": {
              "C": {
                "correct": 105,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 100.0,
                  "E_1": 16.666666666666668,
                  "T_0": 86.0,
                  "T_1": 54.0
                }
              },
              "P": {
                "correct": 102,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 100.0,
                  "E_1": 0.0,
                  "T_0": 88.0,
                  "T_1": 56.0
                }
              },
              "S0": {
                "correct": 98,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 76.66666666666667,
                  "E_1": 23.333333333333332,
                  "T_0": 88.0,
                  "T_1": 48.0
                }
              }
            },
            "seed4-outer0": {
              "C": {
                "correct": 86,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 76.66666666666667,
                  "E_1": 13.333333333333334,
                  "T_0": 80.0,
                  "T_1": 38.0
                }
              },
              "P": {
                "correct": 85,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 93.33333333333333,
                  "E_1": 13.333333333333334,
                  "T_0": 82.0,
                  "T_1": 24.0
                }
              },
              "S0": {
                "correct": 79,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 96.66666666666667,
                  "E_1": 0.0,
                  "T_0": 100.0,
                  "T_1": 0.0
                }
              }
            },
            "seed4-outer1": {
              "C": {
                "correct": 116,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 96.66666666666667,
                  "E_1": 50.0,
                  "T_0": 80.0,
                  "T_1": 64.0
                }
              },
              "P": {
                "correct": 116,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 93.33333333333333,
                  "E_1": 53.333333333333336,
                  "T_0": 78.0,
                  "T_1": 66.0
                }
              },
              "S0": {
                "correct": 132,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 96.66666666666667,
                  "E_1": 70.0,
                  "T_0": 96.0,
                  "T_1": 68.0
                }
              }
            },
            "seed4-outer10": {
              "C": {
                "correct": 118,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 90.0,
                  "E_1": 60.0,
                  "T_0": 82.0,
                  "T_1": 64.0
                }
              },
              "P": {
                "correct": 118,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 83.33333333333333,
                  "E_1": 63.333333333333336,
                  "T_0": 84.0,
                  "T_1": 64.0
                }
              },
              "S0": {
                "correct": 111,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 100.0,
                  "E_1": 16.666666666666668,
                  "T_0": 92.0,
                  "T_1": 60.0
                }
              }
            },
            "seed4-outer11": {
              "C": {
                "correct": 91,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 86.66666666666667,
                  "E_1": 36.666666666666664,
                  "T_0": 72.0,
                  "T_1": 36.0
                }
              },
              "P": {
                "correct": 88,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 83.33333333333333,
                  "E_1": 36.666666666666664,
                  "T_0": 76.0,
                  "T_1": 28.0
                }
              },
              "S0": {
                "correct": 94,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 26.666666666666668,
                  "E_1": 86.66666666666667,
                  "T_0": 28.0,
                  "T_1": 92.0
                }
              }
            },
            "seed4-outer12": {
              "C": {
                "correct": 91,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 43.333333333333336,
                  "E_1": 76.66666666666667,
                  "T_0": 48.0,
                  "T_1": 62.0
                }
              },
              "P": {
                "correct": 95,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 43.333333333333336,
                  "E_1": 63.333333333333336,
                  "T_0": 58.0,
                  "T_1": 68.0
                }
              },
              "S0": {
                "correct": 94,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 33.333333333333336,
                  "E_1": 76.66666666666667,
                  "T_0": 56.0,
                  "T_1": 66.0
                }
              }
            },
            "seed4-outer13": {
              "C": {
                "correct": 78,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 80.0,
                  "E_1": 13.333333333333334,
                  "T_0": 90.0,
                  "T_1": 10.0
                }
              },
              "P": {
                "correct": 80,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 70.0,
                  "E_1": 30.0,
                  "T_0": 74.0,
                  "T_1": 26.0
                }
              },
              "S0": {
                "correct": 74,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 100.0,
                  "E_1": 3.3333333333333335,
                  "T_0": 80.0,
                  "T_1": 6.0
                }
              }
            },
            "seed4-outer2": {
              "C": {
                "correct": 110,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 53.333333333333336,
                  "E_1": 83.33333333333333,
                  "T_0": 56.0,
                  "T_1": 82.0
                }
              },
              "P": {
                "correct": 109,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 70.0,
                  "E_1": 66.66666666666667,
                  "T_0": 56.0,
                  "T_1": 80.0
                }
              },
              "S0": {
                "correct": 133,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 73.33333333333333,
                  "E_1": 96.66666666666667,
                  "T_0": 70.0,
                  "T_1": 94.0
                }
              }
            },
            "seed4-outer3": {
              "C": {
                "correct": 114,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 43.333333333333336,
                  "E_1": 90.0,
                  "T_0": 48.0,
                  "T_1": 100.0
                }
              },
              "P": {
                "correct": 113,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 53.333333333333336,
                  "E_1": 83.33333333333333,
                  "T_0": 50.0,
                  "T_1": 94.0
                }
              },
              "S0": {
                "correct": 145,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 96.66666666666667,
                  "E_1": 96.66666666666667,
                  "T_0": 86.0,
                  "T_1": 88.0
                }
              }
            },
            "seed4-outer4": {
              "C": {
                "correct": 107,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 70.0,
                  "E_1": 66.66666666666667,
                  "T_0": 42.0,
                  "T_1": 90.0
                }
              },
              "P": {
                "correct": 102,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 60.0,
                  "E_1": 66.66666666666667,
                  "T_0": 34.0,
                  "T_1": 94.0
                }
              },
              "S0": {
                "correct": 104,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 63.333333333333336,
                  "E_1": 80.0,
                  "T_0": 26.0,
                  "T_1": 96.0
                }
              }
            },
            "seed4-outer5": {
              "C": {
                "correct": 103,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 66.66666666666667,
                  "E_1": 66.66666666666667,
                  "T_0": 70.0,
                  "T_1": 56.0
                }
              },
              "P": {
                "correct": 99,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 80.0,
                  "E_1": 63.333333333333336,
                  "T_0": 76.0,
                  "T_1": 36.0
                }
              },
              "S0": {
                "correct": 123,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 93.33333333333333,
                  "E_1": 73.33333333333333,
                  "T_0": 70.0,
                  "T_1": 76.0
                }
              }
            },
            "seed4-outer6": {
              "C": {
                "correct": 135,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 76.66666666666667,
                  "E_1": 96.66666666666667,
                  "T_0": 78.0,
                  "T_1": 88.0
                }
              },
              "P": {
                "correct": 138,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 100.0,
                  "E_1": 86.66666666666667,
                  "T_0": 92.0,
                  "T_1": 72.0
                }
              },
              "S0": {
                "correct": 143,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 90.0,
                  "E_1": 100.0,
                  "T_0": 78.0,
                  "T_1": 94.0
                }
              }
            },
            "seed4-outer7": {
              "C": {
                "correct": 84,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 66.66666666666667,
                  "E_1": 40.0,
                  "T_0": 18.0,
                  "T_1": 86.0
                }
              },
              "P": {
                "correct": 93,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 83.33333333333333,
                  "E_1": 36.666666666666664,
                  "T_0": 24.0,
                  "T_1": 90.0
                }
              },
              "S0": {
                "correct": 92,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 83.33333333333333,
                  "E_1": 53.333333333333336,
                  "T_0": 2.0,
                  "T_1": 100.0
                }
              }
            },
            "seed4-outer8": {
              "C": {
                "correct": 138,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 70.0,
                  "E_1": 100.0,
                  "T_0": 84.0,
                  "T_1": 90.0
                }
              },
              "P": {
                "correct": 119,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 30.0,
                  "E_1": 100.0,
                  "T_0": 64.0,
                  "T_1": 96.0
                }
              },
              "S0": {
                "correct": 119,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 20.0,
                  "E_1": 100.0,
                  "T_0": 72.0,
                  "T_1": 94.0
                }
              }
            },
            "seed4-outer9": {
              "C": {
                "correct": 103,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 96.66666666666667,
                  "E_1": 6.666666666666667,
                  "T_0": 90.0,
                  "T_1": 54.0
                }
              },
              "P": {
                "correct": 100,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 86.66666666666667,
                  "E_1": 10.0,
                  "T_0": 76.0,
                  "T_1": 66.0
                }
              },
              "S0": {
                "correct": 98,
                "denominator": 160,
                "phase_class_recall_pct": {
                  "E_0": 100.0,
                  "E_1": 0.0,
                  "T_0": 98.0,
                  "T_1": 38.0
                }
              }
            }
          },
          "gates": {
            "P_C_accuracy": false,
            "P_C_each_seed_positive": false,
            "P_S0_accuracy": false,
            "P_S0_each_seed_positive": false,
            "P_S0_individual_harm": false
          },
          "intake_proof": {
            "analysis_receipt_sha256": "af9a43f3a1331597ae3992a6001d72acf55a9d1eeffb809fca9cc1cea87f20ea",
            "artifact_manifest_sha256": "2da8b9b864070b5a2f38ac7c65a5dc5133f2bee547843b1918bd2f41d03ed12d",
            "contract_sha256": "412f33421a4605961c99bedf85b913464586331353345a75d0a44cea94b2de33",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-18_mvcnet_window_overlap_002_lab10-full-w1",
            "transaction_id": "2026-12-18_mvcnet_window_overlap_002_lab10-tx",
            "transfer_bytes": 15357282,
            "verified": true
          },
          "metadata_sha256": "85931e8cc69f2d4864372fd051c89e552dfbfe755cda69b3c7386a467b8b9d1d",
          "onsite_verified_outer": 1,
          "outcome": "NO_SIGNAL",
          "people_harmed_at_least_10pp": [
            1,
            2,
            3,
            5,
            6
          ],
          "people_harmed_at_least_5pp": [
            1,
            2,
            3,
            5,
            6,
            11
          ],
          "purpose": "mechanism",
          "reused_fit_ids": [
            "fit-S0-BNCI2014002-seed0-outer0",
            "fit-S0-BNCI2014002-seed0-outer2",
            "fit-S0-BNCI2014002-seed0-outer3",
            "fit-S0-BNCI2014002-seed0-outer4",
            "fit-S0-BNCI2014002-seed0-outer5",
            "fit-S0-BNCI2014002-seed0-outer6",
            "fit-S0-BNCI2014002-seed0-outer7",
            "fit-S0-BNCI2014002-seed0-outer8",
            "fit-S0-BNCI2014002-seed0-outer9",
            "fit-S0-BNCI2014002-seed0-outer10",
            "fit-S0-BNCI2014002-seed0-outer11",
            "fit-S0-BNCI2014002-seed0-outer12",
            "fit-S0-BNCI2014002-seed0-outer13",
            "fit-S0-BNCI2014002-seed4-outer0",
            "fit-S0-BNCI2014002-seed4-outer2",
            "fit-S0-BNCI2014002-seed4-outer3",
            "fit-S0-BNCI2014002-seed4-outer4",
            "fit-S0-BNCI2014002-seed4-outer5",
            "fit-S0-BNCI2014002-seed4-outer6",
            "fit-S0-BNCI2014002-seed4-outer7",
            "fit-S0-BNCI2014002-seed4-outer8",
            "fit-S0-BNCI2014002-seed4-outer9",
            "fit-S0-BNCI2014002-seed4-outer10",
            "fit-S0-BNCI2014002-seed4-outer11",
            "fit-S0-BNCI2014002-seed4-outer12",
            "fit-S0-BNCI2014002-seed4-outer13"
          ],
          "round_id": "mvcnet-002-utility-window-overlap-v1",
          "run_id": "2026-12-18_mvcnet_window_overlap_002_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "P",
              "outer": 0,
              "primary_acc_ties": 1,
              "primary_ce_tiebreaks": 0,
              "primary_epoch": 7,
              "seed": 4,
              "source_only_shadow_epoch": 8,
              "task_id": "fit-P-BNCI2014002-seed4-outer0"
            },
            {
              "arm": "S0",
              "origin": "shared",
              "outer": 2,
              "primary_acc_ties": 2,
              "primary_ce_tiebreaks": 1,
              "primary_epoch": 46,
              "seed": 4,
              "source_only_shadow_epoch": 56,
              "task_id": "fit-S0-BNCI2014002-seed4-outer2"
            }
          ],
          "split_indices_sha256": "f3048ebf5ab55093802acb2e007d53c13cdacfc55e1c21468460597c010a2353",
          "transaction_id": "2026-12-18_mvcnet_window_overlap_002_lab10-tx"
        },
        "next_training_authorized": false,
        "prediction_review_status": "NO_EXACT_ALERT",
        "reason": "FROZEN_GATES_NOT_PASSED",
        "round_id": "mvcnet-002-utility-window-overlap-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-002-utility-window-overlap-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-002-utility-window-overlap-v1",
      "round_id": "mvcnet-002-utility-window-overlap-v1",
      "run": {
        "bundle_id": "2026-12-18_mvcnet_window_overlap_002_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 30.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 119,
        "recorded_at": "2026-12-18T09:02:33.683314+00:00",
        "round_id": "mvcnet-002-utility-window-overlap-v1",
        "run_prefix": "2026-12-18_mvcnet_window_overlap_002_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-18T09:03:45.096507+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-18_mvcnet_window_overlap_002_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-18T09:03:53.416743+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-18_mvcnet_window_overlap_002_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-18T09:04:15.493480+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-18_mvcnet_window_overlap_002_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "412f33421a4605961c99bedf85b913464586331353345a75d0a44cea94b2de33",
                "execution_seconds": 19.69067668914795,
                "queue_seconds": 1.0960893630981445,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_mvcnet_window_overlap_002_lab10-full-w1",
                "transaction_id": "2026-12-18_mvcnet_window_overlap_002_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 20.786766052246094
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-18T13:30:27.329373+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-18_mvcnet_window_overlap_002_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "412f33421a4605961c99bedf85b913464586331353345a75d0a44cea94b2de33",
                "execution_seconds": 6487.944922447205,
                "queue_seconds": 3.2053496837615967,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_mvcnet_window_overlap_002_lab10-full-w1",
                "transaction_id": "2026-12-18_mvcnet_window_overlap_002_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 6491.150272130966
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-18T13:41:21.246662+00:00",
            "result": {
              "analysis_receipt_sha256": "af9a43f3a1331597ae3992a6001d72acf55a9d1eeffb809fca9cc1cea87f20ea",
              "artifact_manifest_sha256": "2da8b9b864070b5a2f38ac7c65a5dc5133f2bee547843b1918bd2f41d03ed12d",
              "contract_sha256": "412f33421a4605961c99bedf85b913464586331353345a75d0a44cea94b2de33",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-18_mvcnet_window_overlap_002_lab10-full-w1",
              "transaction_id": "2026-12-18_mvcnet_window_overlap_002_lab10-tx",
              "transfer_bytes": 15357282,
              "verified": true
            }
          }
        ]
      }
    },
    {
      "decision": {
        "claim_status": "no_paper_claim",
        "decision": "TIMING_REVIEW",
        "mvcnet_002_development_analysis": {
          "gates": {
            "both_seeds_within_tolerance": true,
            "individual_protection": true,
            "mean_within_tolerance": true,
            "paired_time": null,
            "process_peak": true
          },
          "outcome": "TIMING_REVIEW"
        },
        "next_training_authorized": false,
        "prediction_review_status": "NO_EXACT_ALERT",
        "reason": "TIMING_REVIEW: insufficient isolated timing to decide, do not score as NO_SIGNAL",
        "round_id": "mvcnet-002-utility-auxiliary-removal-v1-r2",
        "run_action": "STOP",
        "scientific_release": "REVIEW"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-002-utility-auxiliary-removal-v1-r2_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-002-utility-auxiliary-removal-v1-r2",
      "round_id": "mvcnet-002-utility-auxiliary-removal-v1-r2",
      "run": {
        "bundle_id": "2026-12-18_mvcnet_auxiliary_removal_002_r2_lab10-bundle",
        "contract": "ai4s/programs/mvcnet/research/mvcnet-002-utility-auxiliary-removal-v1-r2.yaml",
        "contract_sha256": "35b8824ac505bf7e4c60fc21a33ca71dbb6226e8f61a455296d4ab7a907566a5",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 29.981,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 171,
        "recorded_at": "2026-12-18T18:29:34.787226+00:00",
        "replacement_reason_class": "USER_AUTHORIZED_REDEPLOYMENT",
        "replaces_interrupted_run": "2026-12-18_mvcnet_auxiliary_removal_002_r1_lab10-full-w1",
        "round_id": "mvcnet-002-utility-auxiliary-removal-v1-r2",
        "run_prefix": "2026-12-18_mvcnet_auxiliary_removal_002_r2_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-18T18:31:28.296103+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-18_mvcnet_auxiliary_removal_002_r2_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-18T18:31:51.581691+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-18_mvcnet_auxiliary_removal_002_r2_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-18T18:32:01.831327+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "qualification",
              "run_id": "2026-12-18_mvcnet_auxiliary_removal_002_r2_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "35b8824ac505bf7e4c60fc21a33ca71dbb6226e8f61a455296d4ab7a907566a5",
                "execution_seconds": 4.611057758331299,
                "queue_seconds": 2.0831477642059326,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_mvcnet_auxiliary_removal_002_r2_lab10-full-w1",
                "transaction_id": "2026-12-18_mvcnet_auxiliary_removal_002_r2_lab10-tx",
                "waiting_for_resources": true,
                "wall_seconds": 6.6942055225372314
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-19T03:20:31.487265+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-18_mvcnet_auxiliary_removal_002_r2_lab10-full-w1",
              "status": "FAILED",
              "timing": {
                "contract_sha256": "35b8824ac505bf7e4c60fc21a33ca71dbb6226e8f61a455296d4ab7a907566a5",
                "execution_seconds": 293.8432321548462,
                "queue_seconds": 21431.676181077957,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_mvcnet_auxiliary_removal_002_r2_lab10-full-w1",
                "transaction_id": "2026-12-18_mvcnet_auxiliary_removal_002_r2_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 21725.519413232803
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-19T03:25:42.577644+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "qualification",
              "run_id": "2026-12-18_mvcnet_auxiliary_removal_002_r2_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "35b8824ac505bf7e4c60fc21a33ca71dbb6226e8f61a455296d4ab7a907566a5",
                "execution_seconds": 10559.72423028946,
                "queue_seconds": 21466.231715917587,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_mvcnet_auxiliary_removal_002_r2_lab10-full-w1",
                "transaction_id": "2026-12-18_mvcnet_auxiliary_removal_002_r2_lab10-tx",
                "waiting_for_resources": true,
                "wall_seconds": 32025.955946207047
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-19T09:10:06.665602+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-18_mvcnet_auxiliary_removal_002_r2_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "35b8824ac505bf7e4c60fc21a33ca71dbb6226e8f61a455296d4ab7a907566a5",
                "execution_seconds": 15403.846824884415,
                "queue_seconds": 24092.537801265717,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-18_mvcnet_auxiliary_removal_002_r2_lab10-full-w1",
                "transaction_id": "2026-12-18_mvcnet_auxiliary_removal_002_r2_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 39496.38462615013
              }
            }
          }
        ]
      }
    },
    {
      "decision": {
        "claim_status": "no_paper_claim",
        "decision": "TIMING_REVIEW",
        "mvcnet_view_supervision_analysis": {
          "check_count": 72,
          "contract_sha256": "3e299e806f764f1eec508a6f2be26a1d177547a221e4fce8911634d65be3fbb9",
          "datasets": {
            "BNCI2014001": {
              "arm_accuracy_pct": {
                "C": 59.59683641975309,
                "D2": 56.81905864197531,
                "P": 59.03742283950617,
                "S0": 58.46836419753087
              },
              "contrasts_pp": {
                "P-C": {
                  "by_person": {
                    "0": 4.6875,
                    "1": -2.8645833333333335,
                    "2": 0.8680555555555556,
                    "3": 1.1284722222222223,
                    "4": -4.253472222222222,
                    "5": -4.513888888888889,
                    "6": -6.944444444444445,
                    "7": 2.4305555555555554,
                    "8": 4.427083333333333
                  },
                  "by_seed": {
                    "0": -1.8518518518518519,
                    "4": 0.7330246913580247
                  },
                  "effect_pass": false,
                  "largest_gain_person": 0,
                  "mean": -0.5594135802469136,
                  "mean_excluding_largest_gain_person": -1.2152777777777777,
                  "new_correct": 837,
                  "new_wrong": 895,
                  "people_harmed_10": [],
                  "people_harmed_5": [
                    6
                  ],
                  "person_bootstrap95": [
                    -3.192515432098766,
                    1.9965277777777777
                  ],
                  "risk_pass": true
                },
                "P-D2": {
                  "by_person": {
                    "0": 1.4756944444444444,
                    "1": 1.3888888888888888,
                    "2": 1.4756944444444444,
                    "3": 4.774305555555555,
                    "4": 1.1284722222222223,
                    "5": 2.951388888888889,
                    "6": 5.121527777777778,
                    "7": 2.170138888888889,
                    "8": -0.5208333333333334
                  },
                  "by_seed": {
                    "0": 0.5594135802469136,
                    "4": 3.877314814814815
                  },
                  "effect_pass": true,
                  "largest_gain_person": 6,
                  "mean": 2.2183641975308643,
                  "mean_excluding_largest_gain_person": 1.85546875,
                  "new_correct": 693,
                  "new_wrong": 463,
                  "people_harmed_10": [],
                  "people_harmed_5": [],
                  "person_bootstrap95": [
                    1.1381172839506173,
                    3.385416666666666
                  ],
                  "risk_pass": true
                },
                "P-S0": {
                  "by_person": {
                    "0": -0.2604166666666667,
                    "1": -1.7361111111111112,
                    "2": 1.3888888888888888,
                    "3": 2.6909722222222223,
                    "4": 1.3888888888888888,
                    "5": -0.9548611111111112,
                    "6": 2.170138888888889,
                    "7": 0.8680555555555556,
                    "8": -0.4340277777777778
                  },
                  "by_seed": {
                    "0": -0.3472222222222222,
                    "4": 1.4853395061728396
                  },
                  "effect_pass": true,
                  "largest_gain_person": 3,
                  "mean": 0.5690586419753086,
                  "mean_excluding_largest_gain_person": 0.3038194444444444,
                  "new_correct": 500,
                  "new_wrong": 441,
                  "people_harmed_10": [],
                  "people_harmed_5": [],
                  "person_bootstrap95": [
                    -0.3568672839506173,
                    1.4949845679012346
                  ],
                  "risk_pass": true
                }
              },
              "dataset": "BNCI2014001",
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "fit-C-BNCI2014001-seed0-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.034585380554198,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5210869565217391,
                        "train_loss": 4.482333983224014,
                        "val_acc": 0.5427801724137932,
                        "val_ce_original": 1.0757273920377093,
                        "val_ce_sample_weighted": 1.080053479712585
                      },
                      "11-20": {
                        "gradient_l2": 17.301262664794923,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6270108695652175,
                        "train_loss": 3.7267438600803247,
                        "val_acc": 0.6481681034482759,
                        "val_ce_original": 0.8915064332882562,
                        "val_ce_sample_weighted": 0.8955404883828656
                      },
                      "21-30": {
                        "gradient_l2": 19.065103816986085,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6597826086956522,
                        "train_loss": 3.477287229998359,
                        "val_acc": 0.6741379310344827,
                        "val_ce_original": 0.8294850611686707,
                        "val_ce_sample_weighted": 0.8317732716428823
                      },
                      "81-90": {
                        "gradient_l2": 18.320079135894776,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7241304347826085,
                        "train_loss": 2.927738870012349,
                        "val_acc": 0.730926724137931,
                        "val_ce_original": 0.7284096509218216,
                        "val_ce_sample_weighted": 0.7306902634686437
                      },
                      "91-100": {
                        "gradient_l2": 19.304926776885985,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7310869565217392,
                        "train_loss": 2.8940843987053837,
                        "val_acc": 0.7313577586206896,
                        "val_ce_original": 0.7243408530950546,
                        "val_ce_sample_weighted": 0.7280335315342608
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.619850158691406,
                      "learning_rate": 0.001,
                      "train_acc": 0.7315217391304348,
                      "train_loss": 2.8696315267990373,
                      "val_acc": 0.7435344827586207,
                      "val_ce_original": 0.7234682341416677,
                      "val_ce_sample_weighted": 0.7259690473819601
                    },
                    "selected_epoch": 100,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed0-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.242288398742676,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.544320652173913,
                        "train_loss": 4.3184499148664806,
                        "val_acc": 0.5775862068965517,
                        "val_ce_original": 1.0380920453866322,
                        "val_ce_sample_weighted": 1.0390968569393817
                      },
                      "11-20": {
                        "gradient_l2": 18.58535852432251,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6571739130434784,
                        "train_loss": 3.49040353914787,
                        "val_acc": 0.6982758620689655,
                        "val_ce_original": 0.8310841917991638,
                        "val_ce_sample_weighted": 0.8298332584315334
                      },
                      "21-30": {
                        "gradient_l2": 20.10001382827759,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6935054347826087,
                        "train_loss": 3.20409014471646,
                        "val_acc": 0.7241379310344828,
                        "val_ce_original": 0.7655509503682455,
                        "val_ce_sample_weighted": 0.7645706244583788
                      },
                      "81-90": {
                        "gradient_l2": 18.34731798171997,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7568478260869564,
                        "train_loss": 2.6713072904225053,
                        "val_acc": 0.7688577586206896,
                        "val_ce_original": 0.6553993568817774,
                        "val_ce_sample_weighted": 0.6572034735104133
                      },
                      "91-100": {
                        "gradient_l2": 20.825810718536378,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7583152173913044,
                        "train_loss": 2.634618828419981,
                        "val_acc": 0.7698275862068965,
                        "val_ce_original": 0.645841493010521,
                        "val_ce_sample_weighted": 0.6486009751928263
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.685531616210938,
                      "learning_rate": 0.001,
                      "train_acc": 0.7361413043478261,
                      "train_loss": 2.7798367492083846,
                      "val_acc": 0.7834051724137931,
                      "val_ce_original": 0.6612316290537517,
                      "val_ce_sample_weighted": 0.6661249378631855
                    },
                    "selected_epoch": 66,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed0-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 14.744342613220216,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5083152173913044,
                        "train_loss": 4.519756158878063,
                        "val_acc": 0.5352370689655173,
                        "val_ce_original": 1.093132764895757,
                        "val_ce_sample_weighted": 1.0960995928994541
                      },
                      "11-20": {
                        "gradient_l2": 17.612556648254394,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6188586956521739,
                        "train_loss": 3.7805033827650134,
                        "val_acc": 0.6302801724137931,
                        "val_ce_original": 0.9146693670749665,
                        "val_ce_sample_weighted": 0.9179629387526675
                      },
                      "21-30": {
                        "gradient_l2": 17.653648471832277,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.653179347826087,
                        "train_loss": 3.505323821922829,
                        "val_acc": 0.6651939655172414,
                        "val_ce_original": 0.8590787750482558,
                        "val_ce_sample_weighted": 0.8632085442543029
                      },
                      "81-90": {
                        "gradient_l2": 18.052084159851074,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7152989130434783,
                        "train_loss": 2.9871932712094535,
                        "val_acc": 0.7130387931034483,
                        "val_ce_original": 0.7552406444152197,
                        "val_ce_sample_weighted": 0.7588705116304858
                      },
                      "91-100": {
                        "gradient_l2": 21.133639335632324,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7210597826086956,
                        "train_loss": 2.9504117505303746,
                        "val_acc": 0.7102370689655173,
                        "val_ce_original": 0.7481982988119126,
                        "val_ce_sample_weighted": 0.7537317169123683
                      }
                    },
                    "selected": {
                      "gradient_l2": 22.477840423583984,
                      "learning_rate": 0.001,
                      "train_acc": 0.7005434782608696,
                      "train_loss": 3.0856494328071333,
                      "val_acc": 0.7252155172413793,
                      "val_ce_original": 0.7647311906019847,
                      "val_ce_sample_weighted": 0.7685687233661783
                    },
                    "selected_epoch": 68,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed0-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.714925479888915,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5378804347826087,
                        "train_loss": 4.369297180093567,
                        "val_acc": 0.5647629310344827,
                        "val_ce_original": 1.052079230149587,
                        "val_ce_sample_weighted": 1.0548930605937694
                      },
                      "11-20": {
                        "gradient_l2": 19.17865056991577,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6519293478260869,
                        "train_loss": 3.5683517941113174,
                        "val_acc": 0.6732758620689655,
                        "val_ce_original": 0.8520290946960449,
                        "val_ce_sample_weighted": 0.8550758421421051
                      },
                      "21-30": {
                        "gradient_l2": 19.780540657043456,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6875271739130435,
                        "train_loss": 3.2841752751120206,
                        "val_acc": 0.6964439655172413,
                        "val_ce_original": 0.792592350244522,
                        "val_ce_sample_weighted": 0.7974035119188243
                      },
                      "81-90": {
                        "gradient_l2": 19.156897735595702,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7414673913043478,
                        "train_loss": 2.7713647569047994,
                        "val_acc": 0.7354525862068966,
                        "val_ce_original": 0.7098952472209931,
                        "val_ce_sample_weighted": 0.7151333676329974
                      },
                      "91-100": {
                        "gradient_l2": 21.55784845352173,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7445380434782608,
                        "train_loss": 2.7451710271424257,
                        "val_acc": 0.7395474137931035,
                        "val_ce_original": 0.697779688636462,
                        "val_ce_sample_weighted": 0.7042325978649073
                      }
                    },
                    "selected": {
                      "gradient_l2": 31.329425811767578,
                      "learning_rate": 0.001,
                      "train_acc": 0.7383152173913043,
                      "train_loss": 2.7718294160119417,
                      "val_acc": 0.7510775862068966,
                      "val_ce_original": 0.6795514504114787,
                      "val_ce_sample_weighted": 0.6863542260794804
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed0-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.079728889465333,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5282880434782609,
                        "train_loss": 4.412001951809588,
                        "val_acc": 0.5582974137931035,
                        "val_ce_original": 1.0622445090611774,
                        "val_ce_sample_weighted": 1.0641266761154964
                      },
                      "11-20": {
                        "gradient_l2": 19.058036708831786,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6413858695652175,
                        "train_loss": 3.6140580588373643,
                        "val_acc": 0.6689655172413793,
                        "val_ce_original": 0.8703732562065125,
                        "val_ce_sample_weighted": 0.8695950255311768
                      },
                      "21-30": {
                        "gradient_l2": 18.15841884613037,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6760597826086956,
                        "train_loss": 3.3447330996907993,
                        "val_acc": 0.694719827586207,
                        "val_ce_original": 0.8125272937615712,
                        "val_ce_sample_weighted": 0.8122930791871301
                      },
                      "81-90": {
                        "gradient_l2": 19.17620105743408,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.742038043478261,
                        "train_loss": 2.751004096557354,
                        "val_acc": 0.7433189655172414,
                        "val_ce_original": 0.7121891923745473,
                        "val_ce_sample_weighted": 0.7141910088473354
                      },
                      "91-100": {
                        "gradient_l2": 19.81140308380127,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7466576086956522,
                        "train_loss": 2.7079988056215742,
                        "val_acc": 0.7433189655172414,
                        "val_ce_original": 0.7067087656259537,
                        "val_ce_sample_weighted": 0.7099421573096307
                      }
                    },
                    "selected": {
                      "gradient_l2": 23.34095001220703,
                      "learning_rate": 0.001,
                      "train_acc": 0.7448369565217391,
                      "train_loss": 2.7517744261642982,
                      "val_acc": 0.7629310344827587,
                      "val_ce_original": 0.710204400618871,
                      "val_ce_sample_weighted": 0.7151213987120266
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed0-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.904812717437744,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5364402173913044,
                        "train_loss": 4.350407852386607,
                        "val_acc": 0.565301724137931,
                        "val_ce_original": 1.049011613925298,
                        "val_ce_sample_weighted": 1.0509210720144468
                      },
                      "11-20": {
                        "gradient_l2": 19.873131847381593,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6514945652173914,
                        "train_loss": 3.5140984798299852,
                        "val_acc": 0.6792025862068966,
                        "val_ce_original": 0.8468138698736827,
                        "val_ce_sample_weighted": 0.8467674617109628
                      },
                      "21-30": {
                        "gradient_l2": 20.57134075164795,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6911684782608696,
                        "train_loss": 3.187513633020993,
                        "val_acc": 0.700969827586207,
                        "val_ce_original": 0.7773676985502244,
                        "val_ce_sample_weighted": 0.7801094242211046
                      },
                      "81-90": {
                        "gradient_l2": 19.84341926574707,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7536956521739131,
                        "train_loss": 2.6225577333877825,
                        "val_acc": 0.7424568965517241,
                        "val_ce_original": 0.6637135857343673,
                        "val_ce_sample_weighted": 0.6681155809040727
                      },
                      "91-100": {
                        "gradient_l2": 19.925038528442382,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7597010869565217,
                        "train_loss": 2.5623826990867484,
                        "val_acc": 0.7448275862068965,
                        "val_ce_original": 0.6593659096956253,
                        "val_ce_sample_weighted": 0.6645717755473893
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.077787399291992,
                      "learning_rate": 0.001,
                      "train_acc": 0.7502717391304348,
                      "train_loss": 2.5831166320833665,
                      "val_acc": 0.7543103448275862,
                      "val_ce_original": 0.6601750294367472,
                      "val_ce_sample_weighted": 0.6681514413192354
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed0-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.261401844024657,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.519429347826087,
                        "train_loss": 4.4876420354021,
                        "val_acc": 0.5438577586206896,
                        "val_ce_original": 1.085435837507248,
                        "val_ce_sample_weighted": 1.0877627284362397
                      },
                      "11-20": {
                        "gradient_l2": 20.211931896209716,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6323369565217392,
                        "train_loss": 3.705118266878457,
                        "val_acc": 0.6561422413793102,
                        "val_ce_original": 0.8916082813342412,
                        "val_ce_sample_weighted": 0.8923297785479447
                      },
                      "21-30": {
                        "gradient_l2": 20.305972003936766,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.667282608695652,
                        "train_loss": 3.420802638859584,
                        "val_acc": 0.6852370689655173,
                        "val_ce_original": 0.8268946371475854,
                        "val_ce_sample_weighted": 0.8291555809563604
                      },
                      "81-90": {
                        "gradient_l2": 19.22329635620117,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7254347826086958,
                        "train_loss": 2.8958145519782756,
                        "val_acc": 0.7233836206896551,
                        "val_ce_original": 0.7369431946674984,
                        "val_ce_sample_weighted": 0.7417662104655957
                      },
                      "91-100": {
                        "gradient_l2": 19.46783332824707,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7316576086956521,
                        "train_loss": 2.8574488602835553,
                        "val_acc": 0.7270474137931033,
                        "val_ce_original": 0.7236001261075338,
                        "val_ce_sample_weighted": 0.7278658277001874
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.74834442138672,
                      "learning_rate": 0.001,
                      "train_acc": 0.7247282608695652,
                      "train_loss": 2.8513701784199683,
                      "val_acc": 0.740301724137931,
                      "val_ce_original": 0.7113981823126475,
                      "val_ce_sample_weighted": 0.7142786589162103
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed0-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.800236701965332,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5170108695652174,
                        "train_loss": 4.502537715023962,
                        "val_acc": 0.5370689655172413,
                        "val_ce_original": 1.0940795524915061,
                        "val_ce_sample_weighted": 1.0954548085558005
                      },
                      "11-20": {
                        "gradient_l2": 20.70248374938965,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6290217391304347,
                        "train_loss": 3.742767794789939,
                        "val_acc": 0.6417025862068966,
                        "val_ce_original": 0.9120930417378744,
                        "val_ce_sample_weighted": 0.9120125741794192
                      },
                      "21-30": {
                        "gradient_l2": 19.94159746170044,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6634782608695653,
                        "train_loss": 3.478700422007462,
                        "val_acc": 0.6662715517241379,
                        "val_ce_original": 0.8528252587715783,
                        "val_ce_sample_weighted": 0.8536702750058008
                      },
                      "81-90": {
                        "gradient_l2": 20.145734977722167,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7248369565217391,
                        "train_loss": 2.9285907223306857,
                        "val_acc": 0.7299568965517242,
                        "val_ce_original": 0.7469267350435257,
                        "val_ce_sample_weighted": 0.7484621902991986
                      },
                      "91-100": {
                        "gradient_l2": 18.996876621246336,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7321195652173913,
                        "train_loss": 2.8876963759290764,
                        "val_acc": 0.7287715517241379,
                        "val_ce_original": 0.7411774148543675,
                        "val_ce_sample_weighted": 0.7434049082213435
                      }
                    },
                    "selected": {
                      "gradient_l2": 23.798093795776367,
                      "learning_rate": 0.001,
                      "train_acc": 0.7247282608695652,
                      "train_loss": 2.920861790920126,
                      "val_acc": 0.7478448275862069,
                      "val_ce_original": 0.7374035477638244,
                      "val_ce_sample_weighted": 0.7392932731529762
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed0-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.464663410186766,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5247282608695651,
                        "train_loss": 4.450474760039099,
                        "val_acc": 0.5543103448275862,
                        "val_ce_original": 1.0540632045269012,
                        "val_ce_sample_weighted": 1.062364280840446
                      },
                      "11-20": {
                        "gradient_l2": 21.77152442932129,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6323641304347826,
                        "train_loss": 3.705444361834691,
                        "val_acc": 0.6554956896551725,
                        "val_ce_original": 0.8715493923425675,
                        "val_ce_sample_weighted": 0.8846344317855506
                      },
                      "21-30": {
                        "gradient_l2": 19.516182708740235,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.657445652173913,
                        "train_loss": 3.4830661827120286,
                        "val_acc": 0.6768318965517242,
                        "val_ce_original": 0.8325405722856523,
                        "val_ce_sample_weighted": 0.8454010294429187
                      },
                      "81-90": {
                        "gradient_l2": 20.77171859741211,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7232608695652173,
                        "train_loss": 2.9248162501844868,
                        "val_acc": 0.7226293103448276,
                        "val_ce_original": 0.734529475569725,
                        "val_ce_sample_weighted": 0.7479841802654594
                      },
                      "91-100": {
                        "gradient_l2": 19.835469055175782,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7308967391304348,
                        "train_loss": 2.877119952645795,
                        "val_acc": 0.723706896551724,
                        "val_ce_original": 0.7327697412172953,
                        "val_ce_sample_weighted": 0.7459796640379676
                      }
                    },
                    "selected": {
                      "gradient_l2": 25.66299057006836,
                      "learning_rate": 0.001,
                      "train_acc": 0.7260869565217392,
                      "train_loss": 2.881068731176442,
                      "val_acc": 0.7413793103448276,
                      "val_ce_original": 0.7208811263243358,
                      "val_ce_sample_weighted": 0.7340903374655493
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed4-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.545680427551268,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5264945652173914,
                        "train_loss": 4.422682363000409,
                        "val_acc": 0.5762931034482759,
                        "val_ce_original": 1.0616170342763263,
                        "val_ce_sample_weighted": 1.065589866350437
                      },
                      "11-20": {
                        "gradient_l2": 19.995147895812988,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6357880434782609,
                        "train_loss": 3.6547517464078703,
                        "val_acc": 0.6529094827586206,
                        "val_ce_original": 0.890543633500735,
                        "val_ce_sample_weighted": 0.8977775255153919
                      },
                      "21-30": {
                        "gradient_l2": 19.417505550384522,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.666358695652174,
                        "train_loss": 3.3991779964545676,
                        "val_acc": 0.6821120689655172,
                        "val_ce_original": 0.8452403396368029,
                        "val_ce_sample_weighted": 0.8532152950763703
                      },
                      "81-90": {
                        "gradient_l2": 18.877217864990236,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7291847826086956,
                        "train_loss": 2.859312982394777,
                        "val_acc": 0.7270474137931034,
                        "val_ce_original": 0.7799705805381139,
                        "val_ce_sample_weighted": 0.7902383786850962
                      },
                      "91-100": {
                        "gradient_l2": 17.243052101135255,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7334782608695651,
                        "train_loss": 2.821878056074011,
                        "val_acc": 0.7224137931034484,
                        "val_ce_original": 0.779411211113135,
                        "val_ce_sample_weighted": 0.7894665235075458
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.65783405303955,
                      "learning_rate": 0.001,
                      "train_acc": 0.71875,
                      "train_loss": 2.900223731994629,
                      "val_acc": 0.7370689655172413,
                      "val_ce_original": 0.7730825046698252,
                      "val_ce_sample_weighted": 0.783063989261101
                    },
                    "selected_epoch": 82,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed4-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 18.080336570739746,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5511141304347826,
                        "train_loss": 4.289280714248788,
                        "val_acc": 0.6072198275862069,
                        "val_ce_original": 1.0224793519576392,
                        "val_ce_sample_weighted": 1.0253256450439323
                      },
                      "11-20": {
                        "gradient_l2": 20.190863609313965,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6607065217391306,
                        "train_loss": 3.4686891078948974,
                        "val_acc": 0.6848060344827587,
                        "val_ce_original": 0.8351762050390243,
                        "val_ce_sample_weighted": 0.8400615790794635
                      },
                      "21-30": {
                        "gradient_l2": 20.30649929046631,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6957065217391304,
                        "train_loss": 3.192688747932171,
                        "val_acc": 0.7102370689655172,
                        "val_ce_original": 0.7814656231800716,
                        "val_ce_sample_weighted": 0.7862969104585977
                      },
                      "81-90": {
                        "gradient_l2": 20.288582611083985,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7558967391304348,
                        "train_loss": 2.6262323437065915,
                        "val_acc": 0.7395474137931035,
                        "val_ce_original": 0.7103502216935157,
                        "val_ce_sample_weighted": 0.7170950075675702
                      },
                      "91-100": {
                        "gradient_l2": 18.110223865509035,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7614945652173912,
                        "train_loss": 2.585390692538229,
                        "val_acc": 0.7451508620689655,
                        "val_ce_original": 0.7081497151652971,
                        "val_ce_sample_weighted": 0.7149486604435691
                      }
                    },
                    "selected": {
                      "gradient_l2": 23.62188148498535,
                      "learning_rate": 0.001,
                      "train_acc": 0.7350543478260869,
                      "train_loss": 2.807998439361309,
                      "val_acc": 0.7575431034482759,
                      "val_ce_original": 0.733801794052124,
                      "val_ce_sample_weighted": 0.7393758769693046
                    },
                    "selected_epoch": 50,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed4-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.923492336273192,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5166304347826087,
                        "train_loss": 4.495170233578518,
                        "val_acc": 0.5676724137931034,
                        "val_ce_original": 1.0764086707433065,
                        "val_ce_sample_weighted": 1.0806943879045288
                      },
                      "11-20": {
                        "gradient_l2": 20.779581546783447,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6221195652173914,
                        "train_loss": 3.7613480937891994,
                        "val_acc": 0.650323275862069,
                        "val_ce_original": 0.9059718612829843,
                        "val_ce_sample_weighted": 0.9140618686018318
                      },
                      "21-30": {
                        "gradient_l2": 19.610964393615724,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6513043478260869,
                        "train_loss": 3.5168901640793373,
                        "val_acc": 0.6790948275862069,
                        "val_ce_original": 0.8563230866193772,
                        "val_ce_sample_weighted": 0.8647804498672486
                      },
                      "81-90": {
                        "gradient_l2": 18.64635877609253,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7166032608695653,
                        "train_loss": 2.9726151030639123,
                        "val_acc": 0.7164870689655172,
                        "val_ce_original": 0.776499786178271,
                        "val_ce_sample_weighted": 0.7887594967052853
                      },
                      "91-100": {
                        "gradient_l2": 17.575677967071535,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7194293478260869,
                        "train_loss": 2.927927778712634,
                        "val_acc": 0.7155172413793104,
                        "val_ce_original": 0.7724321464697519,
                        "val_ce_sample_weighted": 0.7840585233836339
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.236419677734375,
                      "learning_rate": 0.001,
                      "train_acc": 0.7179347826086957,
                      "train_loss": 3.0549346126359085,
                      "val_acc": 0.7295258620689655,
                      "val_ce_original": 0.7753993332386017,
                      "val_ce_sample_weighted": 0.7872169192495018
                    },
                    "selected_epoch": 71,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed4-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.83667802810669,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.536929347826087,
                        "train_loss": 4.364519128717225,
                        "val_acc": 0.6072198275862067,
                        "val_ce_original": 1.032928822437922,
                        "val_ce_sample_weighted": 1.0360138163484376
                      },
                      "11-20": {
                        "gradient_l2": 22.178470039367674,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6534239130434784,
                        "train_loss": 3.5319356005767295,
                        "val_acc": 0.695258620689655,
                        "val_ce_original": 0.8362581028540929,
                        "val_ce_sample_weighted": 0.8412845348489695
                      },
                      "21-30": {
                        "gradient_l2": 22.021426582336424,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6828532608695652,
                        "train_loss": 3.282819341791087,
                        "val_acc": 0.7188577586206897,
                        "val_ce_original": 0.7852416239182155,
                        "val_ce_sample_weighted": 0.7898556388657668
                      },
                      "81-90": {
                        "gradient_l2": 18.302718734741212,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7383967391304349,
                        "train_loss": 2.771357184648514,
                        "val_acc": 0.7408405172413792,
                        "val_ce_original": 0.7208201634883882,
                        "val_ce_sample_weighted": 0.7278527537296559
                      },
                      "91-100": {
                        "gradient_l2": 19.334185123443604,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7459782608695652,
                        "train_loss": 2.7212846996455355,
                        "val_acc": 0.7480603448275862,
                        "val_ce_original": 0.7101642610629398,
                        "val_ce_sample_weighted": 0.7170639398796805
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.33860206604004,
                      "learning_rate": 0.001,
                      "train_acc": 0.7375,
                      "train_loss": 2.835841236443355,
                      "val_acc": 0.7618534482758621,
                      "val_ce_original": 0.7106258471806844,
                      "val_ce_sample_weighted": 0.7172809510395445
                    },
                    "selected_epoch": 71,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed4-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.340175247192384,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5363043478260869,
                        "train_loss": 4.374050241503221,
                        "val_acc": 0.5829741379310345,
                        "val_ce_original": 1.046267979939779,
                        "val_ce_sample_weighted": 1.0496465119822274
                      },
                      "11-20": {
                        "gradient_l2": 19.395149612426756,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6478260869565217,
                        "train_loss": 3.5732543711004587,
                        "val_acc": 0.6676724137931034,
                        "val_ce_original": 0.8603318621714908,
                        "val_ce_sample_weighted": 0.865500683620058
                      },
                      "21-30": {
                        "gradient_l2": 20.85700855255127,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6781793478260869,
                        "train_loss": 3.329351439558226,
                        "val_acc": 0.6900862068965516,
                        "val_ce_original": 0.8037882924079895,
                        "val_ce_sample_weighted": 0.8090337685469923
                      },
                      "81-90": {
                        "gradient_l2": 18.54521436691284,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7409510869565218,
                        "train_loss": 2.7468259840176024,
                        "val_acc": 0.7408405172413792,
                        "val_ce_original": 0.7160559559861819,
                        "val_ce_sample_weighted": 0.7228809737953645
                      },
                      "91-100": {
                        "gradient_l2": 20.835424423217773,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7458967391304349,
                        "train_loss": 2.7146185416599797,
                        "val_acc": 0.7441810344827587,
                        "val_ce_original": 0.7083649029334387,
                        "val_ce_sample_weighted": 0.7148132829830565
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.733901977539062,
                      "learning_rate": 0.001,
                      "train_acc": 0.7285326086956522,
                      "train_loss": 2.8122572754991464,
                      "val_acc": 0.7543103448275862,
                      "val_ce_original": 0.7018349339564641,
                      "val_ce_sample_weighted": 0.7102291532631578
                    },
                    "selected_epoch": 82,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed4-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.490342998504637,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5439402173913044,
                        "train_loss": 4.30620379447937,
                        "val_acc": 0.6007543103448276,
                        "val_ce_original": 1.0106971726814908,
                        "val_ce_sample_weighted": 1.013539171629939
                      },
                      "11-20": {
                        "gradient_l2": 20.54161605834961,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6589673913043479,
                        "train_loss": 3.4550852685139097,
                        "val_acc": 0.6996767241379309,
                        "val_ce_original": 0.8062931114435197,
                        "val_ce_sample_weighted": 0.8096316565727365
                      },
                      "21-30": {
                        "gradient_l2": 23.389236640930175,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6868478260869566,
                        "train_loss": 3.2054069465604322,
                        "val_acc": 0.7207974137931035,
                        "val_ce_original": 0.7491607572635015,
                        "val_ce_sample_weighted": 0.7516415304151075
                      },
                      "81-90": {
                        "gradient_l2": 19.63407955169678,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7521467391304348,
                        "train_loss": 2.625907937617137,
                        "val_acc": 0.751831896551724,
                        "val_ce_original": 0.661946407655875,
                        "val_ce_sample_weighted": 0.6629088378158109
                      },
                      "91-100": {
                        "gradient_l2": 23.15701217651367,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7576630434782609,
                        "train_loss": 2.592353516200493,
                        "val_acc": 0.7498922413793103,
                        "val_ce_original": 0.6544097891449929,
                        "val_ce_sample_weighted": 0.656457021626933
                      }
                    },
                    "selected": {
                      "gradient_l2": 23.24422836303711,
                      "learning_rate": 0.001,
                      "train_acc": 0.7388586956521739,
                      "train_loss": 2.7150291800498962,
                      "val_acc": 0.7693965517241379,
                      "val_ce_original": 0.6582413683334987,
                      "val_ce_sample_weighted": 0.6596346795558929
                    },
                    "selected_epoch": 70,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed4-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.291817092895506,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5347554347826087,
                        "train_loss": 4.370506137403948,
                        "val_acc": 0.5754310344827586,
                        "val_ce_original": 1.0507026825348535,
                        "val_ce_sample_weighted": 1.055604907767526
                      },
                      "11-20": {
                        "gradient_l2": 19.76107702255249,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6398913043478262,
                        "train_loss": 3.635137357382939,
                        "val_acc": 0.6629310344827586,
                        "val_ce_original": 0.8824497866630555,
                        "val_ce_sample_weighted": 0.8877963094875732
                      },
                      "21-30": {
                        "gradient_l2": 19.29384050369263,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6663858695652174,
                        "train_loss": 3.4297279990952587,
                        "val_acc": 0.6830818965517242,
                        "val_ce_original": 0.8437434391180675,
                        "val_ce_sample_weighted": 0.8496204994875809
                      },
                      "81-90": {
                        "gradient_l2": 19.641213512420656,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7231249999999999,
                        "train_loss": 2.879697001391444,
                        "val_acc": 0.7219827586206897,
                        "val_ce_original": 0.7771506487329801,
                        "val_ce_sample_weighted": 0.7853550923281702
                      },
                      "91-100": {
                        "gradient_l2": 18.97157382965088,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7297826086956521,
                        "train_loss": 2.8314126516210623,
                        "val_acc": 0.7157327586206896,
                        "val_ce_original": 0.7715285364786784,
                        "val_ce_sample_weighted": 0.7801507047538101
                      }
                    },
                    "selected": {
                      "gradient_l2": 21.846965789794922,
                      "learning_rate": 0.001,
                      "train_acc": 0.7241847826086957,
                      "train_loss": 2.8442272975527008,
                      "val_acc": 0.7424568965517241,
                      "val_ce_original": 0.7524805615345637,
                      "val_ce_sample_weighted": 0.76028019909201
                    },
                    "selected_epoch": 97,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed4-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.482120609283447,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5237499999999999,
                        "train_loss": 4.45219932671251,
                        "val_acc": 0.5672413793103448,
                        "val_ce_original": 1.0766094048817954,
                        "val_ce_sample_weighted": 1.0799358711160463
                      },
                      "11-20": {
                        "gradient_l2": 19.816599082946777,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6282065217391304,
                        "train_loss": 3.733244623809025,
                        "val_acc": 0.6630387931034483,
                        "val_ce_original": 0.9003113798300426,
                        "val_ce_sample_weighted": 0.9061291859067719
                      },
                      "21-30": {
                        "gradient_l2": 20.370786666870117,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6522282608695652,
                        "train_loss": 3.5097471405719887,
                        "val_acc": 0.6838362068965517,
                        "val_ce_original": 0.857356926202774,
                        "val_ce_sample_weighted": 0.8643651619039734
                      },
                      "81-90": {
                        "gradient_l2": 18.799100494384767,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.714945652173913,
                        "train_loss": 2.975546671604288,
                        "val_acc": 0.715948275862069,
                        "val_ce_original": 0.7766083278258642,
                        "val_ce_sample_weighted": 0.7874874407875126
                      },
                      "91-100": {
                        "gradient_l2": 19.807771682739258,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7216032608695652,
                        "train_loss": 2.9423730887215713,
                        "val_acc": 0.7186422413793102,
                        "val_ce_original": 0.7750863200426102,
                        "val_ce_sample_weighted": 0.7859673425041397
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.305959701538086,
                      "learning_rate": 0.001,
                      "train_acc": 0.7073369565217391,
                      "train_loss": 3.0931078277785202,
                      "val_acc": 0.7316810344827587,
                      "val_ce_original": 0.7682681779066721,
                      "val_ce_sample_weighted": 0.7799569769152279
                    },
                    "selected_epoch": 70,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed4-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 18.246206283569336,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5361141304347826,
                        "train_loss": 4.3829631188820155,
                        "val_acc": 0.574676724137931,
                        "val_ce_original": 1.0559272118409475,
                        "val_ce_sample_weighted": 1.0633730693110104
                      },
                      "11-20": {
                        "gradient_l2": 21.748773193359376,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6359782608695652,
                        "train_loss": 3.657508801180741,
                        "val_acc": 0.6483836206896552,
                        "val_ce_original": 0.9031003614266714,
                        "val_ce_sample_weighted": 0.9132321193300446
                      },
                      "21-30": {
                        "gradient_l2": 22.211270236968993,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6581793478260869,
                        "train_loss": 3.4432187310580553,
                        "val_acc": 0.6735991379310344,
                        "val_ce_original": 0.8624714688460033,
                        "val_ce_sample_weighted": 0.8726437572775216
                      },
                      "81-90": {
                        "gradient_l2": 18.487146854400635,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7221467391304348,
                        "train_loss": 2.9153592960587864,
                        "val_acc": 0.7014008620689655,
                        "val_ce_original": 0.8048809057474136,
                        "val_ce_sample_weighted": 0.8150576703507326
                      },
                      "91-100": {
                        "gradient_l2": 19.274266242980957,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7265760869565218,
                        "train_loss": 2.8760145590223116,
                        "val_acc": 0.7086206896551723,
                        "val_ce_original": 0.7966102878252664,
                        "val_ce_sample_weighted": 0.8062557943936053
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.25790023803711,
                      "learning_rate": 0.001,
                      "train_acc": 0.7190217391304348,
                      "train_loss": 2.8853662877247253,
                      "val_acc": 0.7144396551724138,
                      "val_ce_original": 0.786414114634196,
                      "val_ce_sample_weighted": 0.7959180124874773
                    },
                    "selected_epoch": 97,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-D2-BNCI2014001-seed0-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.497375297546387,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4755978260869565,
                        "train_loss": 4.807652382192941,
                        "val_acc": 0.5321120689655172,
                        "val_ce_original": 1.1404533008734385,
                        "val_ce_sample_weighted": 1.1465070638163337
                      },
                      "11-20": {
                        "gradient_l2": 12.123231315612793,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5747826086956522,
                        "train_loss": 4.186175784571417,
                        "val_acc": 0.6349137931034482,
                        "val_ce_original": 0.9568227926890055,
                        "val_ce_sample_weighted": 0.964429297529418
                      },
                      "21-30": {
                        "gradient_l2": 13.361921215057373,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6169565217391304,
                        "train_loss": 3.929529594963994,
                        "val_acc": 0.659051724137931,
                        "val_ce_original": 0.8931177683671315,
                        "val_ce_sample_weighted": 0.9004851639270782
                      },
                      "81-90": {
                        "gradient_l2": 13.861747932434081,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6777989130434783,
                        "train_loss": 3.494425273352656,
                        "val_acc": 0.6954741379310345,
                        "val_ce_original": 0.8018272286653518,
                        "val_ce_sample_weighted": 0.8102039577632114
                      },
                      "91-100": {
                        "gradient_l2": 15.684682655334473,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6801358695652173,
                        "train_loss": 3.464358209741527,
                        "val_acc": 0.6995689655172413,
                        "val_ce_original": 0.7881142179171243,
                        "val_ce_sample_weighted": 0.7973583235822875
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.659954071044922,
                      "learning_rate": 0.001,
                      "train_acc": 0.6771739130434783,
                      "train_loss": 3.4191071904938797,
                      "val_acc": 0.7198275862068966,
                      "val_ce_original": 0.7849098205566406,
                      "val_ce_sample_weighted": 0.7933740821377985
                    },
                    "selected_epoch": 94,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-D2-BNCI2014001-seed0-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.174764013290405,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5058152173913043,
                        "train_loss": 4.634045748052927,
                        "val_acc": 0.5627155172413792,
                        "val_ce_original": 1.0980626956621804,
                        "val_ce_sample_weighted": 1.1005592066666174
                      },
                      "11-20": {
                        "gradient_l2": 12.728310012817383,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6083423913043478,
                        "train_loss": 3.9710816103836577,
                        "val_acc": 0.6633620689655173,
                        "val_ce_original": 0.9112930472691854,
                        "val_ce_sample_weighted": 0.9129014989425397
                      },
                      "21-30": {
                        "gradient_l2": 14.071771812438964,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.642391304347826,
                        "train_loss": 3.7296926383314464,
                        "val_acc": 0.6978448275862069,
                        "val_ce_original": 0.8415551555156707,
                        "val_ce_sample_weighted": 0.8436868161990725
                      },
                      "81-90": {
                        "gradient_l2": 13.258757877349854,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7121739130434783,
                        "train_loss": 3.2463568436688393,
                        "val_acc": 0.7520474137931035,
                        "val_ce_original": 0.7194105054934818,
                        "val_ce_sample_weighted": 0.7238386998916495
                      },
                      "91-100": {
                        "gradient_l2": 15.010650634765625,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7163043478260869,
                        "train_loss": 3.206663890542655,
                        "val_acc": 0.7518318965517242,
                        "val_ce_original": 0.7200129361947377,
                        "val_ce_sample_weighted": 0.7243836205581139
                      }
                    },
                    "selected": {
                      "gradient_l2": 10.625865936279297,
                      "learning_rate": 0.001,
                      "train_acc": 0.7114130434782608,
                      "train_loss": 3.1913419838609367,
                      "val_acc": 0.7640086206896551,
                      "val_ce_original": 0.7068941533565521,
                      "val_ce_sample_weighted": 0.7103457491973351
                    },
                    "selected_epoch": 97,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-D2-BNCI2014001-seed0-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.68942928314209,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.46369565217391306,
                        "train_loss": 4.841096520423889,
                        "val_acc": 0.5151939655172414,
                        "val_ce_original": 1.1529716475804648,
                        "val_ce_sample_weighted": 1.1577807518942602
                      },
                      "11-20": {
                        "gradient_l2": 11.81610860824585,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5694293478260869,
                        "train_loss": 4.215184672947587,
                        "val_acc": 0.6202586206896552,
                        "val_ce_original": 0.9794016055266063,
                        "val_ce_sample_weighted": 0.9857369665441841
                      },
                      "21-30": {
                        "gradient_l2": 12.506798934936523,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6013043478260869,
                        "train_loss": 4.001425177064435,
                        "val_acc": 0.6466594827586206,
                        "val_ce_original": 0.9249036757151285,
                        "val_ce_sample_weighted": 0.932273081458848
                      },
                      "81-90": {
                        "gradient_l2": 13.62881851196289,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6666032608695651,
                        "train_loss": 3.564815200608352,
                        "val_acc": 0.7002155172413793,
                        "val_ce_original": 0.8155703675746917,
                        "val_ce_sample_weighted": 0.8241838837492056
                      },
                      "91-100": {
                        "gradient_l2": 13.366182327270508,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.670570652173913,
                        "train_loss": 3.5222471302953267,
                        "val_acc": 0.6940732758620689,
                        "val_ce_original": 0.8119222939014434,
                        "val_ce_sample_weighted": 0.820724484941055
                      }
                    },
                    "selected": {
                      "gradient_l2": 11.391429901123047,
                      "learning_rate": 0.001,
                      "train_acc": 0.6646739130434782,
                      "train_loss": 3.564644159941838,
                      "val_acc": 0.7068965517241379,
                      "val_ce_original": 0.8121399442354839,
                      "val_ce_sample_weighted": 0.819853293484655
                    },
                    "selected_epoch": 84,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-D2-BNCI2014001-seed0-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.342498016357421,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.495054347826087,
                        "train_loss": 4.6956383211859345,
                        "val_acc": 0.5476293103448275,
                        "val_ce_original": 1.1126401388645173,
                        "val_ce_sample_weighted": 1.115872383528742
                      },
                      "11-20": {
                        "gradient_l2": 12.386129665374757,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6007880434782609,
                        "train_loss": 4.002525130222583,
                        "val_acc": 0.6564655172413794,
                        "val_ce_original": 0.9153119572003682,
                        "val_ce_sample_weighted": 0.9185396730899811
                      },
                      "21-30": {
                        "gradient_l2": 13.170744228363038,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6340760869565217,
                        "train_loss": 3.778065532240374,
                        "val_acc": 0.6771551724137931,
                        "val_ce_original": 0.8641941018899283,
                        "val_ce_sample_weighted": 0.8674778808807504
                      },
                      "81-90": {
                        "gradient_l2": 13.96985330581665,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7011141304347828,
                        "train_loss": 3.333755562634304,
                        "val_acc": 0.7308189655172413,
                        "val_ce_original": 0.7618668029705684,
                        "val_ce_sample_weighted": 0.7686418971111035
                      },
                      "91-100": {
                        "gradient_l2": 14.249037647247315,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7041304347826086,
                        "train_loss": 3.298865486013478,
                        "val_acc": 0.7320043103448277,
                        "val_ce_original": 0.7590535628795624,
                        "val_ce_sample_weighted": 0.7662990289515463
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.955641746520996,
                      "learning_rate": 0.001,
                      "train_acc": 0.7024456521739131,
                      "train_loss": 3.3734658463247893,
                      "val_acc": 0.7435344827586207,
                      "val_ce_original": 0.7464186529318492,
                      "val_ce_sample_weighted": 0.7545391259522274
                    },
                    "selected_epoch": 82,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-D2-BNCI2014001-seed0-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.010430002212525,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4974456521739131,
                        "train_loss": 4.644959547190831,
                        "val_acc": 0.5533405172413792,
                        "val_ce_original": 1.1064948904514313,
                        "val_ce_sample_weighted": 1.1085437854816174
                      },
                      "11-20": {
                        "gradient_l2": 12.17900505065918,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5978804347826088,
                        "train_loss": 4.002518064400245,
                        "val_acc": 0.6468749999999999,
                        "val_ce_original": 0.9297824462254841,
                        "val_ce_sample_weighted": 0.9304874985382474
                      },
                      "21-30": {
                        "gradient_l2": 13.269412612915039,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6349184782608696,
                        "train_loss": 3.7539934918798243,
                        "val_acc": 0.6743534482758621,
                        "val_ce_original": 0.8684432446956635,
                        "val_ce_sample_weighted": 0.8700622087922589
                      },
                      "81-90": {
                        "gradient_l2": 13.591454696655273,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6965489130434783,
                        "train_loss": 3.292819203590524,
                        "val_acc": 0.7279094827586208,
                        "val_ce_original": 0.751455159385999,
                        "val_ce_sample_weighted": 0.7555562107727445
                      },
                      "91-100": {
                        "gradient_l2": 13.9666109085083,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7034239130434783,
                        "train_loss": 3.24463829130962,
                        "val_acc": 0.7265086206896553,
                        "val_ce_original": 0.7467130851745606,
                        "val_ce_sample_weighted": 0.7512903778717435
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.396577835083008,
                      "learning_rate": 0.001,
                      "train_acc": 0.7105978260869565,
                      "train_loss": 3.2013266538751535,
                      "val_acc": 0.7435344827586207,
                      "val_ce_original": 0.7375023643175761,
                      "val_ce_sample_weighted": 0.7419076808567705
                    },
                    "selected_epoch": 99,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-D2-BNCI2014001-seed0-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.567190837860107,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4900271739130435,
                        "train_loss": 4.6662852981994885,
                        "val_acc": 0.5457974137931034,
                        "val_ce_original": 1.110782689253489,
                        "val_ce_sample_weighted": 1.1150520503520966
                      },
                      "11-20": {
                        "gradient_l2": 12.631903457641602,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6036684782608696,
                        "train_loss": 3.986527635722325,
                        "val_acc": 0.653125,
                        "val_ce_original": 0.9225449494520823,
                        "val_ce_sample_weighted": 0.9271033733055509
                      },
                      "21-30": {
                        "gradient_l2": 15.015538024902344,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6410597826086957,
                        "train_loss": 3.729498222367517,
                        "val_acc": 0.6863146551724137,
                        "val_ce_original": 0.8438751465082168,
                        "val_ce_sample_weighted": 0.8493909274709635
                      },
                      "81-90": {
                        "gradient_l2": 15.248747634887696,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7085326086956523,
                        "train_loss": 3.2575815513216213,
                        "val_acc": 0.7439655172413793,
                        "val_ce_original": 0.7065309490760168,
                        "val_ce_sample_weighted": 0.713573341122989
                      },
                      "91-100": {
                        "gradient_l2": 14.77282190322876,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7162499999999999,
                        "train_loss": 3.2056865038542917,
                        "val_acc": 0.7510775862068966,
                        "val_ce_original": 0.6997585133711497,
                        "val_ce_sample_weighted": 0.7066620358105363
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.976129531860352,
                      "learning_rate": 0.001,
                      "train_acc": 0.7198369565217392,
                      "train_loss": 3.1808439287646064,
                      "val_acc": 0.7629310344827587,
                      "val_ce_original": 0.689595369497935,
                      "val_ce_sample_weighted": 0.6955183744430542
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-D2-BNCI2014001-seed0-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.344858503341674,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4866847826086957,
                        "train_loss": 4.698554494463165,
                        "val_acc": 0.5302801724137931,
                        "val_ce_original": 1.1285222419102987,
                        "val_ce_sample_weighted": 1.1306855218163854
                      },
                      "11-20": {
                        "gradient_l2": 11.770890712738037,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5819021739130434,
                        "train_loss": 4.104683933997977,
                        "val_acc": 0.6260775862068965,
                        "val_ce_original": 0.9636036316553751,
                        "val_ce_sample_weighted": 0.9670686964331002
                      },
                      "21-30": {
                        "gradient_l2": 13.031101512908936,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6168478260869564,
                        "train_loss": 3.8873682708575807,
                        "val_acc": 0.6557112068965517,
                        "val_ce_original": 0.9041292051474252,
                        "val_ce_sample_weighted": 0.9084839196040712
                      },
                      "81-90": {
                        "gradient_l2": 13.380037117004395,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6820108695652174,
                        "train_loss": 3.4507836843359057,
                        "val_acc": 0.709698275862069,
                        "val_ce_original": 0.7869712974627813,
                        "val_ce_sample_weighted": 0.7945371799427887
                      },
                      "91-100": {
                        "gradient_l2": 13.504487133026123,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.686929347826087,
                        "train_loss": 3.4069332928493106,
                        "val_acc": 0.7168103448275862,
                        "val_ce_original": 0.7733734196424484,
                        "val_ce_sample_weighted": 0.7804299562141813
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.423534393310547,
                      "learning_rate": 0.001,
                      "train_acc": 0.6858695652173913,
                      "train_loss": 3.393690220240889,
                      "val_acc": 0.728448275862069,
                      "val_ce_original": 0.7632563988367717,
                      "val_ce_sample_weighted": 0.7695045738384642
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-D2-BNCI2014001-seed0-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.350459575653076,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.46573369565217393,
                        "train_loss": 4.849993245355014,
                        "val_acc": 0.5226293103448276,
                        "val_ce_original": 1.1578049846490226,
                        "val_ce_sample_weighted": 1.1602694221611682
                      },
                      "11-20": {
                        "gradient_l2": 11.37633991241455,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5634782608695652,
                        "train_loss": 4.2853805985944025,
                        "val_acc": 0.6231681034482759,
                        "val_ce_original": 0.989744147459666,
                        "val_ce_sample_weighted": 0.9938836449179156
                      },
                      "21-30": {
                        "gradient_l2": 14.625952911376952,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6022554347826088,
                        "train_loss": 4.034233828659715,
                        "val_acc": 0.647521551724138,
                        "val_ce_original": 0.9218275745709738,
                        "val_ce_sample_weighted": 0.9281357276028599
                      },
                      "81-90": {
                        "gradient_l2": 14.111993312835693,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.669836956521739,
                        "train_loss": 3.5737700848743836,
                        "val_acc": 0.7009698275862069,
                        "val_ce_original": 0.8150991080204646,
                        "val_ce_sample_weighted": 0.8234974108893296
                      },
                      "91-100": {
                        "gradient_l2": 15.351335811614991,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6770380434782608,
                        "train_loss": 3.5417172164752566,
                        "val_acc": 0.7026939655172414,
                        "val_ce_original": 0.8080230339368184,
                        "val_ce_sample_weighted": 0.8154075528013294
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.114519119262695,
                      "learning_rate": 0.001,
                      "train_acc": 0.6845108695652173,
                      "train_loss": 3.4925264078995277,
                      "val_acc": 0.7198275862068966,
                      "val_ce_original": 0.8052606324354807,
                      "val_ce_sample_weighted": 0.8116502124687721
                    },
                    "selected_epoch": 99,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-D2-BNCI2014001-seed0-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.098017311096191,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.47994565217391294,
                        "train_loss": 4.784148522081047,
                        "val_acc": 0.5229525862068966,
                        "val_ce_original": 1.1272265485922497,
                        "val_ce_sample_weighted": 1.1374425178971783
                      },
                      "11-20": {
                        "gradient_l2": 13.02181510925293,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5753804347826087,
                        "train_loss": 4.204467496789735,
                        "val_acc": 0.631896551724138,
                        "val_ce_original": 0.9552653829256693,
                        "val_ce_sample_weighted": 0.969112248461822
                      },
                      "21-30": {
                        "gradient_l2": 12.389401626586913,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6051086956521738,
                        "train_loss": 4.00058409592201,
                        "val_acc": 0.6615301724137932,
                        "val_ce_original": 0.9069975843032202,
                        "val_ce_sample_weighted": 0.9212839211883217
                      },
                      "81-90": {
                        "gradient_l2": 13.84839849472046,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6759239130434782,
                        "train_loss": 3.502112836673342,
                        "val_acc": 0.7060344827586207,
                        "val_ce_original": 0.7869725994269052,
                        "val_ce_sample_weighted": 0.800638219919698
                      },
                      "91-100": {
                        "gradient_l2": 14.552419281005859,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.681304347826087,
                        "train_loss": 3.463758935599492,
                        "val_acc": 0.7154094827586207,
                        "val_ce_original": 0.7787541349728901,
                        "val_ce_sample_weighted": 0.7924200714662157
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.090538024902344,
                      "learning_rate": 0.001,
                      "train_acc": 0.6896739130434782,
                      "train_loss": 3.4419989914729676,
                      "val_acc": 0.7349137931034483,
                      "val_ce_original": 0.7719451268513997,
                      "val_ce_sample_weighted": 0.7857059939154263
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-D2-BNCI2014001-seed4-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.529140043258668,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.48288043478260867,
                        "train_loss": 4.7694769974412585,
                        "val_acc": 0.5467672413793104,
                        "val_ce_original": 1.1136639098326366,
                        "val_ce_sample_weighted": 1.1213467357487514
                      },
                      "11-20": {
                        "gradient_l2": 13.26575403213501,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5915217391304347,
                        "train_loss": 4.130755871739881,
                        "val_acc": 0.6404094827586208,
                        "val_ce_original": 0.9346512919664385,
                        "val_ce_sample_weighted": 0.944584569026684
                      },
                      "21-30": {
                        "gradient_l2": 12.802900123596192,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6198641304347825,
                        "train_loss": 3.9320598417314985,
                        "val_acc": 0.6581896551724138,
                        "val_ce_original": 0.883757209777832,
                        "val_ce_sample_weighted": 0.8928321828102244
                      },
                      "81-90": {
                        "gradient_l2": 13.200290203094482,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6843478260869565,
                        "train_loss": 3.5217869063903544,
                        "val_acc": 0.6983836206896552,
                        "val_ce_original": 0.7764240295688312,
                        "val_ce_sample_weighted": 0.7873421357623462
                      },
                      "91-100": {
                        "gradient_l2": 14.27306671142578,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6898641304347827,
                        "train_loss": 3.486296439581904,
                        "val_acc": 0.7001077586206896,
                        "val_ce_original": 0.766532890200615,
                        "val_ce_sample_weighted": 0.7773817139452902
                      }
                    },
                    "selected": {
                      "gradient_l2": 11.073283195495605,
                      "learning_rate": 0.001,
                      "train_acc": 0.6736413043478261,
                      "train_loss": 3.567569609346061,
                      "val_acc": 0.7273706896551724,
                      "val_ce_original": 0.7783463696638743,
                      "val_ce_sample_weighted": 0.7886359044190111
                    },
                    "selected_epoch": 71,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-D2-BNCI2014001-seed4-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.06823902130127,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5088586956521739,
                        "train_loss": 4.598881923330241,
                        "val_acc": 0.5700431034482759,
                        "val_ce_original": 1.0730168894926708,
                        "val_ce_sample_weighted": 1.0791184316421378
                      },
                      "11-20": {
                        "gradient_l2": 14.021251201629639,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6161141304347826,
                        "train_loss": 3.920242733790956,
                        "val_acc": 0.6509698275862069,
                        "val_ce_original": 0.8938336046536763,
                        "val_ce_sample_weighted": 0.9009071707725523
                      },
                      "21-30": {
                        "gradient_l2": 14.834522342681884,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6432608695652173,
                        "train_loss": 3.7031303977144168,
                        "val_acc": 0.6689655172413793,
                        "val_ce_original": 0.8485022411743801,
                        "val_ce_sample_weighted": 0.8543590214745752
                      },
                      "81-90": {
                        "gradient_l2": 14.209762477874756,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7107608695652174,
                        "train_loss": 3.2546460928588075,
                        "val_acc": 0.7226293103448276,
                        "val_ce_original": 0.7327400253216425,
                        "val_ce_sample_weighted": 0.7408214805455045
                      },
                      "91-100": {
                        "gradient_l2": 16.587333297729494,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7160326086956521,
                        "train_loss": 3.2267426268807773,
                        "val_acc": 0.7259698275862069,
                        "val_ce_original": 0.7260127646724384,
                        "val_ce_sample_weighted": 0.734860497199256
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.518270492553711,
                      "learning_rate": 0.001,
                      "train_acc": 0.7078804347826086,
                      "train_loss": 3.19659725962014,
                      "val_acc": 0.7413793103448276,
                      "val_ce_original": 0.7134557505448659,
                      "val_ce_sample_weighted": 0.7239219268848156
                    },
                    "selected_epoch": 100,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-D2-BNCI2014001-seed4-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.735891199111938,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.46986413043478265,
                        "train_loss": 4.797732610538089,
                        "val_acc": 0.5337284482758621,
                        "val_ce_original": 1.1279084734121958,
                        "val_ce_sample_weighted": 1.1360941564214637
                      },
                      "11-20": {
                        "gradient_l2": 12.9219970703125,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.572554347826087,
                        "train_loss": 4.212724575914185,
                        "val_acc": 0.6173491379310345,
                        "val_ce_original": 0.9654781234264374,
                        "val_ce_sample_weighted": 0.9762438410315021
                      },
                      "21-30": {
                        "gradient_l2": 13.676303100585937,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6010326086956521,
                        "train_loss": 4.020049625840681,
                        "val_acc": 0.6372844827586206,
                        "val_ce_original": 0.9129983788728714,
                        "val_ce_sample_weighted": 0.9234097750022492
                      },
                      "81-90": {
                        "gradient_l2": 12.321989631652832,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6695652173913043,
                        "train_loss": 3.5839366226360716,
                        "val_acc": 0.6845905172413793,
                        "val_ce_original": 0.7951141168673834,
                        "val_ce_sample_weighted": 0.8083443982847806
                      },
                      "91-100": {
                        "gradient_l2": 14.96675157546997,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6758152173913043,
                        "train_loss": 3.553451156616211,
                        "val_acc": 0.6836206896551725,
                        "val_ce_original": 0.7961547080675759,
                        "val_ce_sample_weighted": 0.8092077417620297
                      }
                    },
                    "selected": {
                      "gradient_l2": 9.4275541305542,
                      "learning_rate": 0.001,
                      "train_acc": 0.6630434782608695,
                      "train_loss": 3.610235514311955,
                      "val_acc": 0.7079741379310345,
                      "val_ce_original": 0.7878439128398895,
                      "val_ce_sample_weighted": 0.8019158655199511
                    },
                    "selected_epoch": 79,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-D2-BNCI2014001-seed4-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.770327377319337,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4923641304347826,
                        "train_loss": 4.680387464473987,
                        "val_acc": 0.5602370689655173,
                        "val_ce_original": 1.094842610756556,
                        "val_ce_sample_weighted": 1.1015917815011125
                      },
                      "11-20": {
                        "gradient_l2": 14.096556377410888,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5998369565217392,
                        "train_loss": 4.040268689599531,
                        "val_acc": 0.65625,
                        "val_ce_original": 0.913535952369372,
                        "val_ce_sample_weighted": 0.9210645772259811
                      },
                      "21-30": {
                        "gradient_l2": 14.684595584869385,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6274456521739131,
                        "train_loss": 3.8293256114269125,
                        "val_acc": 0.6729525862068966,
                        "val_ce_original": 0.8639398308595021,
                        "val_ce_sample_weighted": 0.8711728696165413
                      },
                      "81-90": {
                        "gradient_l2": 14.021576881408691,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6939402173913043,
                        "train_loss": 3.376281594819036,
                        "val_acc": 0.7241379310344829,
                        "val_ce_original": 0.7484731435775757,
                        "val_ce_sample_weighted": 0.7570798118566644
                      },
                      "91-100": {
                        "gradient_l2": 15.826267910003661,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.695788043478261,
                        "train_loss": 3.361403217397887,
                        "val_acc": 0.7268318965517242,
                        "val_ce_original": 0.7388892410198847,
                        "val_ce_sample_weighted": 0.7480927388215888
                      }
                    },
                    "selected": {
                      "gradient_l2": 10.536011695861816,
                      "learning_rate": 0.001,
                      "train_acc": 0.7013586956521739,
                      "train_loss": 3.378639340400696,
                      "val_acc": 0.740301724137931,
                      "val_ce_original": 0.727284989754359,
                      "val_ce_sample_weighted": 0.7347975023861589
                    },
                    "selected_epoch": 94,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-D2-BNCI2014001-seed4-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.009227085113526,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4961413043478261,
                        "train_loss": 4.654197316745232,
                        "val_acc": 0.5501077586206897,
                        "val_ce_original": 1.0872378464539845,
                        "val_ce_sample_weighted": 1.0934405006211378
                      },
                      "11-20": {
                        "gradient_l2": 12.688980770111083,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6047010869565217,
                        "train_loss": 4.0005630040990905,
                        "val_acc": 0.6501077586206896,
                        "val_ce_original": 0.9021189580361048,
                        "val_ce_sample_weighted": 0.9093827299002942
                      },
                      "21-30": {
                        "gradient_l2": 14.647031307220459,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6326630434782609,
                        "train_loss": 3.786495955648094,
                        "val_acc": 0.6727370689655172,
                        "val_ce_original": 0.8468771954377493,
                        "val_ce_sample_weighted": 0.8534617882350396
                      },
                      "81-90": {
                        "gradient_l2": 13.067132186889648,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7021739130434783,
                        "train_loss": 3.3045616671956815,
                        "val_acc": 0.7161637931034484,
                        "val_ce_original": 0.7304656001925469,
                        "val_ce_sample_weighted": 0.7399725404278986
                      },
                      "91-100": {
                        "gradient_l2": 15.298323822021484,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.708233695652174,
                        "train_loss": 3.2695305663963845,
                        "val_acc": 0.7275862068965517,
                        "val_ce_original": 0.7157646537820498,
                        "val_ce_sample_weighted": 0.7256273891391425
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.7940092086792,
                      "learning_rate": 0.001,
                      "train_acc": 0.7119565217391305,
                      "train_loss": 3.2708457996105325,
                      "val_acc": 0.7413793103448276,
                      "val_ce_original": 0.7054763664801915,
                      "val_ce_sample_weighted": 0.713566850999306
                    },
                    "selected_epoch": 94,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-D2-BNCI2014001-seed4-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.604362678527831,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4998913043478261,
                        "train_loss": 4.635356088342339,
                        "val_acc": 0.5683189655172414,
                        "val_ce_original": 1.0738974499702452,
                        "val_ce_sample_weighted": 1.080435085296631
                      },
                      "11-20": {
                        "gradient_l2": 13.637731838226319,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6076086956521739,
                        "train_loss": 3.9801939561449244,
                        "val_acc": 0.6525862068965517,
                        "val_ce_original": 0.8792140233516694,
                        "val_ce_sample_weighted": 0.8873539795135631
                      },
                      "21-30": {
                        "gradient_l2": 15.268313598632812,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6366304347826086,
                        "train_loss": 3.753637495123107,
                        "val_acc": 0.6883620689655172,
                        "val_ce_original": 0.8129502761363983,
                        "val_ce_sample_weighted": 0.8190908049714978
                      },
                      "81-90": {
                        "gradient_l2": 15.532765197753907,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7022282608695651,
                        "train_loss": 3.2808256856326397,
                        "val_acc": 0.7392241379310345,
                        "val_ce_original": 0.6963887690504392,
                        "val_ce_sample_weighted": 0.7035849786010282
                      },
                      "91-100": {
                        "gradient_l2": 16.63076705932617,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7107880434782609,
                        "train_loss": 3.2375874063064307,
                        "val_acc": 0.7283405172413794,
                        "val_ce_original": 0.6981842506925264,
                        "val_ce_sample_weighted": 0.7065861914692254
                      }
                    },
                    "selected": {
                      "gradient_l2": 23.61083221435547,
                      "learning_rate": 0.001,
                      "train_acc": 0.6978260869565217,
                      "train_loss": 3.324594501791329,
                      "val_acc": 0.7478448275862069,
                      "val_ce_original": 0.689223837852478,
                      "val_ce_sample_weighted": 0.6955874397836882
                    },
                    "selected_epoch": 84,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-D2-BNCI2014001-seed4-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.3789701461792,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.49470108695652176,
                        "train_loss": 4.658767448211538,
                        "val_acc": 0.5387931034482759,
                        "val_ce_original": 1.0952138586839042,
                        "val_ce_sample_weighted": 1.1013659432016571
                      },
                      "11-20": {
                        "gradient_l2": 13.30540418624878,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5917663043478261,
                        "train_loss": 4.052341080945114,
                        "val_acc": 0.6276939655172413,
                        "val_ce_original": 0.9346607885758083,
                        "val_ce_sample_weighted": 0.9422858065572278
                      },
                      "21-30": {
                        "gradient_l2": 13.311541938781739,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6145108695652175,
                        "train_loss": 3.8861459066127906,
                        "val_acc": 0.6507543103448276,
                        "val_ce_original": 0.8935791907707851,
                        "val_ce_sample_weighted": 0.8999505657574227
                      },
                      "81-90": {
                        "gradient_l2": 12.552704906463623,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6852173913043479,
                        "train_loss": 3.4290120453670108,
                        "val_acc": 0.7033405172413791,
                        "val_ce_original": 0.7784652395049731,
                        "val_ce_sample_weighted": 0.7844081390520623
                      },
                      "91-100": {
                        "gradient_l2": 14.66680154800415,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6884510869565218,
                        "train_loss": 3.4170601585815694,
                        "val_acc": 0.7026939655172414,
                        "val_ce_original": 0.7723018936316172,
                        "val_ce_sample_weighted": 0.7780619349972955
                      }
                    },
                    "selected": {
                      "gradient_l2": 7.529794692993164,
                      "learning_rate": 0.001,
                      "train_acc": 0.6766304347826086,
                      "train_loss": 3.480544357464231,
                      "val_acc": 0.7176724137931034,
                      "val_ce_original": 0.7813487718502681,
                      "val_ce_sample_weighted": 0.7876112101406887
                    },
                    "selected_epoch": 79,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-D2-BNCI2014001-seed4-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 8.70316710472107,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.46611413043478256,
                        "train_loss": 4.824766776068457,
                        "val_acc": 0.5155172413793103,
                        "val_ce_original": 1.1462231548627217,
                        "val_ce_sample_weighted": 1.1532482258204753
                      },
                      "11-20": {
                        "gradient_l2": 11.305944442749023,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.565625,
                        "train_loss": 4.288906625632582,
                        "val_acc": 0.6022629310344827,
                        "val_ce_original": 0.9913206652800243,
                        "val_ce_sample_weighted": 1.0027043116503749
                      },
                      "21-30": {
                        "gradient_l2": 12.734318161010743,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.594891304347826,
                        "train_loss": 4.076152494035918,
                        "val_acc": 0.6408405172413794,
                        "val_ce_original": 0.9364947364727657,
                        "val_ce_sample_weighted": 0.9486071742814163
                      },
                      "81-90": {
                        "gradient_l2": 13.861979103088379,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6699728260869565,
                        "train_loss": 3.562245944450642,
                        "val_acc": 0.6991379310344829,
                        "val_ce_original": 0.8021523155768712,
                        "val_ce_sample_weighted": 0.8169740279173029
                      },
                      "91-100": {
                        "gradient_l2": 14.700917530059815,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6761956521739132,
                        "train_loss": 3.544908200050222,
                        "val_acc": 0.7002155172413794,
                        "val_ce_original": 0.7953623562057813,
                        "val_ce_sample_weighted": 0.8098870595981333
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.587047576904297,
                      "learning_rate": 0.001,
                      "train_acc": 0.6807065217391305,
                      "train_loss": 3.5132440328598022,
                      "val_acc": 0.7241379310344828,
                      "val_ce_original": 0.7946788350741069,
                      "val_ce_sample_weighted": 0.8080693668332594
                    },
                    "selected_epoch": 100,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-D2-BNCI2014001-seed4-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.484019041061401,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.48222826086956516,
                        "train_loss": 4.754620291446818,
                        "val_acc": 0.534051724137931,
                        "val_ce_original": 1.1204292078812919,
                        "val_ce_sample_weighted": 1.1301956698812288
                      },
                      "11-20": {
                        "gradient_l2": 13.03701057434082,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5807065217391305,
                        "train_loss": 4.150447639514661,
                        "val_acc": 0.6254310344827585,
                        "val_ce_original": 0.9629613117376964,
                        "val_ce_sample_weighted": 0.976545018368754
                      },
                      "21-30": {
                        "gradient_l2": 14.803540229797363,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6126086956521739,
                        "train_loss": 3.9417778331657933,
                        "val_acc": 0.653125,
                        "val_ce_original": 0.9077875039974849,
                        "val_ce_sample_weighted": 0.9221284493290145
                      },
                      "81-90": {
                        "gradient_l2": 15.436438655853271,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.673233695652174,
                        "train_loss": 3.472715345333363,
                        "val_acc": 0.701293103448276,
                        "val_ce_original": 0.7963619665304821,
                        "val_ce_sample_weighted": 0.8090020534293405
                      },
                      "91-100": {
                        "gradient_l2": 14.957082080841065,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6823641304347825,
                        "train_loss": 3.4491107842017863,
                        "val_acc": 0.6976293103448276,
                        "val_ce_original": 0.7960348441203434,
                        "val_ce_sample_weighted": 0.8084082022823138
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.34021282196045,
                      "learning_rate": 0.001,
                      "train_acc": 0.6701086956521739,
                      "train_loss": 3.467036280138739,
                      "val_acc": 0.7209051724137931,
                      "val_ce_original": 0.7871785561243693,
                      "val_ce_sample_weighted": 0.7993245597543388
                    },
                    "selected_epoch": 89,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed0-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.553097438812255,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.479429347826087,
                        "train_loss": 4.807226015781533,
                        "val_acc": 0.5297413793103447,
                        "val_ce_original": 1.1377576112747194,
                        "val_ce_sample_weighted": 1.1434135089660515
                      },
                      "11-20": {
                        "gradient_l2": 12.334293937683105,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5820380434782608,
                        "train_loss": 4.167764985972437,
                        "val_acc": 0.6415948275862069,
                        "val_ce_original": 0.9504997913042704,
                        "val_ce_sample_weighted": 0.9564578547559937
                      },
                      "21-30": {
                        "gradient_l2": 12.780462169647217,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6210597826086957,
                        "train_loss": 3.8965335586975365,
                        "val_acc": 0.6686422413793103,
                        "val_ce_original": 0.875560808579127,
                        "val_ce_sample_weighted": 0.8805593151470712
                      },
                      "81-90": {
                        "gradient_l2": 13.814260959625244,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6945380434782609,
                        "train_loss": 3.3682454335278478,
                        "val_acc": 0.7140086206896552,
                        "val_ce_original": 0.7561004348595939,
                        "val_ce_sample_weighted": 0.7626038148485381
                      },
                      "91-100": {
                        "gradient_l2": 14.24889678955078,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6963315217391304,
                        "train_loss": 3.338508923711448,
                        "val_acc": 0.7190732758620688,
                        "val_ce_original": 0.746341589887937,
                        "val_ce_sample_weighted": 0.7531426305400915
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.241737365722656,
                      "learning_rate": 0.001,
                      "train_acc": 0.6853260869565218,
                      "train_loss": 3.3428752175692855,
                      "val_acc": 0.7338362068965517,
                      "val_ce_original": 0.7465206940968832,
                      "val_ce_sample_weighted": 0.7499411599389438
                    },
                    "selected_epoch": 91,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed0-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.232869052886963,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.505054347826087,
                        "train_loss": 4.646402714170259,
                        "val_acc": 0.5572198275862069,
                        "val_ce_original": 1.1015417468547821,
                        "val_ce_sample_weighted": 1.1039368506135614
                      },
                      "11-20": {
                        "gradient_l2": 12.496913623809814,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6171739130434784,
                        "train_loss": 3.9375167661699755,
                        "val_acc": 0.6658405172413793,
                        "val_ce_original": 0.9027315159638724,
                        "val_ce_sample_weighted": 0.9035010235062961
                      },
                      "21-30": {
                        "gradient_l2": 14.071390151977539,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.655108695652174,
                        "train_loss": 3.6723544371539147,
                        "val_acc": 0.7150862068965518,
                        "val_ce_original": 0.8246401657660802,
                        "val_ce_sample_weighted": 0.8255833921761349
                      },
                      "81-90": {
                        "gradient_l2": 14.641419601440429,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.722554347826087,
                        "train_loss": 3.127081654811728,
                        "val_acc": 0.7640086206896551,
                        "val_ce_original": 0.699780868490537,
                        "val_ce_sample_weighted": 0.7033197729751981
                      },
                      "91-100": {
                        "gradient_l2": 14.608137798309325,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7248641304347826,
                        "train_loss": 3.0900491393845657,
                        "val_acc": 0.7589439655172414,
                        "val_ce_original": 0.7006379956007003,
                        "val_ce_sample_weighted": 0.703972923139046
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.532671928405762,
                      "learning_rate": 0.001,
                      "train_acc": 0.7116847826086956,
                      "train_loss": 3.211701245143496,
                      "val_acc": 0.7758620689655172,
                      "val_ce_original": 0.7138539890448252,
                      "val_ce_sample_weighted": 0.7175634873324427
                    },
                    "selected_epoch": 72,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed0-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.483677959442138,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4653804347826087,
                        "train_loss": 4.84813248700109,
                        "val_acc": 0.5181034482758621,
                        "val_ce_original": 1.1553332229455315,
                        "val_ce_sample_weighted": 1.1593475892626004
                      },
                      "11-20": {
                        "gradient_l2": 11.823455142974854,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5728804347826087,
                        "train_loss": 4.199851824086289,
                        "val_acc": 0.6279094827586207,
                        "val_ce_original": 0.9758564396699271,
                        "val_ce_sample_weighted": 0.9800358186508049
                      },
                      "21-30": {
                        "gradient_l2": 13.173462009429931,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6087771739130435,
                        "train_loss": 3.9510708385500415,
                        "val_acc": 0.6554956896551725,
                        "val_ce_original": 0.9117617559432982,
                        "val_ce_sample_weighted": 0.9158489913776002
                      },
                      "81-90": {
                        "gradient_l2": 13.755099010467529,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6815489130434782,
                        "train_loss": 3.4327021232966715,
                        "val_acc": 0.7098060344827586,
                        "val_ce_original": 0.7923068503538767,
                        "val_ce_sample_weighted": 0.7981963252199108
                      },
                      "91-100": {
                        "gradient_l2": 13.416611671447754,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6866032608695651,
                        "train_loss": 3.3925984534724,
                        "val_acc": 0.716594827586207,
                        "val_ce_original": 0.7887847133477529,
                        "val_ce_sample_weighted": 0.7949809294322441
                      }
                    },
                    "selected": {
                      "gradient_l2": 8.82880973815918,
                      "learning_rate": 0.001,
                      "train_acc": 0.6793478260869565,
                      "train_loss": 3.4015645076488625,
                      "val_acc": 0.7327586206896551,
                      "val_ce_original": 0.772868937253952,
                      "val_ce_sample_weighted": 0.778327372567407
                    },
                    "selected_epoch": 97,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed0-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.069325160980224,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4971467391304348,
                        "train_loss": 4.684373036335256,
                        "val_acc": 0.550323275862069,
                        "val_ce_original": 1.108646637996038,
                        "val_ce_sample_weighted": 1.1116845531710262
                      },
                      "11-20": {
                        "gradient_l2": 12.33595151901245,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6077173913043479,
                        "train_loss": 3.9826952539641276,
                        "val_acc": 0.6623922413793103,
                        "val_ce_original": 0.9045141271750132,
                        "val_ce_sample_weighted": 0.9070988235802485
                      },
                      "21-30": {
                        "gradient_l2": 13.875231456756591,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6446195652173913,
                        "train_loss": 3.722817068675469,
                        "val_acc": 0.6963362068965517,
                        "val_ce_original": 0.8387456472714743,
                        "val_ce_sample_weighted": 0.8406618683502594
                      },
                      "81-90": {
                        "gradient_l2": 15.652116394042968,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7091032608695652,
                        "train_loss": 3.2307795372502555,
                        "val_acc": 0.7398706896551723,
                        "val_ce_original": 0.7298157729705175,
                        "val_ce_sample_weighted": 0.7342421276816007
                      },
                      "91-100": {
                        "gradient_l2": 15.281436824798584,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7165217391304348,
                        "train_loss": 3.1769307070765,
                        "val_acc": 0.7419181034482758,
                        "val_ce_original": 0.7248490985234579,
                        "val_ce_sample_weighted": 0.7304271819262669
                      }
                    },
                    "selected": {
                      "gradient_l2": 11.126036643981934,
                      "learning_rate": 0.001,
                      "train_acc": 0.7105978260869565,
                      "train_loss": 3.231119497068997,
                      "val_acc": 0.7532327586206896,
                      "val_ce_original": 0.719261747598648,
                      "val_ce_sample_weighted": 0.723663841855937
                    },
                    "selected_epoch": 84,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed0-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.601907348632812,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.49703804347826097,
                        "train_loss": 4.644923312499605,
                        "val_acc": 0.5477370689655172,
                        "val_ce_original": 1.1067092959086102,
                        "val_ce_sample_weighted": 1.1085923324371205
                      },
                      "11-20": {
                        "gradient_l2": 12.624238014221191,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6016032608695652,
                        "train_loss": 3.9745703335466063,
                        "val_acc": 0.6510775862068965,
                        "val_ce_original": 0.927344439427058,
                        "val_ce_sample_weighted": 0.9272550554111086
                      },
                      "21-30": {
                        "gradient_l2": 13.247359943389892,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6452717391304347,
                        "train_loss": 3.6996433508807214,
                        "val_acc": 0.684375,
                        "val_ce_original": 0.8598741722106935,
                        "val_ce_sample_weighted": 0.8602238379675766
                      },
                      "81-90": {
                        "gradient_l2": 14.564900970458984,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7113858695652174,
                        "train_loss": 3.1478346035398284,
                        "val_acc": 0.7433189655172414,
                        "val_ce_original": 0.7267080132166545,
                        "val_ce_sample_weighted": 0.7291490955599423
                      },
                      "91-100": {
                        "gradient_l2": 13.619034385681152,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7176902173913042,
                        "train_loss": 3.1011963564774083,
                        "val_acc": 0.7425646551724139,
                        "val_ce_original": 0.7245188573996225,
                        "val_ce_sample_weighted": 0.7278657479532833
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.446181297302246,
                      "learning_rate": 0.001,
                      "train_acc": 0.7130434782608696,
                      "train_loss": 3.1164657494117476,
                      "val_acc": 0.7553879310344828,
                      "val_ce_original": 0.7038485447565714,
                      "val_ce_sample_weighted": 0.708342447363097
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed0-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.445209407806397,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4917663043478261,
                        "train_loss": 4.664467802129943,
                        "val_acc": 0.5478448275862069,
                        "val_ce_original": 1.1070743250846864,
                        "val_ce_sample_weighted": 1.1111942069283847
                      },
                      "11-20": {
                        "gradient_l2": 13.199810600280761,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6147826086956522,
                        "train_loss": 3.9342258124515928,
                        "val_acc": 0.6609913793103449,
                        "val_ce_original": 0.9048627324899039,
                        "val_ce_sample_weighted": 0.9092710912227633
                      },
                      "21-30": {
                        "gradient_l2": 15.617832946777344,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.65375,
                        "train_loss": 3.6415942352393578,
                        "val_acc": 0.7037715517241379,
                        "val_ce_original": 0.818075658082962,
                        "val_ce_sample_weighted": 0.8216441096930668
                      },
                      "81-90": {
                        "gradient_l2": 16.993825149536132,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7218478260869565,
                        "train_loss": 3.093368831585194,
                        "val_acc": 0.7401939655172414,
                        "val_ce_original": 0.6883562101920446,
                        "val_ce_sample_weighted": 0.6940919641790719
                      },
                      "91-100": {
                        "gradient_l2": 15.126998615264892,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7259782608695652,
                        "train_loss": 3.0480891762108637,
                        "val_acc": 0.7453663793103449,
                        "val_ce_original": 0.6855586916208267,
                        "val_ce_sample_weighted": 0.6910005464636046
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.1079740524292,
                      "learning_rate": 0.001,
                      "train_acc": 0.7209239130434782,
                      "train_loss": 3.030772353040761,
                      "val_acc": 0.7607758620689655,
                      "val_ce_original": 0.6717315256595612,
                      "val_ce_sample_weighted": 0.6779499886364773
                    },
                    "selected_epoch": 97,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed0-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.19562783241272,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4890760869565218,
                        "train_loss": 4.697911186464902,
                        "val_acc": 0.531573275862069,
                        "val_ce_original": 1.1260109440485637,
                        "val_ce_sample_weighted": 1.12797863421769
                      },
                      "11-20": {
                        "gradient_l2": 11.744485473632812,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5874184782608696,
                        "train_loss": 4.071429748781796,
                        "val_acc": 0.6285560344827585,
                        "val_ce_original": 0.9595349287986753,
                        "val_ce_sample_weighted": 0.961986888688186
                      },
                      "21-30": {
                        "gradient_l2": 13.469478607177734,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6260597826086955,
                        "train_loss": 3.812485573620632,
                        "val_acc": 0.66875,
                        "val_ce_original": 0.8911119059721629,
                        "val_ce_sample_weighted": 0.893773646395782
                      },
                      "81-90": {
                        "gradient_l2": 13.98292055130005,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6917934782608695,
                        "train_loss": 3.331245011707832,
                        "val_acc": 0.7210129310344827,
                        "val_ce_original": 0.7689456595977148,
                        "val_ce_sample_weighted": 0.7755935895031896
                      },
                      "91-100": {
                        "gradient_l2": 14.136497211456298,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.696304347826087,
                        "train_loss": 3.269905056213511,
                        "val_acc": 0.7289870689655172,
                        "val_ce_original": 0.7560679219166438,
                        "val_ce_sample_weighted": 0.7626203438331342
                      }
                    },
                    "selected": {
                      "gradient_l2": 10.989226341247559,
                      "learning_rate": 0.001,
                      "train_acc": 0.6875,
                      "train_loss": 3.2513860875162583,
                      "val_acc": 0.7413793103448276,
                      "val_ce_original": 0.7457200725873311,
                      "val_ce_sample_weighted": 0.7507766361894279
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed0-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.105832052230834,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.46706521739130435,
                        "train_loss": 4.8505942402214846,
                        "val_acc": 0.521551724137931,
                        "val_ce_original": 1.1555696415901184,
                        "val_ce_sample_weighted": 1.1576571244617988
                      },
                      "11-20": {
                        "gradient_l2": 11.29940128326416,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5704347826086957,
                        "train_loss": 4.266019190590957,
                        "val_acc": 0.6276939655172413,
                        "val_ce_original": 0.983111754655838,
                        "val_ce_sample_weighted": 0.9864091955382248
                      },
                      "21-30": {
                        "gradient_l2": 14.426896667480468,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6083967391304348,
                        "train_loss": 3.9728964143785936,
                        "val_acc": 0.6633620689655173,
                        "val_ce_original": 0.9070579318205516,
                        "val_ce_sample_weighted": 0.9130507734315149
                      },
                      "81-90": {
                        "gradient_l2": 14.114310836791992,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6848369565217391,
                        "train_loss": 3.4240401251562718,
                        "val_acc": 0.7189655172413794,
                        "val_ce_original": 0.7758627706766128,
                        "val_ce_sample_weighted": 0.7817489749398725
                      },
                      "91-100": {
                        "gradient_l2": 16.42103328704834,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6903804347826086,
                        "train_loss": 3.3934353220051734,
                        "val_acc": 0.7243534482758621,
                        "val_ce_original": 0.7629981362819672,
                        "val_ce_sample_weighted": 0.7688718224393909
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.317360877990723,
                      "learning_rate": 0.001,
                      "train_acc": 0.6902173913043478,
                      "train_loss": 3.387589960262693,
                      "val_acc": 0.7413793103448276,
                      "val_ce_original": 0.7532761653264364,
                      "val_ce_sample_weighted": 0.7578915480909676
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed0-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.055227375030517,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4785326086956522,
                        "train_loss": 4.778996798498878,
                        "val_acc": 0.5268318965517242,
                        "val_ce_original": 1.1224327178796134,
                        "val_ce_sample_weighted": 1.1326571425487253
                      },
                      "11-20": {
                        "gradient_l2": 13.233086395263673,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5805978260869565,
                        "train_loss": 4.162381253982413,
                        "val_acc": 0.6372844827586207,
                        "val_ce_original": 0.9424821696678796,
                        "val_ce_sample_weighted": 0.9573897299067727
                      },
                      "21-30": {
                        "gradient_l2": 12.020948028564453,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6183423913043479,
                        "train_loss": 3.896326270185668,
                        "val_acc": 0.6725215517241379,
                        "val_ce_original": 0.87591566602389,
                        "val_ce_sample_weighted": 0.8911648666036539
                      },
                      "81-90": {
                        "gradient_l2": 14.160462474822998,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6851630434782608,
                        "train_loss": 3.371269898579038,
                        "val_acc": 0.7252155172413793,
                        "val_ce_original": 0.7672432674964268,
                        "val_ce_sample_weighted": 0.7813267894859972
                      },
                      "91-100": {
                        "gradient_l2": 16.91479597091675,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.693125,
                        "train_loss": 3.325425524136116,
                        "val_acc": 0.7313577586206896,
                        "val_ce_original": 0.7630102403958638,
                        "val_ce_sample_weighted": 0.7763199383842535
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.531229972839355,
                      "learning_rate": 0.001,
                      "train_acc": 0.6964673913043479,
                      "train_loss": 3.2981036778154045,
                      "val_acc": 0.7413793103448276,
                      "val_ce_original": 0.754891699552536,
                      "val_ce_sample_weighted": 0.7678485882693323
                    },
                    "selected_epoch": 99,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed4-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.25493302345276,
                        "learning_rate": 0.
```
