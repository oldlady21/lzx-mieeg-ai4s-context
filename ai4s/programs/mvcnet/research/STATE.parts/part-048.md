# State 阅读分段 48

完整脱敏文件：`ai4s/programs/mvcnet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`093ed5a398310d9e5becd942186041c51e388fb87d426b0459019f9b9c783d1f`。UTF-8 字节范围：[23500000, 24000000) / 32954666。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
      "train_acc": 0.7953804347826087,
                      "train_loss": 2.161676922748829,
                      "val_acc": 0.7866379310344828,
                      "val_ce_original": 0.6151765386263529,
                      "val_ce_sample_weighted": 0.6337293725589226
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-F-BNCI2014001-seed13-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 31.489011573791505,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5614673913043478,
                        "train_loss": 4.129464495182037,
                        "val_acc": 0.5744612068965517,
                        "val_ce_original": 1.011365751226743,
                        "val_ce_sample_weighted": 1.0239887024821905
                      },
                      "11-20": {
                        "gradient_l2": 27.745178604125975,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6893206521739131,
                        "train_loss": 3.131141844700123,
                        "val_acc": 0.6926724137931034,
                        "val_ce_original": 0.7813394822676977,
                        "val_ce_sample_weighted": 0.797046795487404
                      },
                      "21-30": {
                        "gradient_l2": 33.440843963623045,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7243206521739131,
                        "train_loss": 2.8348374138618335,
                        "val_acc": 0.7154094827586207,
                        "val_ce_original": 0.7272778695821762,
                        "val_ce_sample_weighted": 0.740868211203608
                      },
                      "81-90": {
                        "gradient_l2": 28.179505348205566,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7971739130434783,
                        "train_loss": 2.1433799741597013,
                        "val_acc": 0.7604525862068965,
                        "val_ce_original": 0.6484553567071757,
                        "val_ce_sample_weighted": 0.6642319162087194
                      },
                      "91-100": {
                        "gradient_l2": 25.653073883056642,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8022282608695652,
                        "train_loss": 2.0942455630877927,
                        "val_acc": 0.7665948275862069,
                        "val_ce_original": 0.6399080135424933,
                        "val_ce_sample_weighted": 0.6556687788716677
                      }
                    },
                    "selected": {
                      "gradient_l2": 23.249902725219727,
                      "learning_rate": 0.001,
                      "train_acc": 0.8081521739130435,
                      "train_loss": 2.105547191767857,
                      "val_acc": 0.7780172413793104,
                      "val_ce_original": 0.6350182145833969,
                      "val_ce_sample_weighted": 0.6520246179967091
                    },
                    "selected_epoch": 99,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-F-BNCI2014001-seed13-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 34.912226867675784,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5696195652173913,
                        "train_loss": 4.061235682306618,
                        "val_acc": 0.5813577586206897,
                        "val_ce_original": 0.9905526661872864,
                        "val_ce_sample_weighted": 1.0030195883635817
                      },
                      "11-20": {
                        "gradient_l2": 30.941881370544433,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6961141304347825,
                        "train_loss": 3.078564067544608,
                        "val_acc": 0.6875,
                        "val_ce_original": 0.7672189730405807,
                        "val_ce_sample_weighted": 0.7847499651127847
                      },
                      "21-30": {
                        "gradient_l2": 31.055510139465333,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7334510869565218,
                        "train_loss": 2.7230056255028168,
                        "val_acc": 0.723706896551724,
                        "val_ce_original": 0.6971664952238401,
                        "val_ce_sample_weighted": 0.7149308536073258
                      },
                      "81-90": {
                        "gradient_l2": 30.08298454284668,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8073097826086958,
                        "train_loss": 2.030319163306006,
                        "val_acc": 0.7698275862068965,
                        "val_ce_original": 0.6041403909524282,
                        "val_ce_sample_weighted": 0.6217283552062922
                      },
                      "91-100": {
                        "gradient_l2": 27.00760898590088,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8085054347826087,
                        "train_loss": 2.008926433324814,
                        "val_acc": 0.7733836206896552,
                        "val_ce_original": 0.6099164071430763,
                        "val_ce_sample_weighted": 0.6277968879789114
                      }
                    },
                    "selected": {
                      "gradient_l2": 28.58713150024414,
                      "learning_rate": 0.001,
                      "train_acc": 0.7986413043478261,
                      "train_loss": 2.0611753381531814,
                      "val_acc": 0.7834051724137931,
                      "val_ce_original": 0.5875200654069582,
                      "val_ce_sample_weighted": 0.604169130582234
                    },
                    "selected_epoch": 86,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-F-BNCI2014001-seed13-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 32.22809352874756,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.568179347826087,
                        "train_loss": 4.117242872714996,
                        "val_acc": 0.5849137931034483,
                        "val_ce_original": 1.006353722214699,
                        "val_ce_sample_weighted": 1.021567073053327
                      },
                      "11-20": {
                        "gradient_l2": 33.99542350769043,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6810326086956522,
                        "train_loss": 3.228682698463571,
                        "val_acc": 0.6911637931034483,
                        "val_ce_original": 0.7951817137002946,
                        "val_ce_sample_weighted": 0.8143055707216262
                      },
                      "21-30": {
                        "gradient_l2": 33.00242042541504,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7152173913043478,
                        "train_loss": 2.9292990059688173,
                        "val_acc": 0.7151939655172413,
                        "val_ce_original": 0.7382284578680992,
                        "val_ce_sample_weighted": 0.7572070666942103
                      },
                      "81-90": {
                        "gradient_l2": 26.78903694152832,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7824456521739129,
                        "train_loss": 2.29010985432,
                        "val_acc": 0.7515086206896552,
                        "val_ce_original": 0.6689515378077824,
                        "val_ce_sample_weighted": 0.6863426778850885
                      },
                      "91-100": {
                        "gradient_l2": 26.76106128692627,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7848913043478262,
                        "train_loss": 2.2526898106624342,
                        "val_acc": 0.7480603448275862,
                        "val_ce_original": 0.6728536527852218,
                        "val_ce_sample_weighted": 0.6904617256902414
                      }
                    },
                    "selected": {
                      "gradient_l2": 24.648679733276367,
                      "learning_rate": 0.001,
                      "train_acc": 0.7790760869565218,
                      "train_loss": 2.2860542617995163,
                      "val_acc": 0.7629310344827587,
                      "val_ce_original": 0.6711012224356333,
                      "val_ce_sample_weighted": 0.687876610920347
                    },
                    "selected_epoch": 84,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-F-BNCI2014001-seed13-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 31.2043025970459,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5545923913043478,
                        "train_loss": 4.197663952153305,
                        "val_acc": 0.5852370689655173,
                        "val_ce_original": 1.0071494573354722,
                        "val_ce_sample_weighted": 1.0175330551533863
                      },
                      "11-20": {
                        "gradient_l2": 29.84391918182373,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6729619565217391,
                        "train_loss": 3.291805702242358,
                        "val_acc": 0.6871767241379311,
                        "val_ce_original": 0.7999572773774465,
                        "val_ce_sample_weighted": 0.8147203818477433
                      },
                      "21-30": {
                        "gradient_l2": 33.35122013092041,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7145108695652173,
                        "train_loss": 2.9372897472874873,
                        "val_acc": 0.7227370689655171,
                        "val_ce_original": 0.7380205035209656,
                        "val_ce_sample_weighted": 0.7516793466847519
                      },
                      "81-90": {
                        "gradient_l2": 28.43118209838867,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7752717391304348,
                        "train_loss": 2.317388747478353,
                        "val_acc": 0.7603448275862068,
                        "val_ce_original": 0.6665278622508048,
                        "val_ce_sample_weighted": 0.6806567083658843
                      },
                      "91-100": {
                        "gradient_l2": 26.706449890136717,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7813315217391303,
                        "train_loss": 2.2852354978692944,
                        "val_acc": 0.757866379310345,
                        "val_ce_original": 0.6688999371727307,
                        "val_ce_sample_weighted": 0.6827368874488207
                      }
                    },
                    "selected": {
                      "gradient_l2": 28.05401039123535,
                      "learning_rate": 0.001,
                      "train_acc": 0.7785326086956522,
                      "train_loss": 2.3085169237235497,
                      "val_acc": 0.7747844827586207,
                      "val_ce_original": 0.6702357172966004,
                      "val_ce_sample_weighted": 0.6838969927409599
                    },
                    "selected_epoch": 85,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-F-BNCI2014001-seed13-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 31.752086448669434,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5691032608695653,
                        "train_loss": 4.1205383720069095,
                        "val_acc": 0.5838362068965517,
                        "val_ce_original": 1.0185410487651825,
                        "val_ce_sample_weighted": 1.0202181415311222
                      },
                      "11-20": {
                        "gradient_l2": 32.92472972869873,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6839130434782609,
                        "train_loss": 3.1905844528099587,
                        "val_acc": 0.6823275862068965,
                        "val_ce_original": 0.8216146608193716,
                        "val_ce_sample_weighted": 0.8239963381454863
                      },
                      "21-30": {
                        "gradient_l2": 35.26166706085205,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7234239130434782,
                        "train_loss": 2.8565180313998257,
                        "val_acc": 0.7096982758620689,
                        "val_ce_original": 0.7651204937696457,
                        "val_ce_sample_weighted": 0.7691487258878247
                      },
                      "81-90": {
                        "gradient_l2": 29.00592975616455,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7854619565217391,
                        "train_loss": 2.224125891923904,
                        "val_acc": 0.749676724137931,
                        "val_ce_original": 0.6968978172540665,
                        "val_ce_sample_weighted": 0.701101064065407
                      },
                      "91-100": {
                        "gradient_l2": 26.297513580322267,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7920108695652175,
                        "train_loss": 2.1836592170698887,
                        "val_acc": 0.7447198275862069,
                        "val_ce_original": 0.703599560658137,
                        "val_ce_sample_weighted": 0.7082604050636292
                      }
                    },
                    "selected": {
                      "gradient_l2": 36.462303161621094,
                      "learning_rate": 0.001,
                      "train_acc": 0.7864130434782609,
                      "train_loss": 2.2591711385496733,
                      "val_acc": 0.7661637931034483,
                      "val_ce_original": 0.7077938735485076,
                      "val_ce_sample_weighted": 0.7121773732119593
                    },
                    "selected_epoch": 72,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed12-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 20.371839714050292,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5275271739130434,
                        "train_loss": 4.434744292292102,
                        "val_acc": 0.5751077586206896,
                        "val_ce_original": 1.0483422799905142,
                        "val_ce_sample_weighted": 1.0573463955829883
                      },
                      "11-20": {
                        "gradient_l2": 16.959960556030275,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6323641304347827,
                        "train_loss": 3.688680242258927,
                        "val_acc": 0.658405172413793,
                        "val_ce_original": 0.8665912383794785,
                        "val_ce_sample_weighted": 0.8800137973037259
                      },
                      "21-30": {
                        "gradient_l2": 20.54292392730713,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6702445652173912,
                        "train_loss": 3.408305611692626,
                        "val_acc": 0.6982758620689655,
                        "val_ce_original": 0.7917643153667451,
                        "val_ce_sample_weighted": 0.8070057074571478
                      },
                      "81-90": {
                        "gradient_l2": 21.37823705673218,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7267119565217393,
                        "train_loss": 2.8906152347038527,
                        "val_acc": 0.7282327586206897,
                        "val_ce_original": 0.7056394053498904,
                        "val_ce_sample_weighted": 0.7233035892761986
                      },
                      "91-100": {
                        "gradient_l2": 18.907080936431885,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7289130434782608,
                        "train_loss": 2.8534356719460985,
                        "val_acc": 0.7326508620689656,
                        "val_ce_original": 0.6914573388298353,
                        "val_ce_sample_weighted": 0.7095594093203543
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.27877426147461,
                      "learning_rate": 0.001,
                      "train_acc": 0.7269021739130435,
                      "train_loss": 2.9178066376982064,
                      "val_acc": 0.75,
                      "val_ce_original": 0.6985890825589498,
                      "val_ce_sample_weighted": 0.715628967202943
                    },
                    "selected_epoch": 80,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed12-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.485491275787354,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5482336956521738,
                        "train_loss": 4.295437031778795,
                        "val_acc": 0.5891163793103449,
                        "val_ce_original": 1.0159734169642132,
                        "val_ce_sample_weighted": 1.0241066628489
                      },
                      "11-20": {
                        "gradient_l2": 17.997479248046876,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6643478260869564,
                        "train_loss": 3.4717386866437976,
                        "val_acc": 0.6878232758620689,
                        "val_ce_original": 0.8144471289714177,
                        "val_ce_sample_weighted": 0.8266589080465252
                      },
                      "21-30": {
                        "gradient_l2": 21.40443649291992,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6947554347826086,
                        "train_loss": 3.2174359177720957,
                        "val_acc": 0.7224137931034483,
                        "val_ce_original": 0.7406414675712586,
                        "val_ce_sample_weighted": 0.7540990717452148
                      },
                      "81-90": {
                        "gradient_l2": 20.759645462036133,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7537228260869565,
                        "train_loss": 2.6635879623478855,
                        "val_acc": 0.7698275862068966,
                        "val_ce_original": 0.630820528169473,
                        "val_ce_sample_weighted": 0.6468109331768135
                      },
                      "91-100": {
                        "gradient_l2": 19.45721845626831,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7559239130434782,
                        "train_loss": 2.6211206296394614,
                        "val_acc": 0.7695043103448276,
                        "val_ce_original": 0.627867254714171,
                        "val_ce_sample_weighted": 0.6440487705941857
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.233753204345703,
                      "learning_rate": 0.001,
                      "train_acc": 0.7565217391304347,
                      "train_loss": 2.631690306910153,
                      "val_acc": 0.7790948275862069,
                      "val_ce_original": 0.6116942971944809,
                      "val_ce_sample_weighted": 0.6278545234737725
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed12-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.433180046081542,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5130163043478261,
                        "train_loss": 4.501288015266944,
                        "val_acc": 0.5521551724137931,
                        "val_ce_original": 1.077340632677078,
                        "val_ce_sample_weighted": 1.0860287890352052
                      },
                      "11-20": {
                        "gradient_l2": 16.785692977905274,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6207336956521738,
                        "train_loss": 3.7793973507552314,
                        "val_acc": 0.6375,
                        "val_ce_original": 0.9083598303794862,
                        "val_ce_sample_weighted": 0.9216663977195477
                      },
                      "21-30": {
                        "gradient_l2": 21.32981357574463,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6528260869565218,
                        "train_loss": 3.529154542396809,
                        "val_acc": 0.6752155172413794,
                        "val_ce_original": 0.8361165557305019,
                        "val_ce_sample_weighted": 0.8516620248556137
                      },
                      "81-90": {
                        "gradient_l2": 18.19245080947876,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7139130434782609,
                        "train_loss": 2.994522441666702,
                        "val_acc": 0.710021551724138,
                        "val_ce_original": 0.7454991468787193,
                        "val_ce_sample_weighted": 0.7628234587352852
                      },
                      "91-100": {
                        "gradient_l2": 18.69856243133545,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7164402173913044,
                        "train_loss": 2.945863635375582,
                        "val_acc": 0.7113146551724139,
                        "val_ce_original": 0.7394496633609136,
                        "val_ce_sample_weighted": 0.7571314277320073
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.01652717590332,
                      "learning_rate": 0.001,
                      "train_acc": 0.7233695652173913,
                      "train_loss": 2.9486508163912544,
                      "val_acc": 0.7306034482758621,
                      "val_ce_original": 0.7308042744795481,
                      "val_ce_sample_weighted": 0.7503972875660864
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed12-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.30129623413086,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5470652173913044,
                        "train_loss": 4.316487597597056,
                        "val_acc": 0.5885775862068965,
                        "val_ce_original": 1.0244087918599445,
                        "val_ce_sample_weighted": 1.0322326806084863
                      },
                      "11-20": {
                        "gradient_l2": 18.026999378204344,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6563315217391303,
                        "train_loss": 3.516708509675387,
                        "val_acc": 0.684375,
                        "val_ce_original": 0.8266538908084234,
                        "val_ce_sample_weighted": 0.8383205963619824
                      },
                      "21-30": {
                        "gradient_l2": 22.16747589111328,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6884782608695652,
                        "train_loss": 3.262825659225727,
                        "val_acc": 0.7176724137931034,
                        "val_ce_original": 0.7601631931463878,
                        "val_ce_sample_weighted": 0.7741937103970298
                      },
                      "81-90": {
                        "gradient_l2": 19.007979774475096,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7405434782608695,
                        "train_loss": 2.781548839396444,
                        "val_acc": 0.7489224137931034,
                        "val_ce_original": 0.675930689672629,
                        "val_ce_sample_weighted": 0.6936904442207567
                      },
                      "91-100": {
                        "gradient_l2": 17.433578395843504,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7448369565217391,
                        "train_loss": 2.7375257763369327,
                        "val_acc": 0.7419181034482759,
                        "val_ce_original": 0.6784731166561445,
                        "val_ce_sample_weighted": 0.6960875251683696
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.42564582824707,
                      "learning_rate": 0.001,
                      "train_acc": 0.7350543478260869,
                      "train_loss": 2.7900016102297553,
                      "val_acc": 0.7629310344827587,
                      "val_ce_original": 0.6728625913461049,
                      "val_ce_sample_weighted": 0.690203685185005
                    },
                    "selected_epoch": 86,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed12-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.65737066268921,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5415489130434783,
                        "train_loss": 4.325509158907265,
                        "val_acc": 0.5860991379310344,
                        "val_ce_original": 1.0214767197767893,
                        "val_ce_sample_weighted": 1.0314200226602883
                      },
                      "11-20": {
                        "gradient_l2": 17.525254726409912,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6521467391304349,
                        "train_loss": 3.5632149326390232,
                        "val_acc": 0.6744612068965518,
                        "val_ce_original": 0.8427754096190135,
                        "val_ce_sample_weighted": 0.8568937296497412
                      },
                      "21-30": {
                        "gradient_l2": 22.332758712768555,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6828804347826086,
                        "train_loss": 3.3097492246792237,
                        "val_acc": 0.7122844827586207,
                        "val_ce_original": 0.770870201388995,
                        "val_ce_sample_weighted": 0.7870789636825694
                      },
                      "81-90": {
                        "gradient_l2": 20.2175950050354,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7412228260869566,
                        "train_loss": 2.7694540537636856,
                        "val_acc": 0.7488146551724137,
                        "val_ce_original": 0.6770304341117541,
                        "val_ce_sample_weighted": 0.6941733742068554
                      },
                      "91-100": {
                        "gradient_l2": 18.321710300445556,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7484239130434782,
                        "train_loss": 2.704012046394677,
                        "val_acc": 0.7524784482758621,
                        "val_ce_original": 0.6674410043656827,
                        "val_ce_sample_weighted": 0.6849875553157823
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.205145835876465,
                      "learning_rate": 0.001,
                      "train_acc": 0.75625,
                      "train_loss": 2.719064543987143,
                      "val_acc": 0.7586206896551724,
                      "val_ce_original": 0.6618082513411839,
                      "val_ce_sample_weighted": 0.678734903191698
                    },
                    "selected_epoch": 96,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed12-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.082851505279542,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5429891304347827,
                        "train_loss": 4.3034531334350845,
                        "val_acc": 0.5910560344827587,
                        "val_ce_original": 1.0299413939317068,
                        "val_ce_sample_weighted": 1.0381418867357848
                      },
                      "11-20": {
                        "gradient_l2": 19.223078346252443,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6551086956521739,
                        "train_loss": 3.487501552187163,
                        "val_acc": 0.678771551724138,
                        "val_ce_original": 0.8325893914699554,
                        "val_ce_sample_weighted": 0.8453230230972684
                      },
                      "21-30": {
                        "gradient_l2": 23.021994209289552,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6914673913043479,
                        "train_loss": 3.206374729090723,
                        "val_acc": 0.716594827586207,
                        "val_ce_original": 0.7556790600220362,
                        "val_ce_sample_weighted": 0.7701947958304964
                      },
                      "81-90": {
                        "gradient_l2": 19.12645721435547,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7523641304347826,
                        "train_loss": 2.631303695358079,
                        "val_acc": 0.7579741379310344,
                        "val_ce_original": 0.6451693176229796,
                        "val_ce_sample_weighted": 0.6612026186338787
                      },
                      "91-100": {
                        "gradient_l2": 18.054906177520753,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7579619565217391,
                        "train_loss": 2.5872941789955926,
                        "val_acc": 0.75625,
                        "val_ce_original": 0.6470712754130362,
                        "val_ce_sample_weighted": 0.6630248957153023
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.484333038330078,
                      "learning_rate": 0.001,
                      "train_acc": 0.7576086956521739,
                      "train_loss": 2.6176902343486916,
                      "val_acc": 0.7747844827586207,
                      "val_ce_original": 0.6317479153474171,
                      "val_ce_sample_weighted": 0.6474056829666269
                    },
                    "selected_epoch": 87,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed12-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.255517864227294,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5353260869565217,
                        "train_loss": 4.38325969474069,
                        "val_acc": 0.5723060344827586,
                        "val_ce_original": 1.0443265422185262,
                        "val_ce_sample_weighted": 1.0534745880242053
                      },
                      "11-20": {
                        "gradient_l2": 17.016952133178712,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6391304347826087,
                        "train_loss": 3.64451957036709,
                        "val_acc": 0.6603448275862067,
                        "val_ce_original": 0.8673719970385234,
                        "val_ce_sample_weighted": 0.8804630501516935
                      },
                      "21-30": {
                        "gradient_l2": 23.1071720123291,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6688858695652175,
                        "train_loss": 3.4030643533016076,
                        "val_acc": 0.6886853448275863,
                        "val_ce_original": 0.8083714032173157,
                        "val_ce_sample_weighted": 0.8226776471425747
                      },
                      "81-90": {
                        "gradient_l2": 18.533834552764894,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7232608695652173,
                        "train_loss": 2.897849546629807,
                        "val_acc": 0.7248922413793104,
                        "val_ce_original": 0.7115569803118706,
                        "val_ce_sample_weighted": 0.7290155056735564
                      },
                      "91-100": {
                        "gradient_l2": 18.8764440536499,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.732554347826087,
                        "train_loss": 2.8438888874547232,
                        "val_acc": 0.7216594827586207,
                        "val_ce_original": 0.7100692119201024,
                        "val_ce_sample_weighted": 0.7280852202711433
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.09085464477539,
                      "learning_rate": 0.001,
                      "train_acc": 0.7252717391304347,
                      "train_loss": 2.876388401820742,
                      "val_acc": 0.7392241379310345,
                      "val_ce_original": 0.7043467909097672,
                      "val_ce_sample_weighted": 0.7211512620079106
                    },
                    "selected_epoch": 88,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed12-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.5601900100708,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.519320652173913,
                        "train_loss": 4.482301884273002,
                        "val_acc": 0.5580818965517241,
                        "val_ce_original": 1.0723920706907908,
                        "val_ce_sample_weighted": 1.0805619091823184
                      },
                      "11-20": {
                        "gradient_l2": 17.560868072509766,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6254891304347825,
                        "train_loss": 3.751546952231177,
                        "val_acc": 0.6512931034482758,
                        "val_ce_original": 0.8966108477115631,
                        "val_ce_sample_weighted": 0.9082612146591318
                      },
                      "21-30": {
                        "gradient_l2": 21.390011405944826,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6541032608695653,
                        "train_loss": 3.525435415218616,
                        "val_acc": 0.6793103448275862,
                        "val_ce_original": 0.8443464553356173,
                        "val_ce_sample_weighted": 0.8578914625891324
                      },
                      "81-90": {
                        "gradient_l2": 19.113281440734863,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7234782608695652,
                        "train_loss": 2.959144024602298,
                        "val_acc": 0.7326508620689655,
                        "val_ce_original": 0.7236493007342021,
                        "val_ce_sample_weighted": 0.7402362105147593
                      },
                      "91-100": {
                        "gradient_l2": 17.961306667327882,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7278532608695651,
                        "train_loss": 2.886153042933037,
                        "val_acc": 0.7297413793103449,
                        "val_ce_original": 0.7187683028976122,
                        "val_ce_sample_weighted": 0.7360148823980628
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.11211585998535,
                      "learning_rate": 0.001,
                      "train_acc": 0.7350543478260869,
                      "train_loss": 2.8325761803265275,
                      "val_acc": 0.7435344827586207,
                      "val_ce_original": 0.7049922674894333,
                      "val_ce_sample_weighted": 0.7221931234515947
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed12-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 18.889857864379884,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5271195652173913,
                        "train_loss": 4.418689534993007,
                        "val_acc": 0.5760775862068965,
                        "val_ce_original": 1.0586964662869771,
                        "val_ce_sample_weighted": 1.065433209928973
                      },
                      "11-20": {
                        "gradient_l2": 18.66086616516113,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6412228260869565,
                        "train_loss": 3.6311605317839266,
                        "val_acc": 0.6617456896551724,
                        "val_ce_original": 0.8769714546203613,
                        "val_ce_sample_weighted": 0.8855759291813292
                      },
                      "21-30": {
                        "gradient_l2": 22.182751846313476,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6661141304347826,
                        "train_loss": 3.426479158319276,
                        "val_acc": 0.6735991379310347,
                        "val_ce_original": 0.8355924733479817,
                        "val_ce_sample_weighted": 0.8415463712708704
                      },
                      "81-90": {
                        "gradient_l2": 19.862552452087403,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7269021739130435,
                        "train_loss": 2.8981551147740463,
                        "val_acc": 0.7120689655172414,
                        "val_ce_original": 0.7681184868017833,
                        "val_ce_sample_weighted": 0.7712720515399144
                      },
                      "91-100": {
                        "gradient_l2": 20.997367477416994,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7333695652173913,
                        "train_loss": 2.838822941327917,
                        "val_acc": 0.7135775862068965,
                        "val_ce_original": 0.7611345517635345,
                        "val_ce_sample_weighted": 0.7654098512797519
                      }
                    },
                    "selected": {
                      "gradient_l2": 27.099716186523438,
                      "learning_rate": 0.001,
                      "train_acc": 0.7195652173913043,
                      "train_loss": 2.8651741763641096,
                      "val_acc": 0.7295258620689655,
                      "val_ce_original": 0.7524280667304992,
                      "val_ce_sample_weighted": 0.7581370144054808
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed13-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 19.90284481048584,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5294021739130435,
                        "train_loss": 4.429763531273809,
                        "val_acc": 0.5761853448275863,
                        "val_ce_original": 1.035541561047236,
                        "val_ce_sample_weighted": 1.0454710483551026
                      },
                      "11-20": {
                        "gradient_l2": 19.167406463623045,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6397826086956522,
                        "train_loss": 3.663196718281713,
                        "val_acc": 0.6780172413793103,
                        "val_ce_original": 0.8316173485914866,
                        "val_ce_sample_weighted": 0.84565491419414
                      },
                      "21-30": {
                        "gradient_l2": 21.43980188369751,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6671195652173914,
                        "train_loss": 3.4311735412170146,
                        "val_acc": 0.7004310344827587,
                        "val_ce_original": 0.785938136180242,
                        "val_ce_sample_weighted": 0.8003402820948896
                      },
                      "81-90": {
                        "gradient_l2": 19.856263065338133,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7216847826086956,
                        "train_loss": 2.9125382830356736,
                        "val_acc": 0.7456896551724138,
                        "val_ce_original": 0.6921622933944067,
                        "val_ce_sample_weighted": 0.7089299598644521
                      },
                      "91-100": {
                        "gradient_l2": 19.35099401473999,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7296467391304347,
                        "train_loss": 2.8792811451287106,
                        "val_acc": 0.7550646551724138,
                        "val_ce_original": 0.6848102323214214,
                        "val_ce_sample_weighted": 0.7019542212116308
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.814897537231445,
                      "learning_rate": 0.001,
                      "train_acc": 0.7355978260869566,
                      "train_loss": 2.9227363857729682,
                      "val_acc": 0.7661637931034483,
                      "val_ce_original": 0.6836523373921712,
                      "val_ce_sample_weighted": 0.7014065703441357
                    },
                    "selected_epoch": 94,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed13-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 19.27118139266968,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5425543478260869,
                        "train_loss": 4.351448664583009,
                        "val_acc": 0.5891163793103449,
                        "val_ce_original": 1.015865590572357,
                        "val_ce_sample_weighted": 1.0250184799062796
                      },
                      "11-20": {
                        "gradient_l2": 18.363435173034667,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6568750000000001,
                        "train_loss": 3.5177428997796163,
                        "val_acc": 0.6964439655172414,
                        "val_ce_original": 0.7927003206809362,
                        "val_ce_sample_weighted": 0.8060029448106372
                      },
                      "21-30": {
                        "gradient_l2": 19.930343532562254,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6919021739130435,
                        "train_loss": 3.2565084177872228,
                        "val_acc": 0.7086206896551723,
                        "val_ce_original": 0.7376163876056671,
                        "val_ce_sample_weighted": 0.7511729924843229
                      },
                      "81-90": {
                        "gradient_l2": 19.75477514266968,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.748804347826087,
                        "train_loss": 2.7069982372481247,
                        "val_acc": 0.7739224137931033,
                        "val_ce_original": 0.6407884189486504,
                        "val_ce_sample_weighted": 0.654784843993598
                      },
                      "91-100": {
                        "gradient_l2": 18.692702865600587,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7544293478260868,
                        "train_loss": 2.6625488885517776,
                        "val_acc": 0.7727370689655173,
                        "val_ce_original": 0.6351331642270088,
                        "val_ce_sample_weighted": 0.6487781962957876
                      }
                    },
                    "selected": {
                      "gradient_l2": 21.388507843017578,
                      "learning_rate": 0.001,
                      "train_acc": 0.753804347826087,
                      "train_loss": 2.6972701138463515,
                      "val_acc": 0.7844827586206896,
                      "val_ce_original": 0.6244997094074886,
                      "val_ce_sample_weighted": 0.6389449901621918
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed13-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.13827590942383,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5130706521739131,
                        "train_loss": 4.526975469342593,
                        "val_acc": 0.5512931034482758,
                        "val_ce_original": 1.069435158173243,
                        "val_ce_sample_weighted": 1.0793844042153196
                      },
                      "11-20": {
                        "gradient_l2": 19.239544773101805,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6210054347826087,
                        "train_loss": 3.7830259183357504,
                        "val_acc": 0.6678879310344827,
                        "val_ce_original": 0.862494909564654,
                        "val_ce_sample_weighted": 0.877523618319939
                      },
                      "21-30": {
                        "gradient_l2": 18.937531852722167,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6565760869565217,
                        "train_loss": 3.5343103318378843,
                        "val_acc": 0.675646551724138,
                        "val_ce_original": 0.8138249206542969,
                        "val_ce_sample_weighted": 0.8296735139756366
                      },
                      "81-90": {
                        "gradient_l2": 19.912397956848146,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7143478260869566,
                        "train_loss": 2.9824060620932746,
                        "val_acc": 0.730926724137931,
                        "val_ce_original": 0.7165515665213267,
                        "val_ce_sample_weighted": 0.7357970716624426
                      },
                      "91-100": {
                        "gradient_l2": 18.682733917236327,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7216847826086956,
                        "train_loss": 2.9425735039957637,
                        "val_acc": 0.7311422413793103,
                        "val_ce_original": 0.7108000536759695,
                        "val_ce_sample_weighted": 0.729840625154561
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.71411895751953,
                      "learning_rate": 0.001,
                      "train_acc": 0.7171195652173913,
                      "train_loss": 2.9606531159631135,
                      "val_acc": 0.7413793103448276,
                      "val_ce_original": 0.7141516864299774,
                      "val_ce_sample_weighted": 0.7338168405253311
                    },
                    "selected_epoch": 92,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed13-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.093599605560303,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5321739130434783,
                        "train_loss": 4.404133064993497,
                        "val_acc": 0.5761853448275863,
                        "val_ce_original": 1.0367683136463164,
                        "val_ce_sample_weighted": 1.0466807716879352
                      },
                      "11-20": {
                        "gradient_l2": 17.68496780395508,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6509239130434783,
                        "train_loss": 3.586575838615154,
                        "val_acc": 0.6883620689655171,
                        "val_ce_original": 0.8231083033482234,
                        "val_ce_sample_weighted": 0.8367203309618194
                      },
                      "21-30": {
                        "gradient_l2": 20.651136112213134,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6804891304347825,
                        "train_loss": 3.3307314095825986,
                        "val_acc": 0.706573275862069,
                        "val_ce_original": 0.7667382568120957,
                        "val_ce_sample_weighted": 0.7808468065385161
                      },
                      "81-90": {
                        "gradient_l2": 20.328249740600587,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7390489130434783,
                        "train_loss": 2.7876483896683,
                        "val_acc": 0.7517241379310345,
                        "val_ce_original": 0.6623512441913286,
                        "val_ce_sample_weighted": 0.678125811291152
                      },
                      "91-100": {
                        "gradient_l2": 21.862701892852783,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7439130434782608,
                        "train_loss": 2.7422983418250904,
                        "val_acc": 0.753771551724138,
                        "val_ce_original": 0.6602784701188404,
                        "val_ce_sample_weighted": 0.6761015654637896
                      }
                    },
                    "selected": {
                      "gradient_l2": 24.281251907348633,
                      "learning_rate": 0.001,
                      "train_acc": 0.7494565217391305,
                      "train_loss": 2.7589847466041304,
                      "val_acc": 0.7650862068965517,
                      "val_ce_original": 0.6582739949226379,
                      "val_ce_sample_weighted": 0.6734332236750372
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed13-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.55210361480713,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5286684782608695,
                        "train_loss": 4.41952113940798,
                        "val_acc": 0.5683189655172415,
                        "val_ce_original": 1.0385248613357543,
                        "val_ce_sample_weighted": 1.0482382139255262
                      },
                      "11-20": {
                        "gradient_l2": 17.187553691864014,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6445923913043478,
                        "train_loss": 3.6198807934234885,
                        "val_acc": 0.6921336206896551,
                        "val_ce_original": 0.8202560194333394,
                        "val_ce_sample_weighted": 0.8342557375801022
                      },
                      "21-30": {
                        "gradient_l2": 20.121260738372804,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6775271739130435,
                        "train_loss": 3.3549384384319696,
                        "val_acc": 0.7054956896551724,
                        "val_ce_original": 0.7629509784777959,
                        "val_ce_sample_weighted": 0.7776479841306292
                      },
                      "81-90": {
                        "gradient_l2": 19.818023204803467,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7396739130434782,
                        "train_loss": 2.767883499942977,
                        "val_acc": 0.7510775862068966,
                        "val_ce_original": 0.6658112446467082,
                        "val_ce_sample_weighted": 0.6826090371814266
                      },
                      "91-100": {
                        "gradient_l2": 19.114337348937987,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7491576086956522,
                        "train_loss": 2.7121342658996586,
                        "val_acc": 0.7560344827586206,
                        "val_ce_original": 0.6587839955091477,
                        "val_ce_sample_weighted": 0.6752803507550009
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.877692222595215,
                      "learning_rate": 0.001,
                      "train_acc": 0.7426630434782608,
                      "train_loss": 2.7320353779299507,
                      "val_acc": 0.7693965517241379,
                      "val_ce_original": 0.6424745400746663,
                      "val_ce_sample_weighted": 0.6594074913140001
                    },
                    "selected_epoch": 94,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed13-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 20.221557712554933,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5439402173913044,
                        "train_loss": 4.32303045371483,
                        "val_acc": 0.5838362068965517,
                        "val_ce_original": 1.008072491288185,
                        "val_ce_sample_weighted": 1.0182845283171227
                      },
                      "11-20": {
                        "gradient_l2": 18.952779960632324,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6571739130434783,
                        "train_loss": 3.5059057823542887,
                        "val_acc": 0.6885775862068966,
                        "val_ce_original": 0.796943643093109,
                        "val_ce_sample_weighted": 0.8114918437497369
                      },
                      "21-30": {
                        "gradient_l2": 20.7644401550293,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6904347826086956,
                        "train_loss": 3.215869216261239,
                        "val_acc": 0.7120689655172414,
                        "val_ce_original": 0.7241908842325211,
                        "val_ce_sample_weighted": 0.7392912332353921
                      },
                      "81-90": {
                        "gradient_l2": 20.390517807006837,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7534782608695652,
                        "train_loss": 2.610209903840361,
                        "val_acc": 0.7641163793103448,
                        "val_ce_original": 0.6087901669740677,
                        "val_ce_sample_weighted": 0.6234785569125207
                      },
                      "91-100": {
                        "gradient_l2": 22.686324214935304,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7589673913043479,
                        "train_loss": 2.5652029249174837,
                        "val_acc": 0.763146551724138,
                        "val_ce_original": 0.6085475754737855,
                        "val_ce_sample_weighted": 0.6231707815466256
                      }
                    },
                    "selected": {
                      "gradient_l2": 25.664966583251953,
                      "learning_rate": 0.001,
                      "train_acc": 0.7625,
                      "train_loss": 2.572965909694803,
                      "val_acc": 0.7769396551724138,
                      "val_ce_original": 0.5892381678024928,
                      "val_ce_sample_weighted": 0.6032957193152658
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed13-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.79145755767822,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5233423913043478,
                        "train_loss": 4.449938763421157,
                        "val_acc": 0.5592672413793103,
                        "val_ce_original": 1.0483124657471976,
                        "val_ce_sample_weighted": 1.0578594442071585
                      },
                      "11-20": {
                        "gradient_l2": 21.04542293548584,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6313858695652174,
                        "train_loss": 3.7148209362194455,
                        "val_acc": 0.6669181034482758,
                        "val_ce_original": 0.8564045995473863,
                        "val_ce_sample_weighted": 0.871170933390486
                      },
                      "21-30": {
                        "gradient_l2": 18.92378463745117,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6616576086956522,
                        "train_loss": 3.460787191884271,
                        "val_acc": 0.6876077586206896,
                        "val_ce_original": 0.8043687917788823,
                        "val_ce_sample_weighted": 0.8195729293699922
                      },
                      "81-90": {
                        "gradient_l2": 18.10031929016113,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7264945652173913,
                        "train_loss": 2.888681538557184,
                        "val_acc": 0.7346982758620689,
                        "val_ce_original": 0.7117140087485314,
                        "val_ce_sample_weighted": 0.7299191874162905
                      },
                      "91-100": {
                        "gradient_l2": 19.14510660171509,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7315217391304348,
                        "train_loss": 2.836134650583925,
                        "val_acc": 0.7348060344827585,
                        "val_ce_original": 0.7115445837378502,
                        "val_ce_sample_weighted": 0.7300779513757802
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.16842269897461,
                      "learning_rate": 0.001,
                      "train_acc": 0.7277173913043479,
                      "train_loss": 2.806877485637007,
                      "val_acc": 0.75,
                      "val_ce_original": 0.7030272265275319,
                      "val_ce_sample_weighted": 0.7217042569456429
                    },
                    "selected_epoch": 100,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed13-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.021078491210936,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5115217391304347,
                        "train_loss": 4.547682663078966,
                        "val_acc": 0.5524784482758621,
                        "val_ce_original": 1.0721498390038806,
                        "val_ce_sample_weighted": 1.0814288589461094
                      },
                      "11-20": {
                        "gradient_l2": 18.934753227233887,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6233423913043479,
                        "train_loss": 3.7956608653068544,
                        "val_acc": 0.6630387931034482,
                        "val_ce_original": 0.8775714049736658,
                        "val_ce_sample_weighted": 0.8912350916656955
                      },
                      "21-30": {
                        "gradient_l2": 19.82801685333252,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6552989130434782,
                        "train_loss": 3.5563364493435827,
                        "val_acc": 0.6876077586206897,
                        "val_ce_original": 0.822486388484637,
                        "val_ce_sample_weighted": 0.8366314820174514
                      },
                      "81-90": {
                        "gradient_l2": 19.400502395629882,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7188586956521739,
                        "train_loss": 2.994950887252544,
                        "val_acc": 0.7348060344827586,
                        "val_ce_original": 0.7223918221394221,
                        "val_ce_sample_weighted": 0.7381315805788697
                      },
                      "91-100": {
                        "gradient_l2": 19.8684401512146,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7227445652173913,
                        "train_loss": 2.9321875021375456,
                        "val_acc": 0.7398706896551724,
                        "val_ce_original": 0.7082774786154429,
                        "val_ce_sample_weighted": 0.7245214929868434
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.586410522460938,
                      "learning_rate": 0.001,
                      "train_acc": 0.7195652173913043,
                      "train_loss": 2.9398882717921815,
                      "val_acc": 0.7543103448275862,
                      "val_ce_original": 0.7021595557530721,
                      "val_ce_sample_weighted": 0.717659187727961
                    },
                    "selected_epoch": 92,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed13-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 18.211963844299316,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5267663043478261,
                        "train_loss": 4.450746037631199,
                        "val_acc": 0.5730603448275862,
                        "val_ce_original": 1.0534948821862538,
                        "val_ce_sample_weighted": 1.060898309740527
                      },
                      "11-20": {
                        "gradient_l2": 18.827198028564453,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6287228260869566,
                        "train_loss": 3.7254951234521534,
                        "val_acc": 0.6661637931034482,
                        "val_ce_original": 0.8660015114148459,
                        "val_ce_sample_weighted": 0.8757410392679018
                      },
                      "21-30": {
                        "gradient_l2": 20.358994579315187,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6608967391304348,
                        "train_loss": 3.4804627167767492,
                        "val_acc": 0.6953663793103448,
                        "val_ce_original": 0.8035898244380952,
                        "val_ce_sample_weighted": 0.8134518900821949
                      },
                      "81-90": {
                        "gradient_l2": 21.391643142700197,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.721929347826087,
                        "train_loss": 2.918312134413884,
                        "val_acc": 0.7228448275862068,
                        "val_ce_original": 0.726702674428622,
                        "val_ce_sample_weighted": 0.7370138169362628
                      },
                      "91-100": {
                        "gradient_l2": 20.492293930053712,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7302989130434783,
                        "train_loss": 2.850939046514445,
                        "val_acc": 0.7254310344827586,
                        "val_ce_original": 0.7194263329108556,
                        "val_ce_sample_weighted": 0.7299939449491172
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.920683860778809,
                      "learning_rate": 0.001,
                      "train_acc": 0.7277173913043479,
                      "train_loss": 2.8766597550490807,
                      "val_acc": 0.7456896551724138,
                      "val_ce_original": 0.6990467349688212,
                      "val_ce_sample_weighted": 0.7096816383559128
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed12-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 29.204991722106932,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5667119565217391,
                        "train_loss": 4.115562602569318,
                        "val_acc": 0.591271551724138,
                        "val_ce_original": 0.989788119395574,
                        "val_ce_sample_weighted": 0.9990616810732874
                      },
                      "11-20": {
                        "gradient_l2": 28.83239154815674,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6779347826086956,
                        "train_loss": 3.2568410207485328,
                        "val_acc": 0.6840517241379309,
                        "val_ce_original": 0.8030811721086503,
                        "val_ce_sample_weighted": 0.814525525837109
                      },
                      "21-30": {
                        "gradient_l2": 29.90925064086914,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7132608695652174,
                        "train_loss": 2.954451420389373,
                        "val_acc": 0.7105603448275862,
                        "val_ce_original": 0.73828786333402,
                        "val_ce_sample_weighted": 0.7498920651345419
                      },
                      "81-90": {
                        "gradient_l2": 24.220826721191408,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7753532608695652,
                        "train_loss": 2.342384929287023,
                        "val_acc": 0.7556034482758621,
                        "val_ce_original": 0.6430367388327916,
                        "val_ce_sample_weighted": 0.6517050492352453
                      },
                      "91-100": {
                        "gradient_l2": 26.607919692993164,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7828804347826088,
                        "train_loss": 2.293633382895897,
                        "val_acc": 0.7538793103448276,
                        "val_ce_original": 0.6351553064584732,
                        "val_ce_sample_weighted": 0.6424101291031674
                      }
                    },
                    "selected": {
                      "gradient_l2": 31.252012252807617,
                      "learning_rate": 0.001,
                      "train_acc": 0.7809782608695652,
                      "train_loss": 2.3515779293816665,
                      "val_acc": 0.7704741379310345,
                      "val_ce_original": 0.6200941105683645,
                      "val_ce_sample_weighted": 0.6278634040520109
                    },
                    "selected_epoch": 96,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed12-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 28.52463436126709,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5757065217391305,
                        "train_loss": 4.041366648674011,
                        "val_acc": 0.6078663793103448,
                        "val_ce_original": 0.9659598167737323,
                        "val_ce_sample_weighted": 0.9754304205549171
                      },
                      "11-20": {
                        "gradient_l2": 29.276326370239257,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6978804347826087,
                        "train_loss": 3.091338895518204,
                        "val_acc": 0.7094827586206895,
                        "val_ce_original": 0.7640489780902863,
                        "val_ce_sample_weighted": 0.7728479981422425
                      },
                      "21-30": {
                        "gradient_l2": 29.607504463195802,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.737554347826087,
                        "train_loss": 2.757438544980411,
                        "val_acc": 0.7332974137931034,
                        "val_ce_original": 0.707032252351443,
                        "val_ce_sample_weighted": 0.7153737511100439
                      },
                      "81-90": {
                        "gradient_l2": 26.367813491821288,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.796304347826087,
                        "train_loss": 2.1912218258298677,
                        "val_acc": 0.7691810344827585,
                        "val_ce_original": 0.6223993460337321,
                        "val_ce_sample_weighted": 0.6292130465137548
                      },
                      "91-100": {
                        "gradient_l2": 27.77561855316162,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.800788043478261,
                        "train_loss": 2.1424050750403567,
                        "val_acc": 0.7698275862068965,
                        "val_ce_original": 0.6107615325848261,
                        "val_ce_sample_weighted": 0.617423872392753
                      }
                    },
                    "selected": {
                      "gradient_l2": 35.126834869384766,
                      "learning_rate": 0.001,
                      "train_acc": 0.8,
                      "train_loss": 2.1908170128690787,
                      "val_acc": 0.7823275862068966,
                      "val_ce_original": 0.6006239334742228,
                      "val_ce_sample_weighted": 0.6066693345020557
                    },
                    "selected_epoch": 96,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed12-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 26.987053871154785,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5514673913043479,
                        "train_loss": 4.2195311579211,
                        "val_acc": 0.5793103448275861,
                        "val_ce_original": 1.016985417207082,
                        "val_ce_sample_weighted": 1.0264732718467713
                      },
                      "11-20": {
                        "gradient_l2": 30.82520751953125,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6701358695652175,
                        "train_loss": 3.30556384736094,
                        "val_acc": 0.6622844827586207,
                        "val_ce_original": 0.8415418249368667,
                        "val_ce_sample_weighted": 0.8524503967885313
                      },
                      "21-30": {
                        "gradient_l2": 32.13353366851807,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7075543478260871,
                        "train_loss": 3.012834725708797,
                        "val_acc": 0.6855603448275862,
                        "val_ce_original": 0.780546319882075,
                        "val_ce_sample_weighted": 0.7902955549544302
                      },
                      "81-90": {
                        "gradient_l2": 26.402424240112303,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7657608695652175,
                        "train_loss": 2.434421425646749,
                        "val_acc": 0.7234913793103448,
                        "val_ce_original": 0.6928804802894593,
                        "val_ce_sample_weighted": 0.7024890004560865
                      },
                      "91-100": {
                        "gradient_l2": 27.055767822265626,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7734510869565219,
                        "train_loss": 2.3572118526902694,
                        "val_acc": 0.7251077586206897,
                        "val_ce_original": 0.6827740875879924,
                        "val_ce_sample_weighted": 0.6916526175778487
                      }
                    },
                    "selected": {
                      "gradient_l2": 24.285051345825195,
                      "learning_rate": 0.001,
                      "train_acc": 0.779891304347826,
                      "train_loss": 2.3576581437012245,
                      "val_acc": 0.7381465517241379,
                      "val_ce_original": 0.665960156917572,
                      "val_ce_sample_weighted": 0.6740773710711249
                    },
                    "selected_epoch": 96,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed12-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 26.818788528442383,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5739130434782609,
                        "train_loss": 4.082477827318783,
                        "val_acc": 0.6040948275862069,
                        "val_ce_original": 0.9706850938002267,
                        "val_ce_sample_weighted": 0.9807310229745404
                      },
                      "11-20": {
                        "gradient_l2": 29.3519344329834,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6977989130434783,
                        "train_loss": 3.106314930422553,
                        "val_acc": 0.7044181034482758,
                        "val_ce_original": 0.7625740230083465,
                        "val_ce_sample_weighted": 0.7731487991480991
                      },
                      "21-30": {
                        "gradient_l2": 31.16185054779053,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7292391304347826,
                        "train_loss": 2.7979436099529265,
                        "val_acc": 0.7229525862068965,
                        "val_ce_original": 0.7053274969259898,
                        "val_ce_sample_weighted": 0.7158027658174777
                      },
                      "81-90": {
                        "gradient_l2": 27.194234466552736,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7860597826086957,
                        "train_loss": 2.2664260342203333,
                        "val_acc": 0.7507543103448275,
                        "val_ce_original": 0.6322473587592443,
                        "val_ce_sample_weighted": 0.6426839358847716
                      },
                      "91-100": {
                        "gradient_l2": 25.44718818664551,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7882608695652176,
                        "train_loss": 2.2113768867377575,
                        "val_acc": 0.7482758620689656,
                        "val_ce_original": 0.6331404091914494,
                        "val_ce_sample_weighted": 0.6430737229256794
                      }
                    },
                    "selected": {
                      "gradient_l2": 28.874542236328125,
                      "learning_rate": 0.001,
                      "train_acc": 0.7918478260869565,
                      "train_loss": 2.233422034773333,
                      "val_acc": 0.7618534482758621,
                      "val_ce_original": 0.6110349615414937,
                      "val_ce_sample_weighted": 0.6199124167705404
                    },
                    "selected_epoch": 96,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed12-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 28.99638423919678,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5626358695652174,
                        "train_loss": 4.1182373330510895,
                        "val_acc": 0.5971982758620691,
                        "val_ce_original": 0.9765067722400028,
                        "val_ce_sample_weighted": 0.9880533737355265
                      },
                      "11-20": {
                        "gradient_l2": 28.761981201171874,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6902445652173913,
                        "train_loss": 3.1548379861075304,
                        "val_acc": 0.6934267241379309,
                        "val_ce_original": 0.7758074865738551,
                        "val_ce_sample_weighted": 0.7871941604490937
                      },
                      "21-30": {
                        "gradient_l2": 32.4207426071167,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7223369565217391,
                        "train_loss": 2.865836346971578,
                        "val_acc": 0.7244612068965517,
                        "val_ce_original": 0.7065508331855138,
                        "val_ce_sample_weighted": 0.7172149667452121
                      },
                      "81-90": {
                        "gradient_l2": 27.096240615844728,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7885597826086956,
                        "train_loss": 2.232204217540807,
                        "val_acc": 0.7550646551724138,
                        "val_ce_original": 0.6213505162795384,
                        "val_ce_sample_weighted": 0.6298697094465124
                      },
                      "91-100": {
                        "gradient_l2": 26.218944931030272,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7931521739130435,
                        "train_loss": 2.189280180478918,
                        "val_acc": 0.7560344827586206,
                        "val_ce_original": 0.6168260107437769,
                        "val_ce_sample_weighted": 0.6243283482461139
                      }
                    },
                    "selected": {
                      "gradient_l2": 25.275455474853516,
                      "learning_rate": 0.001,
                      "train_acc": 0.778804347826087,
                      "train_loss": 2.2334234139014937,
                      "val_acc": 0.7726293103448276,
                      "val_ce_original": 0.6208969394365946,
                      "val_ce_sample_weighted": 0.6311618850148958
                    },
                    "selected_epoch": 87,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed12-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 29.161196136474608,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5721195652173913,
                        "train_loss": 4.061050297885106,
                        "val_acc": 0.6039870689655172,
                        "val_ce_original": 0.9757243510087331,
                        "val_ce_sample_weighted": 0.9841608491437188
                      },
                      "11-20": {
                        "gradient_l2": 30.444190979003906,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.694320652173913,
                        "train_loss": 3.0866879364539836,
                        "val_acc": 0.7,
                        "val_ce_original": 0.7765212998787562,
                        "val_ce_sample_weighted": 0.7855620813780819
                      },
                      "21-30": {
                        "gradient_l2": 33.32320785522461,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.73125,
                        "train_loss": 2.7696768339337976,
                        "val_acc": 0.7339439655172414,
                        "val_ce_original": 0.7047725264231364,
                        "val_ce_sample_weighted": 0.7121830997795895
                      },
                      "81-90": {
                        "gradient_l2": 27.46420555114746,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7953804347826087,
                        "train_loss": 2.149639983834891,
                        "val_acc": 0.7691810344827587,
                        "val_ce_original": 0.6300886489947637,
                        "val_ce_sample_weighted": 0.6318463280283171
                      },
                      "91-100": {
                        "gradient_l2": 26.193166160583495,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8003532608695654,
                        "train_loss": 2.1128428748969372,
                        "val_acc": 0.7643318965517241,
                        "val_ce_original": 0.6296280189355214,
                        "val_ce_sample_weighted": 0.6312054897176809
                      }
                    },
                    "selected": {
                      "gradient_l2": 31.2705078125,
                      "learning_rate": 0.001,
                      "train_acc": 0.7970108695652174,
                      "train_loss": 2.152595302154278,
                      "val_acc": 0.7823275862068966,
                      "val_ce_original": 0.6126130441824595,
                      "val_ce_sample_weighted": 0.6145545059236986
                    },
                    "selected_epoch": 88,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed12-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 29.05969696044922,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5634782608695652,
                        "train_loss": 4.163894996560853,
                        "val_acc": 0.5856681034482758,
                        "val_ce_original": 1.0088569585482277,
                        "val_ce_sample_weighted": 1.0188982817633399
                      },
                      "11-20": {
                        "gradient_l2": 30.146043968200683,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6768478260869564,
                        "train_loss": 3.251928567475286,
                        "val_acc": 0.671875,
                        "val_ce_original": 0.8245534102121989,
                        "val_ce_sample_weighted": 0.834648735975397
                      },
                      "21-30": {
                        "gradient_l2": 29.651799583435057,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7101902173913043,
                        "train_loss": 2.977618267412843,
                        "val_acc": 0.7014008620689655,
                        "val_ce_original": 0.7603772435585657,
                        "val_ce_sample_weighted": 0.7702075009715967
                      },
                      "81-90": {
                        "gradient_l2": 27.946570014953615,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7684510869565216,
                        "train_loss": 2.4034645039459757,
                        "val_acc": 0.733728448275862,
                        "val_ce_original": 0.6813221444686254,
                        "val_ce_sample_weighted": 0.6886531675684042
                      },
                      "91-100": {
                        "gradient_l2": 27.0931734085083,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7739673913043478,
                        "train_loss": 2.344675255849444,
                        "val_acc": 0.7358836206896552,
                        "val_ce_original": 0.6811440342664719,
                        "val_ce_sample_weighted": 0.6878927752889435
                      }
                    },
                    "selected": {
                      "gradient_l2": 33.81849670410156,
                      "learning_rate": 0.001,
                      "train_acc": 0.772554347826087,
                      "train_loss": 2.380415439605713,
                      "val_acc": 0.7510775862068966,
                      "val_ce_original": 0.6609461943308512,
                      "val_ce_sample_weighted": 0.6685493547340919
                    },
                    "selected_epoch": 91,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed12-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 29.660829734802245,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5605434782608696,
                        "train_loss": 4.187940016286126,
                        "val_acc": 0.5893318965517241,
                        "val_ce_original": 1.001709076166153,
                        "val_ce_sample_weighted": 1.0118956052023786
                      },
                      "11-20": {
                        "gradient_l2": 31.289320182800292,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6764945652173913,
                        "train_loss": 3.278977173361285,
                        "val_acc": 0.6795258620689655,
                        "val_ce_original": 0.8217053411404291,
                        "val_ce_sample_weighted": 0.8307224118504031
                      },
                      "21-30": {
                        "gradient_l2": 30.60158805847168,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7088315217391304,
                        "train_loss": 2.9878190406437577,
                        "val_acc": 0.704741379310345,
                        "val_ce_original": 0.7694261155525843,
                        "val_ce_sample_weighted": 0.7780931813963529
                      },
                      "81-90": {
                        "gradient_l2": 26.26322536468506,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7694565217391305,
                        "train_loss": 2.3885565184313675,
                        "val_acc": 0.7354525862068966,
                        "val_ce_original": 0.6910549012819927,
                        "val_ce_sample_weighted": 0.6976352695761054
                      },
                      "91-100": {
                        "gradient_l2": 26.058995246887207,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7776358695652174,
                        "train_loss": 2.3362749126450764,
                        "val_acc": 0.7392241379310345,
                        "val_ce_original": 0.6788280934095383,
                        "val_ce_sample_weighted": 0.6851177425220095
                      }
                    },
                    "selected": {
                      "gradient_l2": 31.98672103881836,
                      "learning_rate": 0.001,
                      "train_acc": 0.7646739130434783,
                      "train_loss": 2.3839831927727007,
                      "val_acc": 0.7510775862068966,
                      "val_ce_original": 0.6922859231630961,
                      "val_ce_sample_weighted": 0.6962268003102007
                    },
                    "selected_epoch": 82,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed12-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 34.111756324768066,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.566304347826087,
                        "train_loss": 4.130058426692568,
                        "val_acc": 0.5857758620689656,
                        "val_ce_original": 1.0162111858526865,
                        "val_ce_sample_weighted": 1.0124458035518384
                      },
                      "11-20": {
                        "gradient_l2": 36.02763137817383,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6845380434782607,
                        "train_loss": 3.1921535820796576,
                        "val_acc": 0.6795258620689655,
                        "val_ce_original": 0.8174744816621144,
                        "val_ce_sample_weighted": 0.8156124616491383
                      },
                      "21-30": {
                        "gradient_l2": 35.30939159393311,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7178804347826087,
                        "train_loss": 2.883434990562242,
                        "val_acc": 0.7046336206896553,
                        "val_ce_original": 0.7522870143254597,
                        "val_ce_sample_weighted": 0.7541837780640043
                      },
                      "81-90": {
                        "gradient_l2": 29.122541999816896,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7816847826086957,
                        "train_loss": 2.2858671280844463,
                        "val_acc": 0.722844827586207,
                        "val_ce_original": 0.6951702803373336,
                        "val_ce_sample_weighted": 0.6972225930156378
                      },
                      "91-100": {
                        "gradient_l2": 27.49228515625,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.783695652173913,
                        "train_loss": 2.240963670919682,
                        "val_acc": 0.7331896551724137,
                        "val_ce_original": 0.6866972380876541,
                        "val_ce_sample_weighted": 0.6898240143882817
                      }
                    },
                    "selected": {
                      "gradient_l2": 35.573631286621094,
                      "learning_rate": 0.001,
                      "train_acc": 0.7815217391304348,
                      "train_loss": 2.2512005731977265,
                      "val_acc": 0.7424568965517241,
                      "val_ce_original": 0.6751635471979777,
                      "val_ce_sample_weighted": 0.6784304503736824
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed13-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 32.4155029296875,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5648641304347826,
                        "train_loss": 4.112334482834257,
                        "val_acc": 0.5966594827586207,
                        "val_ce_original": 0.9879101763168971,
                        "val_ce_sample_weighted": 1.0003806984630126
                      },
                      "11-20": {
                        "gradient_l2": 32.31590175628662,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6812228260869565,
                        "train_loss": 3.2384383094721825,
                        "val_acc": 0.7057112068965516,
                        "val_ce_original": 0.7759638659159342,
                        "val_ce_sample_weighted": 0.7934895613070191
                      },
                      "21-30": {
                        "gradient_l2": 28.806395721435546,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7099456521739131,
                        "train_loss": 2.9605281258451526,
                        "val_acc": 0.725646551724138,
                        "val_ce_original": 0.7237998332579931,
                        "val_ce_sample_weighted": 0.7415875510922793
                      },
                      "81-90": {
                        "gradient_l2": 26.657444763183594,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7747554347826087,
                        "train_loss": 2.3677228941999635,
                        "val_acc": 0.778125,
                        "val_ce_original": 0.6327185079455375,
                        "val_ce_sample_weighted": 0.6505312270645438
                      },
                      "91-100": {
                        "gradient_l2": 27.656220626831054,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7786413043478261,
                        "train_loss": 2.320547957461456,
                        "val_acc": 0.7762931034482758,
                        "val_ce_original": 0.6289154941836993,
                        "val_ce_sample_weighted": 0.6471328193257595
                      }
                    },
                    "selected": {
                      "gradient_l2": 29.65060043334961,
                      "learning_rate": 0.001,
                      "train_acc": 0.7722826086956521,
                      "train_loss": 2.3914415055307847,
                      "val_acc": 0.7963362068965517,
                      "val_ce_original": 0.616493535041809,
                      "val_ce_sample_weighted": 0.6331269453311789
                    },
                    "selected_epoch": 87,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed13-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 29.42818374633789,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5751902173913044,
                        "train_loss": 4.068625676631927,
                        "val_acc": 0.60625,
                        "val_ce_original": 0.9739401451746621,
                        "val_ce_sample_weighted": 0.9862519588963738
                      },
                      "11-20": {
                        "gradient_l2": 29.40296287536621,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6989130434782609,
                        "train_loss": 3.0903393957121623,
                        "val_acc": 0.7158405172413792,
                        "val_ce_original": 0.7426562435428301,
                        "val_ce_sample_weighted": 0.7581416527258938
                      },
                      "21-30": {
                        "gradient_l2": 31.79530200958252,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7340760869565217,
                        "train_loss": 2.7712767689392486,
                        "val_acc": 0.7517241379310344,
                        "val_ce_original": 0.6722124837835629,
                        "val_ce_sample_weighted": 0.68836870496643
                      },
                      "81-90": {
                        "gradient_l2": 25.194335746765137,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7969021739130435,
                        "train_loss": 2.1660611432174157,
                        "val_acc": 0.7896551724137931,
                        "val_ce_original": 0.5856125052769978,
                        "val_ce_sample_weighted": 0.6015863307591142
                      },
                      "91-100": {
                        "gradient_l2": 24.386730575561522,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8019565217391303,
                        "train_loss": 2.1334457117935703,
                        "val_acc": 0.7873922413793103,
                        "val_ce_original": 0.5809261006613573,
                        "val_ce_sample_weighted": 0.5965952760443605
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.619346618652344,
                      "learning_rate": 0.001,
                      "train_acc": 0.7932065217391304,
                      "train_loss": 2.1813473927563636,
                      "val_acc": 0.8060344827586207,
                      "val_ce_original": 0.5745737016201019,
                      "val_ce_sample_weighted": 0.5898657841929074
                    },
                    "selected_epoch": 84,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed13-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 31.7635139465332,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5563586956521739,
                        "train_loss": 4.1844843441042405,
                        "val_acc": 0.5707974137931033,
                        "val_ce_original": 1.0237425128618878,
                        "val_ce_sample_weighted": 1.0358912800920421
                      },
                      "11-20": {
                        "gradient_l2": 31.89621925354004,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6707065217391304,
                        "train_loss": 3.336388044521726,
                        "val_acc": 0.678771551724138,
                        "val_ce_original": 0.7990382877985637,
                        "val_ce_sample_weighted": 0.8161856555733188
                      },
                      "21-30": {
                        "gradient_l2": 31.4073543548584,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7024184782608696,
                        "train_loss": 3.0465586345771265,
                        "val_acc": 0.7101293103448276,
                        "val_ce_original": 0.7416965271035829,
                        "val_ce_sample_weighted": 0.7594088565172821
                      },
                      "81-90": {
                        "gradient_l2": 25.786512184143067,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7633967391304348,
                        "train_loss": 2.469510712500276,
                        "val_acc": 0.7551724137931035,
                        "val_ce_original": 0.6516478817164899,
                        "val_ce_sample_weighted": 0.6710378161021348
                      },
                      "91-100": {
                        "gradient_l2": 27.87992992401123,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.767445652173913,
                        "train_loss": 2.418076898722813,
                        "val_acc": 0.754418103448276,
                        "val_ce_original": 0.6449356293181578,
                        "val_ce_sample_weighted": 0.6636303502680927
                      }
                    },
                    "selected": {
                      "gradient_l2": 39.32777404785156,
                      "learning_rate": 0.001,
                      "train_acc": 0.7679347826086956,
                      "train_loss": 2.4501928461009057,
                      "val_acc": 0.7672413793103449,
                      "val_ce_original": 0.6290705849726995,
                      "val_ce_sample_weighted": 0.6477303993085335
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed13-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 34.30255661010742,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5687771739130435,
                        "train_loss": 4.1013327039521315,
                        "val_acc": 0.5942887931034482,
                        "val_ce_original": 0.997390770316124,
                        "val_ce_sample_weighted": 1.0094480838241249
                      },
                      "11-20": {
                        "gradient_l2": 30.38523178100586,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6958967391304348,
                        "train_loss": 3.13696523123774,
                        "val_acc": 0.7098060344827586,
                        "val_ce_original": 0.7653718660275142,
                        "val_ce_sample_weighted": 0.7831474557005127
                      },
                      "21-30": {
                        "gradient_l2": 31.983646392822266,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7202173913043478,
                        "train_loss": 2.8640856416061005,
                        "val_acc": 0.7344827586206897,
                        "val_ce_original": 0.6985989626248676,
                        "val_ce_sample_weighted": 0.7167952974294793
                      },
                      "81-90": {
                        "gradient_l2": 25.026390266418456,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7844021739130435,
                        "train_loss": 2.279275090530001,
                        "val_acc": 0.7787715517241379,
                        "val_ce_original": 0.605918553074201,
                        "val_ce_sample_weighted": 0.6237481601279358
                      },
                      "91-100": {
                        "gradient_l2": 26.878995895385742,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7860326086956522,
                        "train_loss": 2.2589964284979063,
                        "val_acc": 0.7773706896551724,
                        "val_ce_original": 0.6029494968056679,
                        "val_ce_sample_weighted": 0.6203458556327327
                      }
                    },
                    "selected": {
                      "gradient_l2": 28.16189956665039,
                      "learning_rate": 0.001,
                      "train_acc": 0.7720108695652174,
                      "train_loss": 2.359657172499032,
                      "val_acc": 0.7887931034482759,
                      "val_ce_original": 0.5989029079675674,
                      "val_ce_sample_weighted": 0.6162232001279963
                    },
                    "selected_epoch": 76,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed13-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 29.636080741882324,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5605434782608696,
                        "train_loss": 4.150037738372539,
                        "val_acc": 0.5790948275862069,
                        "val_ce_original": 1.007295315861702,
                        "val_ce_sample_weighted": 1.0195030400465275
                      },
                      "11-20": {
                        "gradient_l2": 27.541296768188477,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6842391304347826,
                        "train_loss": 3.2019425252388265,
                        "val_acc": 0.693103448275862,
                        "val_ce_original": 0.7686357949177425,
                        "val_ce_sample_weighted": 0.7856614795224421
                      },
                      "21-30": {
                        "gradient_l2": 30.544956588745116,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.716875,
                        "train_loss": 2.9046466763677268,
                        "val_acc": 0.7195043103448275,
                        "val_ce_original": 0.7074593511223793,
                        "val_ce_sample_weighted": 0.7238971185581438
                      },
                      "81-90": {
                        "gradient_l2": 24.672991466522216,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.784320652173913,
                        "train_loss": 2.2670738251044833,
                        "val_acc": 0.7737068965517241,
                        "val_ce_original": 0.5925819817682109,
                        "val_ce_sample_weighted": 0.6089619425607139
                      },
                      "91-100": {
                        "gradient_l2": 25.4456205368042,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7879891304347827,
                        "train_loss": 2.2211530072935695,
                        "val_acc": 0.7782327586206896,
                        "val_ce_original": 0.5808541663487752,
                        "val_ce_sample_weighted": 0.5971767110043558
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.705867767333984,
                      "learning_rate": 0.001,
                      "train_acc": 0.7820652173913043,
                      "train_loss": 2.2455075198206407,
                      "val_acc": 0.7941810344827587,
                      "val_ce_original": 0.5652413840095202,
                      "val_ce_sample_weighted": 0.5813638072075515
                    },
                    "selected_epoch": 94,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed13-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 30.508435249328613,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5714402173913042,
                        "train_loss": 4.059681814703447,
                        "val_acc": 0.6001077586206897,
                        "val_ce_original": 0.9746881335973739,
                        "val_ce_sample_weighted": 0.9860226967211428
                      },
                      "11-20": {
                        "gradient_l2": 30.01580238342285,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6902717391304348,
                        "train_loss": 3.1268666888105456,
                        "val_acc": 0.7105603448275863,
                        "val_ce_original": 0.7526250764727592,
                        "val_ce_sample_weighted": 0.7694624079198673
                      },
                      "21-30": {
                        "gradient_l2": 30.814463424682618,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7295380434782608,
                        "train_loss": 2.801537192278895,
                        "val_acc": 0.7325431034482759,
                        "val_ce_original": 0.6835594066977502,
                        "val_ce_sample_weighted": 0.700729810729109
                      },
                      "81-90": {
                        "gradient_l2": 28.35372371673584,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7930163043478261,
                        "train_loss": 2.1810892063995886,
                        "val_acc": 0.7885775862068966,
                        "val_ce_original": 0.572916960765918,
                        "val_ce_sample_weighted": 0.5876900327873641
                      },
                      "91-100": {
                        "gradient_l2": 25.409612083435057,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7973097826086957,
                        "train_loss": 2.150277147416411,
                        "val_acc": 0.7865301724137932,
                        "val_ce_original": 0.5722576802472273,
                        "val_ce_sample_weighted": 0.5867892560003132
                      }
                    },
                    "selected": {
                      "gradient_l2": 24.521137237548828,
                      "learning_rate": 0.001,
                      "train_acc": 0.7918478260869565,
                      "train_loss": 2.1761837827748267,
                      "val_acc": 0.8103448275862069,
                      "val_ce_original": 0.5516075680653254,
                      "val_ce_sample_weighted": 0.5659583956003189
                    },
                    "selected_epoch": 84,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed13-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 30.29569263458252,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5543750000000001,
                        "train_loss": 4.185010101877411,
                        "val_acc": 0.5912715517241379,
                        "val_ce_original": 1.0031305565436681,
                        "val_ce_sample_weighted": 1.0155025232454826
                      },
                      "11-20": {
                        "gradient_l2": 27.709769439697265,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6723641304347827,
                        "train_loss": 3.305956313527864,
                        "val_acc": 0.6918103448275861,
                        "val_ce_original": 0.7901355211933454,
                        "val_ce_sample_weighted": 0.8076078718592381
                      },
                      "21-30": {
                        "gradient_l2": 30.286181831359862,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7072282608695651,
                        "train_loss": 3.0110759782380074,
                        "val_acc": 0.7206896551724137,
                        "val_ce_original": 0.7232704271872837,
                        "val_ce_sample_weighted": 0.7418812440387133
                      },
                      "81-90": {
                        "gradient_l2": 26.337542152404787,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7685054347826087,
                        "train_loss": 2.4308836007940355,
                        "val_acc": 0.7592672413793103,
                        "val_ce_original": 0.6437120278179647,
                        "val_ce_sample_weighted": 0.6620357382657199
                      },
                      "91-100": {
                        "gradient_l2": 24.064243698120116,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7725000000000001,
                        "train_loss": 2.394106370827248,
                        "val_acc": 0.7629310344827587,
                        "val_ce_original": 0.6431207185983657,
                        "val_ce_sample_weighted": 0.6618450222344234
                      }
                    },
                    "selected": {
                      "gradient_l2": 21.081972122192383,
                      "learning_rate": 0.001,
                      "train_acc": 0.7736413043478261,
                      "train_loss": 2.4084698290660462,
                      "val_acc": 0.7790948275862069,
                      "val_ce_original": 0.643744573990504,
                      "val_ce_sample_weighted": 0.6636016533292574
                    },
                    "selected_epoch": 94,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed13-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 30.672823333740233,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5591032608695652,
                        "train_loss": 4.184246655168204,
                        "val_acc": 0.593103448275862,
                        "val_ce_original": 0.9998265957832337,
                        "val_ce_sample_weighted": 1.011928515598692
                      },
                      "11-20": {
                        "gradient_l2": 30.982712936401366,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.66875,
                        "train_loss": 3.3402386299495035,
                        "val_acc": 0.684698275862069,
                        "val_ce_original": 0.8023277759552002,
                        "val_ce_sample_weighted": 0.8187007809507435
                      },
                      "21-30": {
                        "gradient_l2": 32.083852005004886,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7017391304347826,
                        "train_loss": 3.046740101123678,
                        "val_acc": 0.7112068965517242,
                        "val_ce_original": 0.7485477693875631,
                        "val_ce_sample_weighted": 0.7643638652974162
                      },
                      "81-90": {
                        "gradient_l2": 27.531824111938477,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.768125,
                        "train_loss": 2.453151512968129,
                        "val_acc": 0.7487068965517242,
                        "val_ce_original": 0.6455950214465459,
                        "val_ce_sample_weighted": 0.6600470682670329
                      },
                      "91-100": {
                        "gradient_l2": 25.546765899658205,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7683423913043479,
                        "train_loss": 2.4228730812154966,
                        "val_acc": 0.7487068965517242,
                        "val_ce_original": 0.642905603547891,
                        "val_ce_sample_weighted": 0.6581675191891605
                      }
                    },
                    "selected": {
                      "gradient_l2": 22.980318069458008,
                      "learning_rate": 0.001,
                      "train_acc": 0.7619565217391304,
                      "train_loss": 2.449206477609174,
                      "val_acc": 0.7564655172413793,
                      "val_ce_original": 0.6290259132782619,
                      "val_ce_sample_weighted": 0.6439440245258397
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed13-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 31.59778881072998,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5611684782608697,
                        "train_loss": 4.17131858611929,
                        "val_acc": 0.580926724137931,
                        "val_ce_original": 1.0247240281105041,
                        "val_ce_sample_weighted": 1.0280192356685112
                      },
                      "11-20": {
                        "gradient_l2": 33.457009887695314,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6765217391304347,
                        "train_loss": 3.26424762873814,
                        "val_acc": 0.6855603448275862,
                        "val_ce_original": 0.8081630257765452,
                        "val_ce_sample_weighted": 0.8140138650762623
                      },
                      "21-30": {
                        "gradient_l2": 30.089541625976562,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7129619565217391,
                        "train_loss": 2.93532420848978,
                        "val_acc": 0.7170258620689655,
                        "val_ce_original": 0.738009432554245,
                        "val_ce_sample_weighted": 0.7445384142727687
                      },
                      "81-90": {
                        "gradient_l2": 29.53038921356201,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.773695652173913,
                        "train_loss": 2.3602212192683383,
                        "val_acc": 0.7524784482758621,
                        "val_ce_original": 0.6645792299509048,
                        "val_ce_sample_weighted": 0.671223722552431
                      },
                      "91-100": {
                        "gradient_l2": 25.593803024291994,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7757065217391304,
                        "train_loss": 2.2932214554013877,
                        "val_acc": 0.7529094827586207,
                        "val_ce_original": 0.669189012447993,
                        "val_ce_sample_weighted": 0.6761506481417294
                      }
                    },
                    "selected": {
                      "gradient_l2": 24.420673370361328,
                      "learning_rate": 0.001,
                      "train_acc": 0.7633152173913044,
                      "train_loss": 2.5111135984289237,
                      "val_acc": 0.7640086206896551,
                      "val_ce_original": 0.6625571091969807,
                      "val_ce_sample_weighted": 0.6690126647209299
                    },
                    "selected_epoch": 57,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  }
                }
              },
              "disposition": "STOP_CROSS_GROUP_COST",
              "fold_metrics": {
                "seed12-outer0": {
                  "F": {
                    "brier": 0.4653508387084763,
                    "confusion": [
                      [
                        73,
                        26,
                        26,
                        19
                      ],
                      [
                        20,
                        105,
                        8,
                        11
                      ],
                      [
                        5,
                        12,
                        101,
                        26
                      ],
                      [
                        4,
                        7,
                        30,
                        103
                      ]
                    ],
                    "correct": 382,
                    "counts": [
                      102,
                      150,
                      165,
                      159
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 6.25,
                      "cross_errors_saved": -92,
                      "feet_tongue_direct": 77.08333333333333,
                      "foot_tongue_auc": 84.36535493827161,
                      "group_accuracy": 84.02777777777777,
                      "group_errors": 92,
                      "hand_auc": 85.42631172839506,
                      "hand_pred_pct": 43.75,
                      "hand_to_other": 64,
                      "left_hits": 73,
                      "nll_group": 0.3340838520701202,
                      "nll_within": 0.5496029333635776,
                      "other_to_hand": 28,
                      "right_hits": 105,
                      "true_hand_direct": 77.43055555555556,
                      "within_auc": 84.89583333333333,
                      "within_blocked": 63,
                      "within_correct": 445,
                      "within_errors_saved": -102
                    },
                    "macro_f1_pct": 66.03428297229101,
                    "minimum_count_errors": 42,
                    "nll": 0.8836867854336978,
                    "pairwise_auc": {
                      "0-1": 0.8542631172839507,
                      "0-2": 0.9390432098765432,
                      "0-3": 0.9584780092592593,
                      "1-2": 0.9424672067901234,
                      "1-3": 0.9515817901234568,
                      "2-3": 0.8436535493827161
                    },
                    "recall_pct": {
                      "0": 50.69444444444444,
                      "1": 72.91666666666667,
                      "2": 70.13888888888889,
                      "3": 71.52777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.48381318822975516,
                    "confusion": [
                      [
                        96,
                        18,
                        22,
                        8
                      ],
                      [
                        38,
                        87,
                        12,
                        7
                      ],
                      [
                        7,
                        10,
                        104,
                        23
                      ],
                      [
                        6,
                        4,
                        45,
                        89
                      ]
                    ],
                    "correct": 376,
                    "counts": [
                      147,
                      119,
                      183,
                      127
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.8194444444444446,
                      "cross_errors_saved": -76,
                      "feet_tongue_direct": 73.95833333333333,
                      "foot_tongue_auc": 80.06847993827161,
                      "group_accuracy": 86.80555555555556,
                      "group_errors": 76,
                      "hand_auc": 83.84934413580247,
                      "hand_pred_pct": 46.18055555555556,
                      "hand_to_other": 49,
                      "left_hits": 96,
                      "nll_group": 0.3237376744845831,
                      "nll_within": 0.5461690523400476,
                      "other_to_hand": 27,
                      "right_hits": 87,
                      "true_hand_direct": 73.95833333333333,
                      "within_auc": 81.95891203703704,
                      "within_blocked": 50,
                      "within_correct": 426,
                      "within_errors_saved": -124
                    },
                    "macro_f1_pct": 65.3575741946223,
                    "minimum_count_errors": 42,
                    "nll": 0.8699067268246308,
                    "pairwise_auc": {
                      "0-1": 0.8384934413580247,
                      "0-2": 0.9637345679012346,
                      "0-3": 0.9430459104938271,
                      "1-2": 0.956983024691358,
                      "1-3": 0.9664351851851852,
                      "2-3": 0.8006847993827161
                    },
                    "recall_pct": {
                      "0": 66.66666666666667,
                      "1": 60.416666666666664,
                      "2": 72.22222222222223,
                      "3": 61.80555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.49492860653924037,
                    "confusion": [
                      [
                        81,
                        19,
                        31,
                        13
                      ],
                      [
                        31,
                        91,
                        14,
                        8
                      ],
                      [
                        5,
                        7,
                        112,
                        20
                      ],
                      [
                        10,
                        2,
                        42,
                        90
                      ]
                    ],
                    "correct": 374,
                    "counts": [
                      127,
                      119,
                      199,
                      131
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 7.291666666666667,
                      "cross_errors_saved": -90,
                      "feet_tongue_direct": 75.69444444444444,
                      "foot_tongue_auc": 83.03433641975309,
                      "group_accuracy": 84.375,
                      "group_errors": 90,
                      "hand_auc": 85.08873456790124,
                      "hand_pred_pct": 42.708333333333336,
                      "hand_to_other": 66,
                      "left_hits": 81,
                      "nll_group": 0.338126344042905,
                      "nll_within": 0.597689851370962,
                      "other_to_hand": 24,
                      "right_hits": 91,
                      "true_hand_direct": 76.73611111111111,
                      "within_auc": 84.06153549382717,
                      "within_blocked": 65,
                      "within_correct": 439,
                      "within_errors_saved": -112
                    },
                    "macro_f1_pct": 64.93519665051262,
                    "minimum_count_errors": 55,
                    "nll": 0.9358161954138668,
                    "pairwise_auc": {
                      "0-1": 0.8508873456790124,
                      "0-2": 0.9404899691358025,
                      "0-3": 0.9340277777777778,
                      "1-2": 0.9452160493827161,
                      "1-3": 0.9528356481481481,
                      "2-3": 0.8303433641975309
                    },
                    "recall_pct": {
                      "0": 56.25,
                      "1": 63.19444444444444,
                      "2": 77.77777777777777,
                      "3": 62.5
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed12-outer1": {
                  "F": {
                    "brier": 0.685541609384308,
                    "confusion": [
                      [
                        32,
                        22,
                        72,
                        18
                      ],
                      [
                        1,
                        58,
                        64,
                        21
                      ],
                      [
                        7,
                        9,
                        111,
                        17
                      ],
                      [
                        6,
                        41,
                        44,
                        53
                      ]
                    ],
                    "correct": 254,
                    "counts": [
                      46,
                      130,
                      291,
                      109
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 19.444444444444443,
                      "cross_errors_saved": -238,
                      "feet_tongue_direct": 71.52777777777777,
                      "foot_tongue_auc": 83.69984567901234,
                      "group_accuracy": 58.68055555555556,
                      "group_errors": 238,
                      "hand_auc": 84.68846450617283,
                      "hand_pred_pct": 30.555555555555557,
                      "hand_to_other": 175,
                      "left_hits": 32,
                      "nll_group": 0.7146417176053654,
                      "nll_within": 0.5491991925411008,
                      "other_to_hand": 63,
                      "right_hits": 58,
                      "true_hand_direct": 75.34722222222223,
                      "within_auc": 84.1941550925926,
                      "within_blocked": 169,
                      "within_correct": 423,
                      "within_errors_saved": -84
                    },
                    "macro_f1_pct": 42.23792322746879,
                    "minimum_count_errors": 147,
                    "nll": 1.2638409101464663,
                    "pairwise_auc": {
                      "0-1": 0.8468846450617284,
                      "0-2": 0.7928722993827161,
                      "0-3": 0.8294270833333334,
                      "1-2": 0.8153452932098766,
                      "1-3": 0.7516878858024691,
                      "2-3": 0.8369984567901234
                    },
                    "recall_pct": {
                      "0": 22.22222222222222,
                      "1": 40.27777777777778,
                      "2": 77.08333333333333,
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
                    "brier": 0.6596043601476269,
                    "confusion": [
                      [
                        31,
                        19,
                        62,
                        32
                      ],
                      [
                        11,
                        48,
                        54,
                        31
                      ],
                      [
                        8,
                        13,
                        102,
                        21
                      ],
                      [
                        8,
                        26,
                        30,
                        80
                      ]
                    ],
                    "correct": 261,
                    "counts": [
                      58,
                      106,
                      248,
                      164
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 21.52777777777778,
                      "cross_errors_saved": -234,
                      "feet_tongue_direct": 73.61111111111111,
                      "foot_tongue_auc": 85.27199074074075,
                      "group_accuracy": 59.375,
                      "group_errors": 234,
                      "hand_auc": 74.19945987654322,
                      "hand_pred_pct": 28.47222222222222,
                      "hand_to_other": 179,
                      "left_hits": 31,
                      "nll_group": 0.6872590431386669,
                      "nll_within": 0.5519542591537575,
                      "other_to_hand": 55,
                      "right_hits": 48,
                      "true_hand_direct": 67.01388888888889,
                      "within_auc": 79.73572530864197,
                      "within_blocked": 144,
                      "within_correct": 405,
                      "within_errors_saved": -81
                    },
                    "macro_f1_pct": 43.27048439537831,
                    "minimum_count_errors": 124,
                    "nll": 1.2392133022924243,
                    "pairwise_auc": {
                      "0-1": 0.7419945987654321,
                      "0-2": 0.7590181327160493,
                      "0-3": 0.7849633487654321,
                      "1-2": 0.7803819444444444,
                      "1-3": 0.7733410493827161,
                      "2-3": 0.8527199074074074
                    },
                    "recall_pct": {
                      "0": 21.52777777777778,
                      "1": 33.333333333333336,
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
                  "S": {
                    "brier": 0.6349404142521181,
                    "confusion": [
                      [
                        28,
                        19,
                        68,
                        29
                      ],
                      [
                        3,
                        77,
                        45,
                        19
                      ],
                      [
                        7,
                        9,
                        100,
                        28
                      ],
                      [
                        7,
                        32,
                        28,
                        77
                      ]
                    ],
                    "correct": 282,
                    "counts": [
                      45,
                      137,
                      241,
                      153
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 18.40277777777778,
                      "cross_errors_saved": -216,
                      "feet_tongue_direct": 74.65277777777777,
                      "foot_tongue_auc": 85.50829475308642,
                      "group_accuracy": 62.5,
                      "group_errors": 216,
                      "hand_auc": 86.34741512345678,
                      "hand_pred_pct": 31.59722222222222,
                      "hand_to_other": 161,
                      "left_hits": 28,
                      "nll_group": 0.691837426603998,
                      "nll_within": 0.5008353147570122,
                      "other_to_hand": 55,
                      "right_hits": 77,
                      "true_hand_direct": 75.34722222222223,
                      "within_auc": 85.92785493827161,
                      "within_blocked": 150,
                      "within_correct": 432,
                      "within_errors_saved": -78
                    },
                    "macro_f1_pct": 47.05845097304172,
                    "minimum_count_errors": 106,
                    "nll": 1.19267274136101,
                    "pairwise_auc": {
                      "0-1": 0.8634741512345679,
                      "0-2": 0.7583912037037037,
                      "0-3": 0.8239293981481481,
                      "1-2": 0.8440393518518519,
                      "1-3": 0.8093653549382716,
                      "2-3": 0.8550829475308642
                    },
                    "recall_pct": {
                      "0": 19.444444444444443,
                      "1": 53.47222222222222,
                      "2": 69.44444444444444,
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
                "seed12-outer2": {
                  "F": {
                    "brier": 0.34687508651254184,
                    "confusion": [
                      [
                        112,
                        2,
                        24,
                        6
                      ],
                      [
                        20,
                        69,
                        45,
                        10
                      ],
                      [
                        10,
                        5,
                        124,
                        5
                      ],
                      [
                        9,
                        3,
                        10,
                        122
                      ]
                    ],
                    "correct": 427,
                    "counts": [
                      151,
                      79,
                      203,
                      143
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 10.069444444444445,
                      "cross_errors_saved": -112,
                      "feet_tongue_direct": 94.09722222222223,
                      "foot_tongue_auc": 98.03722993827161,
                      "group_accuracy": 80.55555555555556,
                      "group_errors": 112,
                      "hand_auc": 93.98148148148148,
                      "hand_pred_pct": 39.93055555555556,
                      "hand_to_other": 85,
                      "left_hits": 112,
                      "nll_group": 0.3767040007894773,
                      "nll_within": 0.2885269790749849,
                      "other_to_hand": 27,
                      "right_hits": 69,
                      "true_hand_direct": 83.33333333333333,
                      "within_auc": 96.00935570987654,
                      "within_blocked": 84,
                      "within_correct": 511,
                      "within_errors_saved": -37
                    },
                    "macro_f1_pct": 73.57569342459315,
                    "minimum_count_errors": 66,
                    "nll": 0.6652309798644622,
                    "pairwise_auc": {
                      "0-1": 0.9398148148148148,
                      "0-2": 0.9622395833333334,
                      "0-3": 0.9789255401234568,
                      "1-2": 0.9449266975308642,
                      "1-3": 0.9727527006172839,
                      "2-3": 0.9803722993827161
                    },
                    "recall_pct": {
                      "0": 77.77777777777777,
                      "1": 47.916666666666664,
                      "2": 86.11111111111111,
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
                    "brier": 0.31809210157890067,
                    "confusion": [
                      [
                        122,
                        5,
                        12,
                        5
                      ],
                      [
                        37,
                        83,
                        17,
                        7
                      ],
                      [
                        15,
                        2,
                        123,
                        4
                      ],
                      [
                        10,
                        5,
                        10,
                        119
                      ]
                    ],
                    "correct": 447,
                    "counts": [
                      184,
                      95,
                      162,
                      135
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.5625,
                      "cross_errors_saved": -73,
                      "feet_tongue_direct": 92.70833333333333,
                      "foot_tongue_auc": 97.82986111111111,
                      "group_accuracy": 87.32638888888889,
                      "group_errors": 73,
                      "hand_auc": 94.05864197530865,
                      "hand_pred_pct": 48.4375,
                      "hand_to_other": 41,
                      "left_hits": 122,
                      "nll_group": 0.3043580398944899,
                      "nll_within": 0.29286565372877554,
                      "other_to_hand": 32,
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
    },
    {
      "decision": {
        "claim_status": "no_paper_claim",
        "decision": "NO_SIGNAL",
        "mvcnet_group_anchor_analysis": {
          "arm_pass": {
            "G": false
          },
          "check_count": 72,
          "contract_sha256": "8620ce51041a19af8b0b3ebb55f4333c192c473d2fd5a7bff096632ac7366e7f",
          "datasets": {
            "BNCI2014001": {
              "arm_accuracy_pct": {
                "A": 62.65432098765432,
                "G": 61.73804012345679,
                "M4": 59.52932098765432,
                "S": 61.68016975308642
              },
              "arm_pass": {
                "G": false
              },
              "contrasts_pp": {
                "A-M4": {
                  "by_person": {
                    "0": 1.7361111111111112,
                    "1": 2.517361111111111,
                    "2": -0.5208333333333334,
                    "3": 3.4722222222222223,
                    "4": 9.722222222222221,
                    "5": 2.951388888888889,
                    "6": 6.163194444444445,
                    "7": 1.1284722222222223,
                    "8": 0.9548611111111112
                  },
                  "by_seed": {
                    "14": 3.3371913580246915,
                    "15": 2.9128086419753085
                  },
                  "largest_gain_person": 4,
                  "mean": 3.125,
                  "mean_excluding_largest_gain_person": 2.3003472222222223,
                  "new_correct": 1090,
                  "new_wrong": 766
                },
                "A-S": {
                  "by_person": {
                    "0": 2.6909722222222223,
                    "1": 0.1736111111111111,
                    "2": 1.4756944444444444,
                    "3": 3.4722222222222223,
                    "4": 1.4756944444444444,
                    "5": -1.5625,
                    "6": 0.3472222222222222,
                    "7": -0.78125,
                    "8": 1.4756944444444444
                  },
                  "by_seed": {
                    "14": 1.3888888888888888,
                    "15": 0.5594135802469136
                  },
                  "largest_gain_person": 3,
                  "mean": 0.9741512345679012,
                  "mean_excluding_largest_gain_person": 0.6618923611111112,
                  "new_correct": 727,
                  "new_wrong": 626
                },
                "B-M4": {
                  "by_person": {
                    "0": -0.4340277777777778,
                    "1": 2.2569444444444446,
                    "2": -1.2152777777777777,
                    "3": -0.3472222222222222,
                    "4": 7.118055555555555,
                    "5": 5.555555555555555,
                    "6": 4.600694444444445,
                    "7": 2.0833333333333335,
                    "8": -0.6076388888888888
                  },
                  "by_seed": {
                    "14": 2.1026234567901234,
                    "15": 2.121913580246914
                  },
                  "largest_gain_person": 4,
                  "mean": 2.1122685185185186,
                  "mean_excluding_largest_gain_person": 1.4865451388888888,
                  "new_correct": 1212,
                  "new_wrong": 993
                },
                "B-S": {
                  "by_person": {
                    "0": 0.5208333333333334,
                    "1": -0.08680555555555555,
                    "2": 0.78125,
                    "3": -0.3472222222222222,
                    "4": -1.1284722222222223,
                    "5": 1.0416666666666667,
                    "6": -1.2152777777777777,
                    "7": 0.1736111111111111,
                    "8": -0.08680555555555555
                  },
                  "by_seed": {
                    "14": 0.15432098765432098,
                    "15": -0.23148148148148148
                  },
                  "largest_gain_person": 5,
                  "mean": -0.038580246913580245,
                  "mean_excluding_largest_gain_person": -0.1736111111111111,
                  "new_correct": 149,
                  "new_wrong": 153
                },
                "G-A": {
                  "by_person": {
                    "0": -3.2118055555555554,
                    "1": -0.78125,
                    "2": -0.2604166666666667,
                    "3": -2.34375,
                    "4": -1.0416666666666667,
                    "5": 0.0,
                    "6": -1.8229166666666667,
                    "7": 3.125,
                    "8": -1.9097222222222223
                  },
                  "by_seed": {
                    "14": -1.060956790123457,
                    "15": -0.7716049382716049
                  },
                  "checks": {
                    "harm_guard": true,
                    "loo_positive": false,
                    "minimum": false,
                    "people_positive": false,
                    "seed_positive": false,
                    "severe_guard": true
                  },
                  "largest_gain_person": 7,
                  "leave_one_out_pp": {
                    "0": -0.6293402777777778,
                    "1": -0.9331597222222222,
                    "2": -0.9982638888888888,
                    "3": -0.7378472222222222,
                    "4": -0.9006076388888888,
                    "5": -1.0308159722222223,
                    "6": -0.8029513888888888,
                    "7": -1.4214409722222223,
                    "8": -0.7921006944444444
                  },
                  "mean": -0.9162808641975309,
                  "mean_excluding_largest_gain_person": -1.4214409722222223,
                  "new_correct": 596,
                  "new_wrong": 691,
                  "people_harmed_10": [],
                  "people_harmed_5": [],
                  "person_bootstrap95": [
                    -1.9290123456790123,
                    0.33757716049382713
                  ],
                  "positive_people": 1,
                  "threshold_pp": 0.6
                },
                "G-B": {
                  "by_person": {
                    "0": -1.0416666666666667,
                    "1": -0.5208333333333334,
                    "2": 0.4340277777777778,
                    "3": 1.4756944444444444,
                    "4": 1.5625,
                    "5": -2.6041666666666665,
                    "6": -0.2604166666666667,
                    "7": 2.170138888888889,
                    "8": -0.3472222222222222
                  },
                  "by_seed": {
                    "14": 0.1736111111111111,
                    "15": 0.019290123456790122
                  },
                  "checks": {
                    "harm_guard": true,
                    "loo_positive": false,
                    "minimum": false,
                    "people_positive": false,
                    "seed_positive": true,
                    "severe_guard": true
                  },
                  "largest_gain_person": 7,
                  "leave_one_out_pp": {
                    "0": 0.2387152777777778,
                    "1": 0.1736111111111111,
                    "2": 0.054253472222222224,
                    "3": -0.0759548611111111,
                    "4": -0.08680555555555555,
                    "5": 0.4340277777777778,
                    "6": 0.1410590277777778,
                    "7": -0.16276041666666666,
                    "8": 0.1519097222222222
                  },
                  "mean": 0.09645061728395062,
                  "mean_excluding_largest_gain_person": -0.16276041666666666,
                  "new_correct": 627,
                  "new_wrong": 617,
                  "people_harmed_10": [],
                  "people_harmed_5": [],
                  "person_bootstrap95": [
                    -0.8391203703703703,
                    0.9934413580246912
                  ],
                  "positive_people": 4,
                  "threshold_pp": 0.6
                },
                "G-M4": {
                  "by_person": {
                    "0": -1.4756944444444444,
                    "1": 1.7361111111111112,
                    "2": -0.78125,
                    "3": 1.1284722222222223,
                    "4": 8.680555555555555,
                    "5": 2.951388888888889,
                    "6": 4.340277777777778,
                    "7": 4.253472222222222,
                    "8": -0.9548611111111112
                  },
                  "by_seed": {
                    "14": 2.2762345679012346,
                    "15": 2.1412037037037037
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
                    "0": 2.6692708333333335,
                    "1": 2.267795138888889,
                    "2": 2.5824652777777777,
                    "3": 2.34375,
                    "4": 1.3997395833333333,
                    "5": 2.1158854166666665,
                    "6": 1.9422743055555556,
                    "7": 1.953125,
                    "8": 2.6041666666666665
                  },
                  "mean": 2.208719135802469,
                  "mean_excluding_largest_gain_person": 1.3997395833333333,
                  "new_correct": 1158,
                  "new_wrong": 929,
                  "people_harmed_10": [],
                  "people_harmed_5": [],
                  "person_bootstrap95": [
                    0.32793209876543217,
                    4.2826485339505975
                  ],
                  "positive_people": 6,
                  "threshold_pp": 1.0
                },
                "G-S": {
                  "by_person": {
                    "0": -0.5208333333333334,
                    "1": -0.6076388888888888,
                    "2": 1.2152777777777777,
                    "3": 1.1284722222222223,
                    "4": 0.4340277777777778,
                    "5": -1.5625,
                    "6": -1.4756944444444444,
                    "7": 2.34375,
                    "8": -0.4340277777777778
                  },
                  "by_seed": {
                    "14": 0.3279320987654321,
                    "15": -0.21219135802469136
                  },
                  "checks": {
                    "harm_guard": true,
                    "minimum": true,
                    "severe_guard": true
                  },
                  "largest_gain_person": 7,
                  "leave_one_out_pp": {
                    "0": 0.13020833333333334,
                    "1": 0.1410590277777778,
                    "2": -0.08680555555555555,
                    "3": -0.0759548611111111,
                    "4": 0.010850694444444444,
                    "5": 0.2604166666666667,
                    "6": 0.2495659722222222,
                    "7": -0.22786458333333334,
                    "8": 0.1193576388888889
                  },
                  "mean": 0.05787037037037037,
                  "mean_excluding_largest_gain_person": -0.22786458333333334,
                  "new_correct": 591,
                  "new_wrong": 585,
                  "people_harmed_10": [],
                  "people_harmed_5": [],
                  "person_bootstrap95": [
                    -0.7429108796296294,
                    0.8969907407407407
                  ],
                  "positive_people": 4,
                  "threshold_pp": -0.5
                },
                "S-M4": {
                  "by_person": {
                    "0": -0.9548611111111112,
                    "1": 2.34375,
                    "2": -1.9965277777777777,
                    "3": 0.0,
                    "4": 8.246527777777779,
                    "5": 4.513888888888889,
                    "6": 5.815972222222222,
                    "7": 1.9097222222222223,
                    "8": -0.5208333333333334
                  },
                  "by_seed": {
                    "14": 1.9483024691358024,
                    "15": 2.353395061728395
                  },
                  "largest_gain_person": 4,
                  "mean": 2.150848765432099,
                  "mean_excluding_largest_gain_person": 1.3888888888888888,
                  "new_correct": 1211,
                  "new_wrong": 988
                }
              },
              "dataset": "BNCI2014001",
              "descriptive_timing": {
                "A": {
                  "median_seconds": 297.1165,
                  "observed_without_contention": 0
                },
                "G": {
                  "median_seconds": 369.3695,
                  "observed_without_contention": 0
                },
                "M4": {
                  "median_seconds": 276.4755,
                  "observed_without_contention": 0
                },
                "S": {
                  "median_seconds": 340.1205,
                  "observed_without_contention": 0
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "source_probes": {
                  "fit-A-BNCI2014001-seed14-outer0": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.184999781690254,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9995693887103632,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08958547562360764,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.499921131253068,
                        1.65460281811162,
                        10.724096812953773,
                        3.0219228684851123
                      ],
                      "head_grad_cos": [
                        0.4191725973209105,
                        0.4222699311356962,
                        0.4417004369832235
                      ],
                      "loss_by_route": [
                        1.4154365062713623,
                        1.386972427368164,
                        1.4182049036026,
                        1.391986608505249
                      ],
                      "raw_loss_parts": [
                        [
                          2.7844996452331543,
                          2.8281006813049316
                        ],
                        [
                          2.7844996452331543,
                          2.8281006813049316
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.00961671257391572,
                        0.010542615782469511,
                        0.009954222245141864,
                        0.009643624071031809
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 5.059907106150517,
                      "detail_logit_rms": 0.5079174369253415,
                      "detail_rms": 0.9996026526678977,
                      "detail_weight": 0.5807569764268005,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.07202044129371643,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.107926610293104,
                        2.3413300004736652,
                        10.962395504499467,
                        2.726778738011293
                      ],
                      "head_grad_cos": [
                        0.4565994135079614,
                        0.4139912167123094,
                        0.43589245031359175
                      ],
                      "loss_by_route": [
                        1.175328254699707,
                        1.1188747882843018,
                        1.1280698776245117,
                        1.1793427467346191
                      ],
                      "raw_loss_parts": [
                        [
                          2.4450297355651855,
                          2.0243887901306152
                        ],
                        [
                          2.508852481842041,
                          2.2249605655670166
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013615295174531639,
                        0.0115461484529078,
                        0.012324009876465425,
                        0.012264509685337543
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 2.8963660493686407,
                      "detail_logit_rms": 0.8602647725379449,
                      "detail_rms": 0.999382849081054,
                      "detail_weight": 1.0762585529985722,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.044948920607566833,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.100544273097386,
                        1.4366745372140954,
                        8.1948122469309,
                        1.2152002032395963
                      ],
                      "head_grad_cos": [
                        0.22788009377898935,
                        0.15525215471429507,
                        0.2560077981235801
                      ],
                      "loss_by_route": [
                        0.717204749584198,
                        0.6793367862701416,
                        0.6583118438720703,
                        0.6772818565368652
                      ],
                      "raw_loss_parts": [
                        [
                          1.5692176818847656,
                          0.8459129333496094
                        ],
                        [
                          1.783955454826355,
                          1.2651844024658203
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012021554401144385,
                        0.015477717854082584,
                        0.014396744322539234,
                        0.011908889515325427
                      ],
                      "route_gradient_error": 9.313225746154785e-10,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.055665584968642,
                      "detail_logit_rms": 0.800489785036224,
                      "detail_rms": 0.9993087901544547,
                      "detail_weight": 1.1819518381447036,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.03770233318209648,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        10.803604510129748,
                        1.4290890997107772,
                        6.620937808932195,
                        0.8504158334728101
                      ],
                      "head_grad_cos": [
                        0.34737196495173706,
                        0.1657658975612899,
                        0.2863553263675104
                      ],
                      "loss_by_route": [
                        0.7526137232780457,
                        0.6008497476577759,
                        0.6132253408432007,
                        0.6992571353912354
                      ],
                      "raw_loss_parts": [
                        [
                          1.6415414810180664,
                          0.681318998336792
                        ],
                        [
                          1.9541270732879639,
                          1.0549042224884033
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01486421562731266,
                        0.012397384092764696,
                        0.01313051744364202,
                        0.015157196110521909
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed14-outer1": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.003834762253875,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9995980119172385,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08962290734052658,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.4925105668173,
                        1.6742883213150455,
                        10.876366111765602,
                        3.08248602307394
                      ],
                      "head_grad_cos": [
                        0.4283812069264015,
                        0.42582427530801503,
                        0.45557331926061684
                      ],
                      "loss_by_route": [
                        1.4124724864959717,
                        1.3801605701446533,
                        1.4163849353790283,
                        1.3947968482971191
                      ],
                      "raw_loss_parts": [
                        [
                          2.7728679180145264,
                          2.830946922302246
                        ],
                        [
                          2.7728679180145264,
                          2.830946922302246
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009614423383027315,
                        0.010506663704290986,
                        0.009919837350025773,
                        0.009604361839592457
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 5.233925359231835,
                      "detail_logit_rms": 0.5820170768528059,
                      "detail_rms": 0.9995937339100152,
                      "detail_weight": 0.5796498184875182,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.07317257672548294,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.518172310834698,
                        2.5096908436886887,
                        15.076155901882192,
                        2.672343979978694
                      ],
                      "head_grad_cos": [
                        0.42539962665622766,
                        0.42195087495616823,
                        0.4251824973308021
                      ],
                      "loss_by_route": [
                        1.1889703273773193,
                        1.1276140213012695,
                        1.1511833667755127,
                        1.1815838813781738
                      ],
                      "raw_loss_parts": [
                        [
                          2.4691407680511475,
                          2.057401418685913
                        ],
                        [
                          2.469755172729492,
                          2.302406072616577
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01210219954373315,
                        0.013236261438578367,
                        0.012847721576690674,
                        0.013996738940477371
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 2.901314238380632,
                      "detail_logit_rms": 0.8346668093416982,
                      "detail_rms": 0.9993801993041821,
                      "detail_weight": 1.0667511573909743,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.0427258126437664,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.301188645600863,
                        1.3744197400579117,
                        8.68016466362022,
                        1.1370970668260603
                      ],
                      "head_grad_cos": [
                        0.1827204799321282,
                        0.16501913907126625,
                        0.267385588205049
                      ],
                      "loss_by_route": [
                        0.6418269872665405,
                        0.6344891786575317,
                        0.5403546094894409,
                        0.6029247045516968
                      ],
                      "raw_loss_parts": [
                        [
                          1.3335644006729126,
                          0.8202109336853027
                        ],
                        [
                          1.475480318069458,
                          1.2099355459213257
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01361893373541534,
                        0.014806616120040417,
                        0.01201902818866074,
                        0.014816626848187298
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 2.8093266615498402,
                      "detail_logit_rms": 0.7844310038741873,
                      "detail_rms": 0.9992864016337955,
                      "detail_weight": 1.1491904865979712,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04097934067249298,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        10.346976434136986,
                        1.309325159985681,
                        6.825229525184272,
                        0.8779609232107544
                      ],
                      "head_grad_cos": [
                        0.24497101517598552,
                        0.23102278847959906,
                        0.22455869821446386
                      ],
                      "loss_by_route": [
                        0.5855007171630859,
                        0.49041396379470825,
                        0.6082925796508789,
                        0.5564199686050415
                      ],
                      "raw_loss_parts": [
                        [
                          1.2400543689727783,
                          0.7550545930862427
                        ],
                        [
                          1.592505931854248,
                          0.8936396837234497
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01465846915380098,
                        0.013023956678807735,
                        0.014334400507237888,
                        0.012692528704064898
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed14-outer2": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.124385941404767,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9996045546119134,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08970877528190613,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.156608466944705,
                        1.685353954287381,
                        10.193297237602952,
                        3.0173597809083517
                      ],
                      "head_grad_cos": [
                        0.4280581403386592,
                        0.4161869440503323,
                        0.45032933754848714
                      ],
                      "loss_by_route": [
                        1.4162343740463257,
                        1.3816807270050049,
                        1.4183778762817383,
                        1.3925981521606445
                      ],
                      "raw_loss_parts": [
                        [
                          2.773362398147583,
                          2.835528612136841
                        ],
                        [
                          2.773362398147583,
                          2.835528612136841
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.00964107527397573,
                        0.01053962018340826,
                        0.009968492202460766,
                        0.009614820592105389
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 5.4018190574752145,
                      "detail_logit_rms": 0.5098897880627266,
                      "detail_rms": 0.9996576342231603,
                      "detail_weight": 0.5602723565914454,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.07689578086137772,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.1880954651082964,
                        2.5185104473377153,
                        12.532226082164286,
                        2.9917862916646043
                      ],
                      "head_grad_cos": [
                        0.443697108776964,
                        0.4327162469012402,
                        0.46030470920633215
                      ],
                      "loss_by_route": [
                        1.1896774768829346,
                        1.1891295909881592,
                        1.1757001876831055,
                        1.247295618057251
                      ],
                      "raw_loss_parts": [
                        [
                          2.411892890930176,
                          2.247429847717285
                        ],
                        [
                          2.5028653144836426,
                          2.441417694091797
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.013787817326374352,
                        0.011207049479708076,
                        0.012893448511022143,
                        0.012709737056866288
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.05521138715913,
                      "detail_logit_rms": 0.8309511172775647,
                      "detail_rms": 0.9994087532106541,
                      "detail_weight": 1.0557011668936425,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04474703595042229,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        10.244326621632059,
                        1.788725496357349,
                        9.669553113522117,
                        1.091838138748911
                      ],
                      "head_grad_cos": [
                        0.2793085224623442,
                        0.2868183871667312,
                        0.410778869796951
                      ],
                      "loss_by_route": [
                        0.6890178918838501,
                        0.671664834022522,
                        0.6083196401596069,
                        0.6427185535430908
                      ],
                      "raw_loss_parts": [
                        [
                          1.4767119884490967,
                          0.8855105638504028
                        ],
                        [
                          1.6526837348937988,
                          1.2085356712341309
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013477853359290748,
                        0.014172429218888283,
                        0.011536852805875242,
                        0.013631244248244911
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 2.8841109818353963,
                      "detail_logit_rms": 0.874125556286534,
                      "detail_rms": 0.999285379398311,
                      "detail_weight": 1.1428066391633278,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.039763063192367554,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.123746177566524,
                        1.0844287343055714,
                        6.503376038659295,
                        0.7593347301514091
                      ],
                      "head_grad_cos": [
                        0.32911429989945934,
                        0.003581444339765566,
                        0.0683318011782964
                      ],
                      "loss_by_route": [
                        0.695751428604126,
                        0.5299981236457825,
                        0.5719600319862366,
                        0.5040441751480103
                      ],
                      "raw_loss_parts": [
                        [
                          1.3584939241409302,
                          0.680214524269104
                        ],
                        [
                          1.6251014471054077,
                          0.9396977424621582
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014753332128748298,
                        0.013995378627441823,
                        0.013778282940620556,
                        0.011033379938453436
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed14-outer3": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.484407790858443,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9995760620877028,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08898817747831345,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.808723815917811,
                        1.6822205880967054,
                        9.399483176952529,
                        3.052953384325614
                      ],
                      "head_grad_cos": [
                        0.4167095135440215,
                        0.44301377001481584,
                        0.45077825611947464
                      ],
                      "loss_by_route": [
                        1.4020705223083496,
                        1.379902720451355,
                        1.4042481184005737,
                        1.3832776546478271
                      ],
                      "raw_loss_parts": [
                        [
                          2.7693119049072266,
                          2.800187349319458
                        ],
                        [
                          2.7693119049072266,
                          2.800187349319458
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009529069066047668,
                        0.010406697168946266,
                        0.009818435180932283,
                        0.009529935661703348
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 5.0002052633579925,
                      "detail_logit_rms": 0.5099582524288885,
                      "detail_rms": 0.9996385137450627,
                      "detail_weight": 0.5676396024478657,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.07460958510637283,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.612894759168654,
                        2.6225494104821094,
                        11.108625190921087,
                        2.876601332834767
                      ],
                      "head_grad_cos": [
                        0.4255357036493672,
                        0.42836732100447933,
                        0.43261099857071106
                      ],
                      "loss_by_route": [
                        1.1454920768737793,
                        1.0853168964385986,
                        1.1998642683029175,
                        1.2125582695007324
                      ],
                      "raw_loss_parts": [
                        [
                          2.3276262283325195,
                          2.139455795288086
                        ],
                        [
                          2.405219554901123,
                          2.4141616821289062
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011528364848345518,
                        0.012585838790982962,
                        0.011755263549275696,
                        0.011984993238002062
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.1137693952669556,
                      "detail_logit_rms": 0.9115615878896779,
                      "detail_rms": 0.999369352063518,
                      "detail_weight": 1.0643145214871903,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.048897549510002136,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.923754494702836,
                        1.710352762949609,
                        9.705752079764432,
                        1.3203490511262013
                      ],
                      "head_grad_cos": [
                        0.3649736734323448,
                        0.3216527008975914,
                        0.3545264131633775
                      ],
                      "loss_by_route": [
                        0.6374791860580444,
                        0.605878472328186,
                        0.5989564657211304,
                        0.6040817499160767
                      ],
                      "raw_loss_parts": [
                        [
                          1.1452677249908447,
                          0.9952874183654785
                        ],
                        [
                          1.6243566274642944,
                          1.1278799772262573
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011327055864967406,
                        0.01352419437989738,
                        0.012316795997321606,
                        0.015177986756953032
                      ],
                      "route_gradient_error": 9.313225746154785e-10,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 2.852421550849586,
                      "detail_logit_rms": 0.8073005653841482,
                      "detail_rms": 0.9992820505655653,
                      "detail_weight": 1.1564929999659117,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.042450305074453354,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.508169173035334,
                        1.1284450331679194,
                        8.104198324161802,
                        1.1960761295079676
                      ],
                      "head_grad_cos": [
                        0.36066675680885774,
                        0.11543096090116592,
                        0.3549606983784599
                      ],
                      "loss_by_route": [
                        0.679795503616333,
                        0.5598474740982056,
                        0.5185869932174683,
                        0.5785622596740723
                      ],
                      "raw_loss_parts": [
                        [
                          1.3279930353164673,
                          0.813755452632904
                        ],
                        [
                          1.5406403541564941,
                          0.9911956787109375
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.014186972752213478,
                        0.013378208270296454,
                        0.014704732690006495,
                        0.0142927750130184
                      ],
                      "route_gradient_error": 9.313225746154785e-10,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed14-outer4": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.449573547110972,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9995589219776911,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08841973543167114,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.314274284641524,
                        1.789995302468411,
                        11.84219276265536,
                        3.0431136044475044
                      ],
                      "head_grad_cos": [
                        0.4339164438884339,
                        0.4433089731279127,
                        0.46198651828114967
                      ],
                      "loss_by_route": [
                        1.3979742527008057,
                        1.381687879562378,
                        1.394885540008545,
                        1.3872019052505493
                      ],
                      "raw_loss_parts": [
                        [
                          2.7879085540771484,
                          2.7738406658172607
                        ],
                        [
                          2.7879085540771484,
                          2.7738406658172607
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009514620993286371,
                        0.010391549672931433,
                        0.009784922702237964,
                        0.009917167481034994
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 5.2689301718624755,
                      "detail_logit_rms": 0.4948358630285873,
                      "detail_rms": 0.9995927580937943,
                      "detail_weight": 0.5635155513968381,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.0788528323173523,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.656955902767243,
                        2.6820198400735054,
                        8.866715143485557,
                        2.5799400180854026
                      ],
                      "head_grad_cos": [
                        0.41571884404412174,
                        0.409836054242677,
                        0.4297663120601627
                      ],
                      "loss_by_route": [
                        1.187690258026123,
                        1.1871058940887451,
                        1.2147819995880127,
                        1.1993530988693237
                      ],
                      "raw_loss_parts": [
                        [
                          2.262423038482666,
                          2.4124202728271484
                        ],
                        [
                          2.387960910797119,
                          2.5150580406188965
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011772310826927423,
                        0.012032801285386086,
                        0.012123682536184788,
                        0.011457288404926658
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 2.9877739999413673,
                      "detail_logit_rms": 0.86767354555949,
                      "detail_rms": 0.9992724438224729,
                      "detail_weight": 1.0761533563813066,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04725313559174538,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.348661301439286,
                        1.541569723137157,
                        7.115474276163043,
                        0.9846439966978617
                      ],
                      "head_grad_cos": [
                        0.23603236872057842,
                        0.21566503656647917,
                        0.16658502831678496
                      ],
                      "loss_by_route": [
                        0.6131746768951416,
                        0.5000322461128235,
                        0.5451251268386841,
                        0.6044062376022339
                      ],
                      "raw_loss_parts": [
                        [
                          1.0801759958267212,
                          0.9059903025627136
                        ],
                        [
                          1.418631911277771,
                          1.120678424835205
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012251661508344114,
                        0.012501196935772896,
                        0.012682682398008183,
                        0.015226314623063786
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.0791739139826744,
                      "detail_logit_rms": 0.8229404550204262,
                      "detail_rms": 0.9992225202674225,
                      "detail_weight": 1.1597752694508598,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.048738911747932434,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.595170478577602,
                        1.1775000433632137,
                        8.775531871179094,
                        1.179129798222156
                      ],
                      "head_grad_cos": [
                        0.3128020089337838,
                        0.13568425189981714,
                        0.45174405174192434
                      ],
                      "loss_by_route": [
                        0.7523525357246399,
                        0.5098886489868164,
                        0.5383457541465759,
                        0.6430699825286865
                      ],
                      "raw_loss_parts": [
                        [
                          1.2654832601547241,
                          0.975247323513031
                        ],
                        [
                          1.3790894746780396,
                          1.2674939632415771
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01307946557062678,
                        0.01335436973005244,
                        0.014118908962700516,
                        0.013772937789326534
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed14-outer5": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.512585134946232,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9995772151129058,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08749599009752274,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.679523117343693,
                        1.8286883200340163,
                        10.479970661115756,
                        2.914818512149959
                      ],
                      "head_grad_cos": [
                        0.42924413153958685,
                        0.4313932462303685,
                        0.45114016213814523
                      ],
                      "loss_by_route": [
                        1.3849513530731201,
                        1.379781723022461,
                        1.3920875787734985,
                        1.3714544773101807
                      ],
                      "raw_loss_parts": [
                        [
                          2.7996912002563477,
                          2.728583812713623
                        ],
                        [
                          2.7996912002563477,
                          2.728583812713623
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009633555542677641,
                        0.010563415009528399,
                        0.009976795641705394,
                        0.01002849591895938
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 5.1615891530346865,
                      "detail_logit_rms": 0.43480377078121224,
                      "detail_rms": 0.9996278665507939,
                      "detail_weight": 0.5654900707212903,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.07249303162097931,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        5.076450547166144,
                        3.1495419043686446,
                        7.248157959669356,
                        2.324027458700286
                      ],
                      "head_grad_cos": [
                        0.41220342577959174,
                        0.49109998229628976,
                        0.4521971860114084
                      ],
                      "loss_by_route": [
                        1.1314754486083984,
                        1.1187639236450195,
                        1.1694868803024292,
                        1.1621962785720825
                      ],
                      "raw_loss_parts": [
                        [
                          2.279421091079712,
                          2.0507235527038574
                        ],
                        [
                          2.4926910400390625,
                          2.3410096168518066
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01141442358493805,
                        0.012011125683784485,
                        0.012959292624145746,
                        0.011518653482198715
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 2.6813400584732388,
                      "detail_logit_rms": 0.8687944625292005,
                      "detail_rms": 0.9992988271968466,
                      "detail_weight": 1.1029766116446416,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04520939290523529,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.9073235813332525,
                        1.375625718026211,
                        7.385825403604196,
                        0.9779531836029045
                      ],
                      "head_grad_cos": [
                        0.17003074944974622,
                        0.2529018946366527,
                        0.2567094388400546
                      ],
                      "loss_by_route": [
                        0.5423606038093567,
                        0.5185506939888,
                        0.4746238887310028,
                        0.5993555784225464
                      ],
                      "raw_loss_parts": [
                        [
                          1.0576419830322266,
                          0.843109667301178
                        ],
                        [
                          1.3994030952453613,
                          0.969626784324646
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01517349248751998,
                        0.012451704125851393,
                        0.01246037264354527,
                        0.01540942440260551
                      ],
                      "route_gradient_error": 9.313225746154785e-10,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.121096235778684,
                      "detail_logit_rms": 0.8896124936119256,
                      "detail_rms": 0.9992695945451037,
                      "detail_weight": 1.188962046762977,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.050523918122053146,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        10.057262484997864,
                        0.9771484530773668,
                        10.436203003002024,
                        1.8935740149232125
                      ],
                      "head_grad_cos": [
                        0.4001754442601029,
                        0.4320185498284005,
                        0.5315599815215134
                      ],
                      "loss_by_route": [
                        0.7483769655227661,
                        0.5780796408653259,
                        0.5775455832481384,
                        0.6095808744430542
                      ],
                      "raw_loss_parts": [
                        [
                          1.1534019708633423,
                          1.0826160907745361
                        ],
                        [
                          1.3317928314208984,
                          1.4593554735183716
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014272490749135613,
                        0.01312997801869642,
                        0.014368724194355309,
                        0.013803131878376007
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed14-outer6": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.457661895716358,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9995764805870072,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08735670894384384,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.271925183263405,
                        1.8260011918490122,
                        9.693506258923291,
                        2.8474921674639884
                      ],
                      "head_grad_cos": [
                        0.4098162766251906,
                        0.413766656194279,
                        0.4386780869776131
                      ],
                      "loss_by_route": [
                        1.3739665746688843,
                        1.3836380243301392,
                        1.3896753787994385,
                        1.366918683052063
                      ],
                      "raw_loss_parts": [
                        [
                          2.7921054363250732,
                          2.722093105316162
                        ],
                        [
                          2.7921054363250732,
                          2.722093105316162
                        ]
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.009565477259457111,
                        0.010502279037609696,
                        0.009892012225463986,
                        0.009985607117414474
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.945471358466056,
                      "detail_logit_rms": 0.46792512895964056,
                      "detail_rms": 0.9996176017181041,
                      "detail_weight": 0.5326641969524961,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.07311984151601791,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.136102201148126,
                        3.086243616205912,
                        9.533073850118122,
                        2.0756029307633157
                      ],
                      "head_grad_cos": [
                        0.414944820356155,
                        0.4774385703452553,
                        0.4265840996981788
                      ],
                      "loss_by_route": [
                        1.1303963661193848,
                        1.138044834136963,
                        1.138604760169983,
                        1.1401945352554321
                      ],
                      "raw_loss_parts": [
                        [
                          2.213226318359375,
                          2.0660176277160645
                        ],
                        [
                          2.489229202270508,
                          2.3260080814361572
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011711764527717605,
                        0.013282157306093723,
                        0.01224348577670753,
                        0.009831706993281841
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 2.7945359074784895,
                      "detail_logit_rms": 0.8570149620577853,
                      "detail_rms": 0.999333029697613,
                      "detail_weight": 1.0447635815905456,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04647992551326752,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.028830968449795,
                        1.3672956189353869,
                        7.723279059214506,
                        1.2649661242076977
                      ],
                      "head_grad_cos": [
                        0.21937420407944305,
                        0.22073834392875868,
                        0.305430186802512
                      ],
                      "loss_by_route": [
                        0.5967670679092407,
                        0.518805980682373,
                        0.5297845602035522,
                        0.5894384384155273
                      ],
                      "raw_loss_parts": [
                        [
                          1.0054192543029785,
                          0.9054563641548157
                        ],
                        [
                          1.3966217041015625,
                          1.1620948314666748
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012777107876900118,
                        0.012146662455052137,
                        0.0127010652795434,
                        0.013840102590620518
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.410856620701827,
                      "detail_logit_rms": 0.8390414298060219,
                      "detail_rms": 0.9991903667975249,
                      "detail_weight": 1.144459765982741,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04720388352870941,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.518328177231865,
                        1.218507966534407,
                        9.739620348926987,
                        1.322070113744006
                      ],
                      "head_grad_cos": [
                        0.46619145116390537,
                        0.18275496248158585,
                        0.4207138207210857
                      ],
                      "loss_by_route": [
                        0.7617747783660889,
                        0.6298558712005615,
                        0.7055651545524597,
                        0.6241236329078674
                      ],
                      "raw_loss_parts": [
                        [
                          1.443427324295044,
                          0.9514321088790894
                        ],
                        [
                          1.5527523756027222,
                          1.49502694606781
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015253647117788205,
                        0.015060033947520424,
                        0.013197639142163098,
                        0.014325306809041649
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed14-outer7": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.380311740262352,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9996012133231683,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08835472911596298,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.954628758881048,
                        1.853977662033095,
                        8.479639759234775,
                        2.763839567233676
                      ],
                      "head_grad_cos": [
                        0.38623645127582507,
                        0.39172726671006997,
                        0.39934687602648566
                      ],
                      "loss_by_route": [
                        1.386742353439331,
                        1.3943774700164795,
                        1.391850471496582,
                        1.3919153213500977
                      ],
                      "raw_loss_parts": [
                        [
                          2.797278881072998,
                          2.7676072120666504
                        ],
                        [
                          2.797278881072998,
                          2.7676072120666504
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009207327384501696,
                        0.010618315543979406,
                        0.009861476253718138,
                        0.01006048102863133
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.696699004270315,
                      "detail_logit_rms": 0.5429098029282996,
                      "detail_rms": 0.9996484386741036,
                      "detail_weight": 0.5976177553453658,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.06800151616334915,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        5.534581121747726,
                        2.7340005097714024,
                        8.24290391765804,
                        2.515954326189503
                      ],
                      "head_grad_cos": [
                        0.39520065559901385,
                        0.4045749507952744,
                        0.4114510404224253
                      ],
                      "loss_by_route": [
                        1.038683295249939,
                        1.0811073780059814,
                        1.0362334251403809,
                        1.1319365501403809
                      ],
                      "raw_loss_parts": [
                        [
                          2.082139253616333,
                          1.8354414701461792
                        ],
                        [
                          2.445305824279785,
                          2.2130351066589355
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01118423673324287,
                        0.012968010472832248,
                        0.01196138618979603,
                        0.01225862861610949
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.6293880100820233,
                      "detail_logit_rms": 0.9750445166072821,
                      "detail_rms": 0.999327127616468,
                      "detail_weight": 1.0800900195795813,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.056270938366651535,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.127447004875721,
                        1.6024203493512494,
                        9.503620364900312,
                        1.4944955195307363
                      ],
                      "head_grad_cos": [
                        0.24738840647518862,
                        0.26084056492323715,
                        0.243437777444433
                      ],
                      "loss_by_route": [
                        0.7316768169403076,
                        0.628780722618103,
                        0.6161501407623291,
                        0.7503328919410706
                      ],
                      "raw_loss_parts": [
                        [
                          1.134700059890747,
                          1.3287887573242188
                        ],
                        [
                          1.5928210020065308,
                          1.397571325302124
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012605455820448697,
                        0.013724108059705031,
                        0.01265309687005356,
                        0.013406722864601761
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.2366818671531234,
                      "detail_logit_rms": 0.8888671577375417,
                      "detail_rms": 0.9992046312353978,
                      "detail_weight": 1.174857280329076,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.046584390103816986,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.10172929171606,
                        1.0861726295860612,
                        10.285307350643956,
                        1.4175813463412337
                      ],
                      "head_grad_cos": [
                        0.486105823312828,
                        0.5350263031227765,
                        0.5172845694183568
                      ],
                      "loss_by_route": [
                        0.7299914360046387,
                        0.6291399598121643,
                        0.6392545700073242,
                        0.6505149602890015
                      ],
                      "raw_loss_parts": [
                        [
                          1.402320146560669,
                          0.9046199321746826
                        ],
                        [
                          1.4372012615203857,
                          1.5536606311798096
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015471657841771957,
                        0.014439597514865454,
                        0.014173260540701449,
                        0.011129753780551255
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed14-outer8": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.341826543026281,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9995951095696977,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08867983520030975,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.055245700153526,
                        1.8536326922849056,
                        8.167594264034955,
                        2.8290667540733803
                      ],
                      "head_grad_cos": [
                        0.3922307227464566,
                        0.4015133331761607,
                        0.3964268249157079
                      ],
                      "loss_by_route": [
                        1.4045432806015015,
                        1.387183666229248,
                        1.3711514472961426,
                        1.4005290269851685
                      ],
                      "raw_loss_parts": [
                        [
                          2.7788660526275635,
                          2.784541606903076
                        ],
                        [
                          2.7788660526275635,
                          2.784541606903076
                        ]
                      ],
                      "reconstructed_loss_error": 1.430511474609375e-06,
                      "route_common_abs": [
                        0.009424029616639018,
                        0.010204439517110586,
                        0.00988831534050405,
                        0.010150664718821645
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.52831662782155,
                      "detail_logit_rms": 0.5116456472276616,
                      "detail_rms": 0.9996907644022078,
                      "detail_weight": 0.5644021525933562,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.06464476883411407,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.823313417375159,
                        3.271378481230982,
                        14.520198037035037,
                        2.6074141107039264
                      ],
                      "head_grad_cos": [
                        0.5488820579887265,
                        0.5601991744656813,
                        0.5711220122207663
                      ],
                      "loss_by_route": [
                        1.031034231185913,
                        1.0128201246261597,
                        0.9836989641189575,
                        1.0258677005767822
                      ],
                      "raw_loss_parts": [
                        [
                          2.031379461288452,
                          1.679200291633606
                        ],
                        [
                          2.261544942855835,
                          2.1347177028656006
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012178413453511894,
                        0.012506995117291808,
                        0.012409724993631244,
                        0.010176415205933154
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.2032897428595555,
                      "detail_logit_rms": 0.9302119353277666,
                      "detail_rms": 0.9992605274114311,
                      "detail_weight": 1.0582394119522218,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04788060486316681,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.22857304713355,
                        1.2981577304304783,
                        7.976696358619244,
                        1.2020226567821934
                      ],
                      "head_grad_cos": [
                        0.2599323024303761,
                        0.21832135791065754,
                        0.3591974005043844
                      ],
                      "loss_by_route": [
                        0.6768099069595337,
                        0.542747974395752,
                        0.6873471736907959,
                        0.6473087668418884
                      ],
                      "raw_loss_parts": [
                        [
                          1.2732577323913574,
                          0.9347208738327026
                        ],
                        [
                          1.534629225730896,
                          1.365820050239563
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013415935914963484,
                        0.013398819835856557,
                        0.014705805806443095,
                        0.01218868351134006
                      ],
                      "route_gradient_error": 9.313225746154785e-10,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 2.984602525729565,
                      "detail_logit_rms": 0.8489350657951188,
                      "detail_rms": 0.999115982443209,
                      "detail_weight": 1.148751103060436,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04421002417802811,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.922028201206052,
                        0.948378338316993,
                        9.420812049740784,
                        1.0126207975245174
                      ],
                      "head_grad_cos": [
                        0.3039748598958403,
                        0.35464999091039406,
                        0.27005776702730233
                      ],
                      "loss_by_route": [
                        0.6278394460678101,
                        0.6219736933708191,
                        0.5121196508407593,
                        0.5686468482017517
                      ],
                      "raw_loss_parts": [
                        [
                          1.1980305910110474,
                          0.8222077488899231
                        ],
                        [
                          1.4644503593444824,
                          1.1764706373214722
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011286917884717695,
                        0.014909289340721443,
                        0.014057250169571489,
                        0.013597593206213787
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed15-outer0": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.62231283450593,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9994897622810858,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.09010899066925049,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.400940676531036,
                        1.7506894647691247,
                        8.866310944355593,
                        3.924842270841425
                      ],
                      "head_grad_cos": [
                        0.5318286456675572,
                        0.539822096562656,
                        0.5541150417571098
                      ],
                      "loss_by_route": [
                        1.4212350845336914,
                        1.428375244140625,
                        1.394073247909546,
                        1.4160065650939941
                      ],
                      "raw_loss_parts": [
                        [
                          2.8041224479675293,
                          2.855567693710327
                        ],
                        [
                          2.8041224479675293,
                          2.855567693710327
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009737883228808641,
                        0.010332293342798948,
                        0.010453231167048216,
                        0.010029773693531752
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.395237165749181,
                      "detail_logit_rms": 0.58555520429759,
                      "detail_rms": 0.9995457100160163,
                      "detail_weight": 0.5784159810548838,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.060764554888010025,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.455099113920516,
                        2.044374494930912,
                        7.987525385765493,
                        1.8969215816562617
                      ],
                      "head_grad_cos": [
                        0.3087271974438721,
                        0.4139969970920231,
                        0.3321126055476249
                      ],
                      "loss_by_route": [
                        0.968567430973053,
                        1.0402389764785767,
                        0.9330152273178101,
                        0.9933744668960571
                      ],
                      "raw_loss_parts": [
                        [
                          2.1214346885681152,
                          1.4819170236587524
                        ],
                        [
                          2.321220636367798,
                          1.9458198547363281
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012503848411142826,
                        0.013150322367437184,
                        0.013342068530619144,
                        0.012874034349806607
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.821229345774684,
                      "detail_logit_rms": 0.8550618577972092,
                      "detail_rms": 0.9993038492179471,
                      "detail_weight": 1.1086597629004153,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04991937801241875,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.665437634305334,
                        2.19250010906689,
                        10.739672294204713,
                        1.9420921466882046
                      ],
                      "head_grad_cos": [
                        0.2789493628001877,
                        0.293929394504438,
                        0.3858338462404395
                      ],
                      "loss_by_route": [
                        0.7638855576515198,
                        0.7741469144821167,
                        0.9060742855072021,
                        0.6328495740890503
                      ],
                      "raw_loss_parts": [
                        [
                          1.9444661140441895,
                          1.050334095954895
                        ],
                        [
                          1.8812172412872314,
                          1.277895212173462
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01427689880352645,
                        0.012894087354652584,
                        0.01542828396335949,
                        0.013823879649862647
                      ],
                      "route_gradient_error": 9.313225746154785e-10,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.034178849733315,
                      "detail_logit_rms": 0.9184251605753634,
                      "detail_rms": 0.9992524632413491,
                      "detail_weight": 1.2105855912581285,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.03923846036195755,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        12.66963242816631,
                        1.3854678982948572,
                        10.85862404828755,
                        1.228506136986415
                      ],
                      "head_grad_cos": [
                        0.45930211888491035,
                        0.40301613953536913,
                        0.5174837031608321
                      ],
                      "loss_by_route": [
                        0.6560460329055786,
                        0.5962253212928772,
                        0.6216894388198853,
                        0.6057246923446655
                      ],
                      "raw_loss_parts": [
                        [
                          1.4096425771713257,
                          0.6794984936714172
                        ],
                        [
                          1.868530035018921,
                          1.0017000436782837
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.012900334753794596,
                        0.014315844513475895,
                        0.014926664371159859,
                        0.01492438034620136
                      ],
                      "route_gradient_error": 9.313225746154785e-10,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed15-outer1": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.538419513290627,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9995160742596659,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.09043020009994507,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        5.693262897259096,
                        1.6799927083444064,
                        8.415344868108368,
                        3.7291728480247976
                      ],
                      "head_grad_cos": [
                        0.5023069128458837,
                        0.4955420788090944,
                        0.5281491099757433
                      ],
                      "loss_by_route": [
                        1.4238876104354858,
                        1.4413131475448608,
                        1.3954691886901855,
                        1.415794849395752
                      ],
                      "raw_loss_parts": [
                        [
                          2.805798053741455,
                          2.870666742324829
                        ],
                        [
                          2.805798053741455,
                          2.870666742324829
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009732212871313095,
                        0.010273253079503775,
                        0.010420046048238873,
                        0.010041158413514495
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.534455270107678,
                      "detail_logit_rms": 0.5632116766538215,
                      "detail_rms": 0.9995123286711535,
                      "detail_weight": 0.5733757998973781,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.05627928674221039,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.454540266101815,
                        1.7705457537264542,
                        11.498491554191085,
                        2.320387447772859
                      ],
                      "head_grad_cos": [
                        0.2911704495705182,
                        0.3348055857721369,
                        0.3729870152096213
                      ],
                      "loss_by_route": [
                        0.901293933391571,
                        0.9360878467559814,
                        0.8923486471176147,
                        0.9230561256408691
                      ],
                      "raw_loss_parts": [
                        [
                          1.9186136722564697,
                          1.3477675914764404
                        ],
                        [
                          2.1362438201904297,
                          1.9029481410980225
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012617426924407482,
                        0.013583103194832802,
                        0.012878021225333214,
                        0.012606570962816477
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.5962342951014246,
                      "detail_logit_rms": 0.8754799227932514,
                      "detail_rms": 0.9992422147643074,
                      "detail_weight": 1.0885466009116187,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.050789494067430496,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.647474093779064,
                        2.3292885964677943,
                        9.385690238872488,
                        1.9046779548443382
                      ],
                      "head_grad_cos": [
                        0.40244158040880007,
                        0.4401374747059741,
                        0.3733822086743108
                      ],
                      "loss_by_route": [
                        0.6805367469787598,
                        0.7633891105651855,
                        0.819179356098175,
                        0.6096609234809875
                      ],
                      "raw_loss_parts": [
                        [
                          1.526476502418518,
                          1.0912013053894043
                        ],
                        [
                          1.7673074007034302,
                          1.3605470657348633
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014342366160789766,
                        0.013211191166192293,
                        0.01443919805205951,
                        0.013414949688900446
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 2.8631669823399704,
                      "detail_logit_rms": 1.003740121944385,
                      "detail_rms": 0.999203507076779,
                      "detail_weight": 1.192437386485566,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04820225387811661,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        10.398994292383263,
                        0.9373814833662163,
                        14.636297123469642,
                        1.2045297608225671
                      ],
                      "head_grad_cos": [
                        0.3886220451009444,
                        0.4289323807040072,
                        0.28970911291994017
                      ],
                      "loss_by_route": [
                        0.5618427991867065,
                        0.5347660779953003,
                        0.5646917819976807,
                        0.6196979284286499
                      ],
                      "raw_loss_parts": [
                        [
                          1.023468017578125,
                          0.9493901133537292
                        ],
                        [
                          1.3999946117401123,
                          1.1891446113586426
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012118406011722982,
                        0.01279822108335793,
                        0.012354056913864042,
                        0.014585285447537899
                      ],
                      "route_gradient_error": 9.313225746154785e-10,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed15-outer2": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.598334538921813,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.999519122185567,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.090251125395298,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        5.649158209680701,
                        1.717017585035278,
                        8.389174459462762,
                        3.7052907823586945
                      ],
                      "head_grad_cos": [
                        0.4891886135359882,
                        0.4965206472463524,
                        0.5257081549019336
                      ],
                      "loss_by_route": [
                        1.4253149032592773,
                        1.4338698387145996,
                        1.398876667022705,
                        1.4147639274597168
                      ],
                      "raw_loss_parts": [
                        [
                          2.810458183288574,
                          2.8623673915863037
                        ],
                        [
                          2.810458183288574,
                          2.8623673915863037
                        ]
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.009723490104079247,
                        0.010328253265470266,
                        0.010452899616211653,
                        0.010020729852840304
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.381505737496621,
                      "detail_logit_rms": 0.5938526681392421,
                      "detail_rms": 0.9996352668419993,
                      "detail_weight": 0.560974636434771,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.06500618159770966,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.439730582528941,
                        1.896321360990827,
                        9.42096102683438,
                        2.205653639946396
                      ],
                      "head_grad_cos": [
                        0.30476724024436197,
                        0.39793427595721004,
                        0.35164972499232594
                      ],
                      "loss_by_route": [
                        1.0081126689910889,
                        1.044291615486145,
                        1.019672155380249,
                        1.0612684488296509
                      ],
                      "raw_loss_parts": [
                        [
                          2.0428261756896973,
                          1.6745884418487549
                        ],
                        [
                          2.3382108211517334,
                          2.211064100265503
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.012885227566584945,
                        0.012727889465168118,
                        0.012652049248572439,
                        0.012067197123542428
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.4626102022021383,
                      "detail_logit_rms": 0.8014993394462671,
                      "detail_rms": 0.9993023869844846,
                      "detail_weight": 1.0477221679168178,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.050426483154296875,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.398073217131009,
                        1.8565627990597764,
                        8.601312795108564,
                        1.5637952599913654
                      ],
                      "head_grad_cos": [
                        0.2588683560374688,
                        0.3193549436988851,
                        0.3215514038103258
                      ],
                      "loss_by_route": [
                        0.7342979907989502,
                        0.750434935092926,
                        0.7804659605026245,
                        0.6571370959281921
                      ],
                      "raw_loss_parts": [
                        [
                          1.6106396913528442,
                          1.0944288969039917
                        ],
                        [
                          1.7738374471664429,
                          1.365765929222107
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013513868601876311,
                        0.012765063584083691,
                        0.013716375862713903,
                        0.01406215074005246
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.14073239436318,
                      "detail_logit_rms": 0.9827993223990327,
                      "detail_rms": 0.9993264348805388,
                      "detail_weight": 1.1661971547961134,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04948446527123451,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        11.055497295725862,
                        1.1442998860480529,
                        11.68058422676481,
                        1.478502010846397
                      ],
                      "head_grad_cos": [
                        0.5054892377206504,
                        0.5088834744446202,
                        0.5127823034826284
                      ],
                      "loss_by_route": [
                        0.7676324248313904,
                        0.6671241521835327,
                        0.707994282245636,
                        0.7879701256752014
                      ],
                      "raw_loss_parts": [
                        [
                          1.4690157175064087,
                          1.0338574647903442
                        ],
                        [
                          1.9240992069244385,
                          1.4344695806503296
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01285708438808797,
                        0.014532059846715129,
                        0.013049555127508938,
                        0.015589828719384968
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed15-outer3": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.689316632257123,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9994980681311938,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.09028025716543198,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        5.280871170918017,
                        1.651557251526374,
                        8.173749333631559,
                        3.2765905731646945
                      ],
                      "head_grad_cos": [
                        0.41584757324621735,
                        0.4049089347419057,
                        0.46128137915082046
                      ],
                      "loss_by_route": [
                        1.427231788635254,
                        1.4206370115280151,
                        1.4058282375335693,
                        1.4127635955810547
                      ],
                      "raw_loss_parts": [
                        [
                          2.802100896835327,
                          2.8643598556518555
                        ],
                        [
                          2.802100896835327,
                          2.8643598556518555
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009665720630437136,
                        0.010253245243802667,
                        0.01039164257235825,
                        0.009943444281816483
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.228823171944353,
                      "detail_logit_rms": 0.5728324287690122,
                      "detail_rms": 0.999523869345712,
                      "detail_weight": 0.5704799053140739,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.06496228277683258,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.484327369558636,
                        1.921472015153354,
                        8.093766072213523,
                        2.313671670445913
                      ],
                      "head_grad_cos": [
                        0.3355861052171683,
                        0.38497683993891585,
                        0.39561147594608587
                      ],
                      "loss_by_route": [
                        0.9573605060577393,
                        1.029595136642456,
                        0.9697481989860535,
                        1.0109184980392456
                      ],
                      "raw_loss_parts": [
                        [
                          1.8993829488754272,
                          1.6906745433807373
                        ],
                        [
                          2.1663451194763184,
                          2.178842067718506
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012219686526805162,
                        0.011327508371323347,
                        0.012111496180295944,
                        0.011583551182411611
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.651620599159372,
                      "detail_logit_rms": 0.7678379144319585,
                      "detail_rms": 0.9993798639221537,
                      "detail_weight": 1.0424764138464697,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.05389445275068283,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.483244103006141,
                        2.1618589519092453,
                        11.81306048344067,
                        2.1790383834710587
                      ],
                      "head_grad_cos": [
                        0.4330746500989375,
                        0.43398849392283667,
                        0.32661390951446234
                      ],
                      "loss_by_route": [
                        0.7912589311599731,
                        0.7466318011283875,
                        0.8490779399871826,
                        0.7426121234893799
                      ],
                      "raw_loss_parts": [
                        [
                          1.6752327680587769,
                          1.2320128679275513
                        ],
                        [
                          1.90910804271698,
                          1.4428080320358276
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014459028752753511,
                        0.013524373360269237,
                        0.013137876645942015,
                        0.01523103292569241
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.005151232040057,
                      "detail_logit_rms": 0.9499364950888743,
                      "detail_rms": 0.9992835919728568,
                      "detail_weight": 1.1524660245856937,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04959307983517647,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        10.692790383089713,
                        1.158104880925473,
                        13.677648638086927,
                        1.5938743505495176
                      ],
                      "head_grad_cos": [
                        0.45373349639667626,
                        0.5798666844736156,
                        0.3342206189455993
                      ],
                      "loss_by_route": [
                        0.618490993976593,
                        0.6762518882751465,
                        0.5932031869888306,
                        0.784784197807312
                      ],
                      "raw_loss_parts": [
                        [
                          1.2844611406326294,
                          0.9738270044326782
                        ],
                        [
                          1.8307559490203857,
                          1.2564163208007812
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013413491251412779,
                        0.014680423075333238,
                        0.012482376187108457,
                        0.015510222994978062
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed15-outer4": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.531941249499285,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9994852531407761,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08956222236156464,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        5.074337391059586,
                        1.5348892816222854,
                        8.759684326384189,
                        3.2318266825093755
                      ],
                      "head_grad_cos": [
                        0.3945179218144152,
                        0.3830146089223772,
                        0.44125030716446245
                      ],
                      "loss_by_route": [
                        1.4188714027404785,
                        1.4201995134353638,
                        1.4017869234085083,
                        1.4069504737854004
                      ],
                      "raw_loss_parts": [
                        [
                          2.8173511028289795,
                          2.8304572105407715
                        ],
                        [
                          2.8173511028289795,
                          2.8304572105407715
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009671411477029324,
                        0.01019853982143104,
                        0.010395173216238618,
                        0.009970617713406682
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.319842678166796,
                      "detail_logit_rms": 0.5315101715693124,
                      "detail_rms": 0.9994989743224487,
                      "detail_weight": 0.5549003163877371,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.06533683836460114,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.614687078188193,
                        1.722555556168111,
                        7.631557186178313,
                        2.2753455825397637
                      ],
                      "head_grad_cos": [
                        0.3406196655273728,
                        0.41233990857762953,
                        0.39020676714488156
                      ],
                      "loss_by_route": [
                        1.0167638063430786,
                        1.0745079517364502,
                        1.0039663314819336,
                        1.0474696159362793
                      ],
                      "raw_loss_parts": [
                        [
                          2.0398569107055664,
                          1.710518479347229
                        ],
                        [
                          2.2632336616516113,
                          2.271806001663208
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012098571751266718,
                        0.013168857316486537,
                        0.012967341463081539,
                        0.01237786840647459
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.4343042332059075,
                      "detail_logit_rms": 0.8166398920176087,
                      "detail_rms": 0.9992416992009792,
                      "detail_weight": 1.0821886057966132,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.052599433809518814,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.663766996251036,
                        2.0979289903175244,
                        11.066157858042452,
                        1.5764659931557918
                      ],
                      "head_grad_cos": [
                        0.4545735844557753,
                        0.41493772641179294,
                        0.4093274664701426
                      ],
                      "loss_by_route": [
                        0.7520484924316406,
                        0.6780507564544678,
                        0.7619779109954834,
                        0.7100015878677368
                      ],
                      "raw_loss_parts": [
                        [
                          1.6828161478042603,
                          1.1276237964630127
                        ],
                        [
                          1.747833490371704,
                          1.2458837032318115
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01483556954190135,
                        0.014252569060772657,
                        0.014670722011942416,
                        0.015495075486162357
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.1675733148872043,
                      "detail_logit_rms": 0.9638738610800826,
                      "detail_rms": 0.9991659109084123,
                      "detail_weight": 1.1955584670835355,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.046212468296289444,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        10.9408239511527,
                        1.1542964533898248,
                        10.881244969587247,
                        1.4290016177125568
                      ],
                      "head_grad_cos": [
                        0.46970343056336683,
                        0.4346395132819184,
                        0.4380818756572614
                      ],
                      "loss_by_route": [
                        0.6462055444717407,
                        0.602668285369873,
                        0.6491981744766235,
                        0.6816492676734924
                      ],
                      "raw_loss_parts": [
                        [
                          1.334149956703186,
                          0.888393759727478
                        ],
                        [
                          1.6982314586639404,
                          1.2386674880981445
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014489688444882631,
                        0.014267057180404663,
                        0.01296535599976778,
                        0.015333672985434532
                      ],
                      "route_gradient_error": 9.313225746154785e-10,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed15-outer5": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.498378074425105,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9994751626825925,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08931006491184235,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        4.757854158628986,
                        1.5655916549498132,
                        8.226160628389032,
                        2.8117147957614486
                      ],
                      "head_grad_cos": [
                        0.3497058878880851,
                        0.3247060789763092,
                        0.3715073661192551
                      ],
                      "loss_by_route": [
                        1.415043592453003,
                        1.4196946620941162,
                        1.388182282447815,
                        1.4099512100219727
                      ],
                      "raw_loss_parts": [
                        [
                          2.8153390884399414,
                          2.817532539367676
                        ],
                        [
                          2.8153390884399414,
                          2.817532539367676
                        ]
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.009185659233480692,
                        0.010342443129047751,
                        0.010522636002860963,
                        0.010092225857079029
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.070997815350519,
                      "detail_logit_rms": 0.5718265914967924,
                      "detail_rms": 0.9996862452933203,
                      "detail_weight": 0.5848735944930281,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.06481947004795074,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.582370516144701,
                        1.9802860777835452,
                        7.895698298714683,
                        2.307707443639147
                      ],
                      "head_grad_cos": [
                        0.39823638555017227,
                        0.40072468942013195,
                        0.3836600090587786
                      ],
                      "loss_by_route": [
                        0.9720979928970337,
                        1.0471247434616089,
                        1.0274889469146729,
                        1.0223075151443481
                      ],
                      "raw_loss_parts": [
                        [
                          2.0883541107177734,
                          1.678519368171692
                        ],
                        [
                          2.239044189453125,
                          2.1321206092834473
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011072597932070494,
                        0.012505068094469607,
                        0.011619680793955922,
                        0.012085030786693096
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.766612752881322,
                      "detail_logit_rms": 0.8316996743828665,
                      "detail_rms": 0.9993324249591934,
                      "detail_weight": 1.0765166441939047,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.05310631915926933,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        12.862167391798527,
                        1.8653925829631568,
                        15.659804112458477,
                        1.7745174008128135
                      ],
                      "head_grad_cos": [
                        0.30590353382977264,
                        0.30298911191241323,
                        0.23524390707495207
                      ],
                      "loss_by_route": [
                        0.6922357082366943,
                        0.7417890429496765,
                        0.8392483592033386,
                        0.7675421237945557
                      ],
                      "raw_loss_parts": [
                        [
                          1.6818687915802002,
                          1.2568269968032837
                        ],
                        [
                          1.7738699913024902,
                          1.3690648078918457
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01493278899579309,
                        0.012902806978672743,
                        0.013755636115092784,
                        0.01478023040908738
                      ],
                      "route_gradient_error": 9.313225746154785e-10,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.145002201782113,
                      "detail_logit_rms": 0.9602619437712494,
                      "detail_rms": 0.99929102665097,
                      "detail_weight": 1.1727176654827276,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.05298827216029167,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        12.892003525466418,
                        1.4450986045554826,
                        13.027219058691726,
                        1.590466315750529
                      ],
                      "head_grad_cos": [
                        0.37354995654857315,
                        0.45334490283683804,
                        0.4037829765183091
                      ],
                      "loss_by_route": [
                        0.653579592704773,
                        0.6318104863166809,
                        0.6929160952568054,
                        0.8250141143798828
                      ],
                      "raw_loss_parts": [
                        [
                          1.2858418226242065,
                          1.162414312362671
                        ],
                        [
                          1.831251621246338,
                          1.3271328210830688
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013491770398104563,
                        0.015093991853063926,
                        0.014714030810864642,
                        0.015359076962340623
                      ],
                      "route_gradient_error": 9.313225746154785e-10,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed15-outer6": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.715882970228159,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9994656032210937,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08950874954462051,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        5.7869970276601155,
                        1.5589353067168688,
                        8.518518738877543,
                        3.0665828362533247
                      ],
                      "head_grad_cos": [
                        0.38464289231806276,
                        0.37091289149107026,
                        0.4158033488940467
                      ],
                      "loss_by_route": [
                        1.4173641204833984,
                        1.4142913818359375,
                        1.3952703475952148,
                        1.4168742895126343
                      ],
                      "raw_loss_parts": [
                        [
                          2.8163137435913086,
                          2.827486038208008
                        ],
                        [
                          2.8163137435913086,
                          2.827486038208008
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009366680402308702,
                        0.01022684806957841,
                        0.010429294779896736,
                        0.010232540778815746
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.35498734780804,
                      "detail_logit_rms": 0.505851831874864,
                      "detail_rms": 0.9995018212946295,
                      "detail_weight": 0.5597089371372462,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.06912893056869507,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.095424005574556,
                        1.9428547715497027,
                        9.428356315764676,
                        2.063895518265367
                      ],
                      "head_grad_cos": [
                        0.3068277848266794,
                        0.34307937829935714,
                        0.3486180554756308
                      ],
                      "loss_by_route": [
                        1.0468815565109253,
                        1.0985934734344482,
                        1.0317012071609497,
                        1.0793325901031494
                      ],
                      "raw_loss_parts": [
                        [
                          2.1705234050750732,
                          1.8499350547790527
                        ],
                        [
                          2.310762882232666,
                          2.181796073913574
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01096062851138413,
                        0.0134225869551301,
                        0.011475011939182878,
                        0.013323269900865853
                      ],
                      "route_gradient_error": 9.313225746154785e-10,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.597739293677237,
                      "detail_logit_rms": 0.857735817852278,
                      "detail_rms": 0.9992716789121966,
                      "detail_weight": 1.0797317328632514,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.060073256492614746,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        7.776186334197845,
                        2.1240601058364783,
                        11.891160337052023,
                        1.8070552278651968
                      ],
                      "head_grad_cos": [
                        0.3908265419666057,
                        0.40128436396222306,
                        0.3816029989983229
                      ],
                      "loss_by_route": [
                        0.8071798086166382,
                        0.7136898040771484,
                        0.8206254243850708,
                        0.8046863079071045
                      ],
                      "raw_loss_parts": [
                        [
                          1.6319493055343628,
                          1.4715216159820557
                        ],
                        [
                          1.734211802482605,
                          1.4546799659729004
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01490899795317091,
                        0.013530226307921112,
                        0.014861030666850183,
                        0.015103233734407695
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.256905330326143,
                      "detail_logit_rms": 0.9191502363833876,
                      "detail_rms": 0.9991758363100234,
                      "detail_weight": 1.1709045375903735,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.05210354924201965,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.339010705336012,
                        1.3269242294365993,
                        13.950466044980487,
                        1.7153815164827222
                      ],
                      "head_grad_cos": [
                        0.5268793873694175,
                        0.44388198937837336,
                        0.556889578085129
                      ],
                      "loss_by_route": [
                        0.5915412902832031,
                        0.6691906452178955,
                        0.6414039134979248,
                        0.717788815498352
                      ],
                      "raw_loss_parts": [
                        [
                          1.0961956977844238,
                          1.1877951622009277
                        ],
                        [
                          1.63908851146698,
                          1.3167699575424194
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.00917602761182934,
                        0.013989540981128812,
                        0.015290140498109395,
                        0.012307090713875368
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed15-outer7": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.96027496859587,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9995048567811337,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08913790434598923,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.761577687197006,
                        1.7163171701278825,
                        8.802735036503297,
                        3.2342898891586844
                      ],
                      "head_grad_cos": [
                        0.42030133691347205,
                        0.4175403118072244,
                        0.4603743637317693
                      ],
                      "loss_by_route": [
                        1.4171160459518433,
                        1.4159975051879883,
                        1.4024529457092285,
                        1.4107062816619873
                      ],
                      "raw_loss_parts": [
                        [
                          2.8373491764068604,
                          2.8089232444763184
                        ],
                        [
                          2.8373491764068604,
                          2.8089232444763184
                        ]
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009425548603758216,
                        0.010327470256015658,
                        0.010448679444380105,
                        0.01024960563518107
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.260481175174589,
                      "detail_logit_rms": 0.6001693669880405,
                      "detail_rms": 0.999539629057608,
                      "detail_weight": 0.5984069818351313,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.0691685825586319,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        10.281010159731984,
                        2.9112385649516894,
                        12.289431696234198,
                        1.890544692047297
                      ],
                      "head_grad_cos": [
                        0.42300550499349143,
                        0.4701850827326734,
                        0.44724218300587826
                      ],
                      "loss_by_route": [
                        1.0183523893356323,
                        1.1153827905654907,
                        1.0811107158660889,
                        1.045698642730713
                      ],
                      "raw_loss_parts": [
                        [
                          2.318021297454834,
                          1.8408093452453613
                        ],
                        [
                          2.3150389194488525,
                          2.0472195148468018
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011123103089630604,
                        0.011510891374200583,
                        0.012317039305344224,
                        0.012503263191320002
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.717988558079073,
                      "detail_logit_rms": 0.8380807116596687,
                      "detail_rms": 0.9992724717486072,
                      "detail_weight": 1.0617917473481668,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.05492604896426201,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        11.192806008082497,
                        2.1744073204107375,
                        12.141964552223802,
                        1.8264568001480852
                      ],
                      "head_grad_cos": [
                        0.3915369482295435,
                        0.43267938056803623,
                        0.44079064532587237
                      ],
                      "loss_by_route": [
                        0.7095649242401123,
                        0.7389297485351562,
                        0.8375371694564819,
                        0.8373203277587891
                      ],
                      "raw_loss_parts": [
                        [
                          1.7158219814300537,
                          1.3236496448516846
                        ],
                        [
                          1.7430042028427124,
                          1.4642285108566284
                        ]
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013684466335689649,
                        0.010905758943408728,
                        0.01509570648704539,
                        0.015364329401904797
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.608519097090438,
                      "detail_logit_rms": 0.9172667521718041,
                      "detail_rms": 0.9992828662481167,
                      "detail_weight": 1.1333509640828787,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.055089447647333145,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        10.142255051916454,
                        1.3384621115455297,
                        12.950934153270271,
                        1.7208227000565597
                      ],
                      "head_grad_cos": [
                        0.5048971706877394,
                        0.5326545608504669,
                        0.5245628477348979
                      ],
                      "loss_by_route": [
                        0.7001286745071411,
                        0.7600831985473633,
                        0.7573939561843872,
                        0.6575965881347656
                      ],
                      "raw_loss_parts": [
                        [
                          1.2551095485687256,
                          1.2825525999069214
                        ],
                        [
                          1.7349194288253784,
                          1.477823257446289
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01395752839744091,
                        0.015318646153900772,
                        0.014537325714627514,
                        0.012473801034502685
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    }
                  ],
                  "fit-A-BNCI2014001-seed15-outer8": [
                    {
                      "affine_l2": [],
                      "detail_grad": 5.873242401222131,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9995160619432426,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.08937693387269974,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        6.400602550374988,
                        1.6504051216390354,
                        8.804059149735668,
                        3.337029680545925
                      ],
                      "head_grad_cos": [
                        0.43617081839792876,
                        0.4395710064552846,
                        0.469022740448662
                      ],
                      "loss_by_route": [
                        1.4134697914123535,
                        1.409079670906067,
                        1.4057090282440186,
                        1.4118540287017822
                      ],
                      "raw_loss_parts": [
                        [
                          2.8187472820281982,
                          2.8213651180267334
                        ],
                        [
                          2.8187472820281982,
                          2.8213651180267334
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009480791632086039,
                        0.009943532873876393,
                        0.009831033181399107,
                        0.010427883826196194
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 4.746234156897656,
                      "detail_logit_rms": 0.5682338560295831,
                      "detail_rms": 0.9995884350470996,
                      "detail_weight": 0.5962296268608884,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.06955854594707489,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        10.714232040098448,
                        2.5915385878718764,
                        10.127196611188909,
                        2.1793707235647566
                      ],
                      "head_grad_cos": [
                        0.4349756630013485,
                        0.371233256135828,
                        0.4577642754668926
                      ],
                      "loss_by_route": [
                        1.0987849235534668,
                        1.1538453102111816,
                        1.1141406297683716,
                        1.1343679428100586
                      ],
                      "raw_loss_parts": [
                        [
                          2.497710943222046,
                          1.8479573726654053
                        ],
                        [
                          2.4813790321350098,
                          2.1752307415008545
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013318209850694984,
                        0.014959987514885142,
                        0.012970669427886605,
                        0.015214317565551028
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 3.056548639466086,
                      "detail_logit_rms": 0.8948944947869236,
                      "detail_rms": 0.9993902282795687,
                      "detail_weight": 1.0664140331154477,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04966047778725624,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        9.303387570435081,
                        1.364200009904544,
                        8.832694967220261,
                        1.2185296046335279
                      ],
                      "head_grad_cos": [
                        0.2965831554008786,
                        0.36384310728250624,
                        0.2602803307682461
                      ],
                      "loss_by_route": [
                        0.6640567779541016,
                        0.695972204208374,
                        0.7154563665390015,
                        0.6455762982368469
                      ],
                      "raw_loss_parts": [
                        [
                          1.4581537246704102,
                          1.0228127241134644
                        ],
                        [
                          1.6561017036437988,
                          1.3050551414489746
                        ]
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014165318738378119,
                        0.015000153332948685,
                        0.01469058240763843,
                        0.012788477819412947
                      ],
                      "route_gradient_error": 1.862645149230957e-09,
                      "within_coarse_share": 0.5
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 2.839247686637045,
                      "detail_logit_rms": 0.9689496425129553,
                      "detail_rms": 0.9992450552704383,
                      "detail_weight": 1.1217145211552502,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "ga_detail_gap_l2": 0.04522331431508064,
                      "group_coarse_share": 0.5,
                      "group_within_grad_l2": [
                        8.4506695690186,
                        1.2833744013000241,
                        15.366068275845468,
                        1.4063879585183863
                      ],
                      "head_grad_cos": [
                        0.5579501389599757,
                        0.5204825958647494,
                        0.5056665600616288
                      ],
                      "loss_by_route": [
                        0.5607573986053467,
                        0.6466431617736816,
                        0.6781944036483765,
                        0.5948024988174438
                      ],
                      "raw_loss_parts": [
                        [
                          1.0243240594863892,
                
```
