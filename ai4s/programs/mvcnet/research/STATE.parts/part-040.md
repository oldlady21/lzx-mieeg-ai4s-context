# State 阅读分段 40

完整脱敏文件：`ai4s/programs/mvcnet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`093ed5a398310d9e5becd942186041c51e388fb87d426b0459019f9b9c783d1f`。UTF-8 字节范围：[19500000, 20000000) / 32954666。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
             "train_loss": 3.4157052747134506,
                        "val_acc": 0.721551724137931,
                        "val_ce_original": 0.7676216357946396,
                        "val_ce_sample_weighted": 0.7744537651538849
                      },
                      "91-100": {
                        "gradient_l2": 15.169158363342286,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6902717391304348,
                        "train_loss": 3.375912101926475,
                        "val_acc": 0.725323275862069,
                        "val_ce_original": 0.760837162733078,
                        "val_ce_sample_weighted": 0.7676648891177671
                      }
                    },
                    "selected": {
                      "gradient_l2": 22.693815231323242,
                      "learning_rate": 0.001,
                      "train_acc": 0.6847826086956522,
                      "train_loss": 3.3780549641313224,
                      "val_acc": 0.7446120689655172,
                      "val_ce_original": 0.7584584295749665,
                      "val_ce_sample_weighted": 0.7632756705941826
                    },
                    "selected_epoch": 92,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed5-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.640762233734131,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.47576086956521735,
                        "train_loss": 4.786807169174326,
                        "val_acc": 0.5501077586206897,
                        "val_ce_original": 1.1231243360042573,
                        "val_ce_sample_weighted": 1.1288422697576983
                      },
                      "11-20": {
                        "gradient_l2": 13.735990428924561,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5810326086956522,
                        "train_loss": 4.174995195043499,
                        "val_acc": 0.6450431034482759,
                        "val_ce_original": 0.9479433004061381,
                        "val_ce_sample_weighted": 0.9538117675945678
                      },
                      "21-30": {
                        "gradient_l2": 14.604523181915283,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6109782608695652,
                        "train_loss": 3.933300396080675,
                        "val_acc": 0.6782327586206897,
                        "val_ce_original": 0.8767517753442128,
                        "val_ce_sample_weighted": 0.8817526798823783
                      },
                      "81-90": {
                        "gradient_l2": 12.485805225372314,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6860326086956523,
                        "train_loss": 3.3605418505339784,
                        "val_acc": 0.7163793103448276,
                        "val_ce_original": 0.7603635336955389,
                        "val_ce_sample_weighted": 0.7643222726624588
                      },
                      "91-100": {
                        "gradient_l2": 13.795299243927001,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6932065217391304,
                        "train_loss": 3.3027487923359056,
                        "val_acc": 0.7226293103448276,
                        "val_ce_original": 0.7506057459115982,
                        "val_ce_sample_weighted": 0.7542718030255416
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.184300422668457,
                      "learning_rate": 0.001,
                      "train_acc": 0.6923913043478261,
                      "train_loss": 3.292469147978158,
                      "val_acc": 0.7327586206896551,
                      "val_ce_original": 0.742667571703593,
                      "val_ce_sample_weighted": 0.7468025396610128
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed3-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.709514236450195,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5251086956521739,
                        "train_loss": 4.646597155209245,
                        "val_acc": 0.5645474137931035,
                        "val_ce_original": 1.0711653963724772,
                        "val_ce_sample_weighted": 1.0797483185241963
                      },
                      "11-20": {
                        "gradient_l2": 13.775666236877441,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6370108695652175,
                        "train_loss": 3.9006615330433023,
                        "val_acc": 0.659051724137931,
                        "val_ce_original": 0.8908991710344951,
                        "val_ce_sample_weighted": 0.8993849739946167
                      },
                      "21-30": {
                        "gradient_l2": 14.71334457397461,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6645923913043478,
                        "train_loss": 3.633333160959441,
                        "val_acc": 0.68125,
                        "val_ce_original": 0.8329069588581722,
                        "val_ce_sample_weighted": 0.8426465703495618
                      },
                      "81-90": {
                        "gradient_l2": 15.778498554229737,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7242663043478261,
                        "train_loss": 3.1503999664865696,
                        "val_acc": 0.7270474137931033,
                        "val_ce_original": 0.749651288787524,
                        "val_ce_sample_weighted": 0.7598672411565123
                      },
                      "91-100": {
                        "gradient_l2": 15.62696475982666,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7248913043478261,
                        "train_loss": 3.111321267382852,
                        "val_acc": 0.725,
                        "val_ce_original": 0.7481314841906229,
                        "val_ce_sample_weighted": 0.7582672244515912
                      }
                    },
                    "selected": {
                      "gradient_l2": 30.580936431884766,
                      "learning_rate": 0.001,
                      "train_acc": 0.720108695652174,
                      "train_loss": 3.111209113022377,
                      "val_acc": 0.7435344827586207,
                      "val_ce_original": 0.7362326125303904,
                      "val_ce_sample_weighted": 0.7449835806057371
                    },
                    "selected_epoch": 91,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed3-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 12.469865798950195,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5426630434782609,
                        "train_loss": 4.491668547021932,
                        "val_acc": 0.5800646551724138,
                        "val_ce_original": 1.044090312719345,
                        "val_ce_sample_weighted": 1.049874116223434
                      },
                      "11-20": {
                        "gradient_l2": 14.093024253845215,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6600271739130434,
                        "train_loss": 3.699562333370077,
                        "val_acc": 0.6770474137931035,
                        "val_ce_original": 0.8541721516847611,
                        "val_ce_sample_weighted": 0.8576478686825982
                      },
                      "21-30": {
                        "gradient_l2": 15.960322189331055,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6918206521739131,
                        "train_loss": 3.41371790006243,
                        "val_acc": 0.7042025862068966,
                        "val_ce_original": 0.7920026822884877,
                        "val_ce_sample_weighted": 0.7970772969311681
                      },
                      "81-90": {
                        "gradient_l2": 16.972957611083984,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7559782608695652,
                        "train_loss": 2.8915822600496224,
                        "val_acc": 0.7567887931034484,
                        "val_ce_original": 0.7055960154533387,
                        "val_ce_sample_weighted": 0.7145754956993563
                      },
                      "91-100": {
                        "gradient_l2": 16.112766170501708,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7604891304347826,
                        "train_loss": 2.832356628878363,
                        "val_acc": 0.7646551724137931,
                        "val_ce_original": 0.694499951203664,
                        "val_ce_sample_weighted": 0.7038664910300024
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.762639999389648,
                      "learning_rate": 0.001,
                      "train_acc": 0.7619565217391304,
                      "train_loss": 2.814445532601455,
                      "val_acc": 0.771551724137931,
                      "val_ce_original": 0.683103863398234,
                      "val_ce_sample_weighted": 0.6934256656416531
                    },
                    "selected_epoch": 100,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed3-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.949097824096679,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5049184782608696,
                        "train_loss": 4.734908324685589,
                        "val_acc": 0.5403017241379311,
                        "val_ce_original": 1.0979282037417093,
                        "val_ce_sample_weighted": 1.1059187262222685
                      },
                      "11-20": {
                        "gradient_l2": 14.204821586608887,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6147554347826085,
                        "train_loss": 4.015060046623493,
                        "val_acc": 0.6505387931034483,
                        "val_ce_original": 0.910218255519867,
                        "val_ce_sample_weighted": 0.9190077683021283
                      },
                      "21-30": {
                        "gradient_l2": 14.555207347869873,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6513858695652174,
                        "train_loss": 3.727661004970814,
                        "val_acc": 0.6719827586206897,
                        "val_ce_original": 0.853223004937172,
                        "val_ce_sample_weighted": 0.864160888770531
                      },
                      "81-90": {
                        "gradient_l2": 16.217924690246583,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7136956521739132,
                        "train_loss": 3.2409464877227263,
                        "val_acc": 0.7183189655172415,
                        "val_ce_original": 0.7791305742661159,
                        "val_ce_sample_weighted": 0.7928023542823462
                      },
                      "91-100": {
                        "gradient_l2": 17.794208431243895,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7192934782608695,
                        "train_loss": 3.184399352402523,
                        "val_acc": 0.7211206896551724,
                        "val_ce_original": 0.7762884304920832,
                        "val_ce_sample_weighted": 0.7898551325345862
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.7476224899292,
                      "learning_rate": 0.001,
                      "train_acc": 0.710054347826087,
                      "train_loss": 3.2297504564811446,
                      "val_acc": 0.7370689655172413,
                      "val_ce_original": 0.7644213596979778,
                      "val_ce_sample_weighted": 0.7785405187771238
                    },
                    "selected_epoch": 88,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed3-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 12.4340491771698,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5395923913043478,
                        "train_loss": 4.538966318245592,
                        "val_acc": 0.5733836206896552,
                        "val_ce_original": 1.048106441497803,
                        "val_ce_sample_weighted": 1.0559682718638717
                      },
                      "11-20": {
                        "gradient_l2": 14.676498985290527,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6516304347826087,
                        "train_loss": 3.7622518194132843,
                        "val_acc": 0.6785560344827587,
                        "val_ce_original": 0.8580855166912078,
                        "val_ce_sample_weighted": 0.8660567298017698
                      },
                      "21-30": {
                        "gradient_l2": 15.226222038269043,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6838315217391304,
                        "train_loss": 3.4948846899229906,
                        "val_acc": 0.7,
                        "val_ce_original": 0.7984620608886083,
                        "val_ce_sample_weighted": 0.8077496532736154
                      },
                      "81-90": {
                        "gradient_l2": 17.187564182281495,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.738641304347826,
                        "train_loss": 3.029782166563231,
                        "val_acc": 0.7422413793103448,
                        "val_ce_original": 0.7248439925909043,
                        "val_ce_sample_weighted": 0.7354757490856895
                      },
                      "91-100": {
                        "gradient_l2": 14.765216827392578,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7450271739130436,
                        "train_loss": 2.98102736123677,
                        "val_acc": 0.7385775862068965,
                        "val_ce_original": 0.7229591898123424,
                        "val_ce_sample_weighted": 0.7350457374391886
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.351888656616211,
                      "learning_rate": 0.001,
                      "train_acc": 0.7317934782608696,
                      "train_loss": 3.1011778321759453,
                      "val_acc": 0.7553879310344828,
                      "val_ce_original": 0.7098280171553294,
                      "val_ce_sample_weighted": 0.7195905734752787
                    },
                    "selected_epoch": 71,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed3-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.236845684051513,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5272554347826086,
                        "train_loss": 4.539718416641499,
                        "val_acc": 0.5660560344827588,
                        "val_ce_original": 1.0614358651638032,
                        "val_ce_sample_weighted": 1.067992458466826
                      },
                      "11-20": {
                        "gradient_l2": 14.189057159423829,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.645625,
                        "train_loss": 3.770417028048943,
                        "val_acc": 0.675646551724138,
                        "val_ce_original": 0.8703428405523301,
                        "val_ce_sample_weighted": 0.8775988706227007
                      },
                      "21-30": {
                        "gradient_l2": 14.71105318069458,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6775815217391304,
                        "train_loss": 3.4890703813783057,
                        "val_acc": 0.6870689655172414,
                        "val_ce_original": 0.8203363976875939,
                        "val_ce_sample_weighted": 0.8290863345409262
                      },
                      "81-90": {
                        "gradient_l2": 15.234332942962647,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7366032608695652,
                        "train_loss": 2.975357133355634,
                        "val_acc": 0.738146551724138,
                        "val_ce_original": 0.7370805845657985,
                        "val_ce_sample_weighted": 0.7497318019127024
                      },
                      "91-100": {
                        "gradient_l2": 16.998129081726074,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7485054347826088,
                        "train_loss": 2.92428715516781,
                        "val_acc": 0.7473060344827587,
                        "val_ce_original": 0.7237557742993037,
                        "val_ce_sample_weighted": 0.7360931960673168
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.350460052490234,
                      "learning_rate": 0.001,
                      "train_acc": 0.7298913043478261,
                      "train_loss": 2.9570060886185745,
                      "val_acc": 0.7586206896551724,
                      "val_ce_original": 0.7243813792864482,
                      "val_ce_sample_weighted": 0.7376126297589006
                    },
                    "selected_epoch": 87,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed3-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 12.554542016983032,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5366032608695652,
                        "train_loss": 4.503702663142105,
                        "val_acc": 0.5773706896551725,
                        "val_ce_original": 1.047116463979085,
                        "val_ce_sample_weighted": 1.054451610918703
                      },
                      "11-20": {
                        "gradient_l2": 14.642888450622559,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6582608695652175,
                        "train_loss": 3.695926900156613,
                        "val_acc": 0.6864224137931034,
                        "val_ce_original": 0.8420618551969528,
                        "val_ce_sample_weighted": 0.8516730821338193
                      },
                      "21-30": {
                        "gradient_l2": 17.515419578552248,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6891304347826086,
                        "train_loss": 3.4182780828969235,
                        "val_acc": 0.706896551724138,
                        "val_ce_original": 0.7779184502363206,
                        "val_ce_sample_weighted": 0.7893601592244772
                      },
                      "81-90": {
                        "gradient_l2": 17.941187858581543,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7520108695652175,
                        "train_loss": 2.8519167628781554,
                        "val_acc": 0.7516163793103448,
                        "val_ce_original": 0.6870316365361214,
                        "val_ce_sample_weighted": 0.7012172155852975
                      },
                      "91-100": {
                        "gradient_l2": 20.522960948944093,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7566576086956521,
                        "train_loss": 2.815626919680628,
                        "val_acc": 0.7530172413793105,
                        "val_ce_original": 0.6831693040331205,
                        "val_ce_sample_weighted": 0.6978027890982299
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.905844688415527,
                      "learning_rate": 0.001,
                      "train_acc": 0.7532608695652174,
                      "train_loss": 2.885215631846724,
                      "val_acc": 0.7640086206896551,
                      "val_ce_original": 0.6771730204423269,
                      "val_ce_sample_weighted": 0.6901541763338549
                    },
                    "selected_epoch": 87,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed3-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.597774171829224,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5195108695652173,
                        "train_loss": 4.594470964218009,
                        "val_acc": 0.5656249999999999,
                        "val_ce_original": 1.0770942882696788,
                        "val_ce_sample_weighted": 1.084014451092687
                      },
                      "11-20": {
                        "gradient_l2": 12.905093574523926,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6321739130434784,
                        "train_loss": 3.8898578952098717,
                        "val_acc": 0.6564655172413791,
                        "val_ce_original": 0.8999183897177379,
                        "val_ce_sample_weighted": 0.9072746572823359
                      },
                      "21-30": {
                        "gradient_l2": 15.126164627075195,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6572826086956522,
                        "train_loss": 3.652640801051567,
                        "val_acc": 0.6813577586206896,
                        "val_ce_original": 0.8492388981580733,
                        "val_ce_sample_weighted": 0.8575628340244293
                      },
                      "81-90": {
                        "gradient_l2": 15.51851282119751,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7259239130434783,
                        "train_loss": 3.100896083897558,
                        "val_acc": 0.7390086206896551,
                        "val_ce_original": 0.7480817172924679,
                        "val_ce_sample_weighted": 0.7577273569230376
                      },
                      "91-100": {
                        "gradient_l2": 15.67506217956543,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7282608695652174,
                        "train_loss": 3.0577096486913744,
                        "val_acc": 0.7378232758620691,
                        "val_ce_original": 0.7354918505748111,
                        "val_ce_sample_weighted": 0.7454639159399886
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.86383056640625,
                      "learning_rate": 0.001,
                      "train_acc": 0.7209239130434782,
                      "train_loss": 3.0684869371611496,
                      "val_acc": 0.7510775862068966,
                      "val_ce_original": 0.7286325176556905,
                      "val_ce_sample_weighted": 0.7376598366375627
                    },
                    "selected_epoch": 91,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed3-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.790786075592042,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5146739130434783,
                        "train_loss": 4.685371543621195,
                        "val_acc": 0.5494612068965518,
                        "val_ce_original": 1.097995553811391,
                        "val_ce_sample_weighted": 1.1038956290689008
                      },
                      "11-20": {
                        "gradient_l2": 14.28831968307495,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6204619565217391,
                        "train_loss": 4.003532868829266,
                        "val_acc": 0.6616379310344828,
                        "val_ce_original": 0.9144998741149901,
                        "val_ce_sample_weighted": 0.921277013112759
                      },
                      "21-30": {
                        "gradient_l2": 15.275297737121582,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6520923913043478,
                        "train_loss": 3.740395495398291,
                        "val_acc": 0.6816810344827586,
                        "val_ce_original": 0.8575407646099726,
                        "val_ce_sample_weighted": 0.8656778946005064
                      },
                      "81-90": {
                        "gradient_l2": 17.490806579589844,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7245108695652174,
                        "train_loss": 3.168248439657277,
                        "val_acc": 0.7239224137931034,
                        "val_ce_original": 0.7725847605864208,
                        "val_ce_sample_weighted": 0.7827784662616664
                      },
                      "91-100": {
                        "gradient_l2": 17.349717235565187,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.726304347826087,
                        "train_loss": 3.137794340067896,
                        "val_acc": 0.7241379310344828,
                        "val_ce_original": 0.7682398472229639,
                        "val_ce_sample_weighted": 0.7796506355548727
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.197776794433594,
                      "learning_rate": 0.001,
                      "train_acc": 0.7198369565217392,
                      "train_loss": 3.229846403516572,
                      "val_acc": 0.7413793103448276,
                      "val_ce_original": 0.771961526075999,
                      "val_ce_sample_weighted": 0.781479420333073
                    },
                    "selected_epoch": 84,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed3-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 12.784096717834473,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5238586956521739,
                        "train_loss": 4.6390250078563025,
                        "val_acc": 0.5509698275862068,
                        "val_ce_original": 1.0896260416507721,
                        "val_ce_sample_weighted": 1.0920491516590118
                      },
                      "11-20": {
                        "gradient_l2": 15.93498067855835,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6302989130434782,
                        "train_loss": 3.9146402297348812,
                        "val_acc": 0.6580818965517242,
                        "val_ce_original": 0.9080110144615172,
                        "val_ce_sample_weighted": 0.9122073076922318
                      },
                      "21-30": {
                        "gradient_l2": 15.25336570739746,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6594836956521739,
                        "train_loss": 3.657718714763378,
                        "val_acc": 0.6762931034482758,
                        "val_ce_original": 0.8579620532194774,
                        "val_ce_sample_weighted": 0.8631152286611755
                      },
                      "81-90": {
                        "gradient_l2": 18.498383045196533,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7266847826086956,
                        "train_loss": 3.0939089462674896,
                        "val_acc": 0.727155172413793,
                        "val_ce_original": 0.7681366848945619,
                        "val_ce_sample_weighted": 0.7761413545444095
                      },
                      "91-100": {
                        "gradient_l2": 16.99006519317627,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.72875,
                        "train_loss": 3.048689643678994,
                        "val_acc": 0.7341594827586208,
                        "val_ce_original": 0.7635334956645965,
                        "val_ce_sample_weighted": 0.772085227226389
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.91161060333252,
                      "learning_rate": 0.001,
                      "train_acc": 0.7279891304347826,
                      "train_loss": 3.074576834152485,
                      "val_acc": 0.75,
                      "val_ce_original": 0.7445472081502279,
                      "val_ce_sample_weighted": 0.7528214660184137
                    },
                    "selected_epoch": 100,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed5-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.446630096435547,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5165217391304349,
                        "train_loss": 4.672456599515059,
                        "val_acc": 0.5829741379310345,
                        "val_ce_original": 1.0613423756758371,
                        "val_ce_sample_weighted": 1.071673296237814
                      },
                      "11-20": {
                        "gradient_l2": 13.602359771728516,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6294836956521739,
                        "train_loss": 3.9304341973929575,
                        "val_acc": 0.6827586206896552,
                        "val_ce_original": 0.861491873661677,
                        "val_ce_sample_weighted": 0.8725863097042874
                      },
                      "21-30": {
                        "gradient_l2": 16.33133602142334,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6658423913043479,
                        "train_loss": 3.649407986936898,
                        "val_acc": 0.7002155172413793,
                        "val_ce_original": 0.8110384962956111,
                        "val_ce_sample_weighted": 0.8195409661736981
                      },
                      "81-90": {
                        "gradient_l2": 17.62940320968628,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7210597826086957,
                        "train_loss": 3.177249309934419,
                        "val_acc": 0.7469827586206897,
                        "val_ce_original": 0.7237130781014761,
                        "val_ce_sample_weighted": 0.7283864977030918
                      },
                      "91-100": {
                        "gradient_l2": 14.847814750671386,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.726195652173913,
                        "train_loss": 3.143224467080215,
                        "val_acc": 0.7383620689655173,
                        "val_ce_original": 0.7273873813947042,
                        "val_ce_sample_weighted": 0.7331586714448599
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.54301643371582,
                      "learning_rate": 0.001,
                      "train_acc": 0.7095108695652174,
                      "train_loss": 3.193923391144851,
                      "val_acc": 0.7629310344827587,
                      "val_ce_original": 0.7232747753461202,
                      "val_ce_sample_weighted": 0.726349935449403
                    },
                    "selected_epoch": 85,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed5-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.439894104003907,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5319565217391304,
                        "train_loss": 4.563427440051376,
                        "val_acc": 0.593426724137931,
                        "val_ce_original": 1.0403421187400819,
                        "val_ce_sample_weighted": 1.0485099843863783
                      },
                      "11-20": {
                        "gradient_l2": 14.911837005615235,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6554347826086956,
                        "train_loss": 3.7480316199105355,
                        "val_acc": 0.7110991379310344,
                        "val_ce_original": 0.8171667341391247,
                        "val_ce_sample_weighted": 0.8268623985093215
                      },
                      "21-30": {
                        "gradient_l2": 17.201822757720947,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.691766304347826,
                        "train_loss": 3.4423484543274183,
                        "val_acc": 0.7310344827586206,
                        "val_ce_original": 0.7559012025594711,
                        "val_ce_sample_weighted": 0.7635078962506918
                      },
                      "81-90": {
                        "gradient_l2": 15.881235313415527,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7530163043478261,
                        "train_loss": 2.890196507963641,
                        "val_acc": 0.7879310344827586,
                        "val_ce_original": 0.6560320655504863,
                        "val_ce_sample_weighted": 0.659385732330125
                      },
                      "91-100": {
                        "gradient_l2": 15.822045993804931,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7578804347826087,
                        "train_loss": 2.8589408498385858,
                        "val_acc": 0.7839439655172414,
                        "val_ce_original": 0.6547468475500742,
                        "val_ce_sample_weighted": 0.6590228459958372
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.98378562927246,
                      "learning_rate": 0.001,
                      "train_acc": 0.7508152173913043,
                      "train_loss": 2.870819017804902,
                      "val_acc": 0.8038793103448276,
                      "val_ce_original": 0.646780792872111,
                      "val_ce_sample_weighted": 0.6516001861670921
                    },
                    "selected_epoch": 92,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed5-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.403781461715699,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4921195652173913,
                        "train_loss": 4.780450100323249,
                        "val_acc": 0.546551724137931,
                        "val_ce_original": 1.102600112358729,
                        "val_ce_sample_weighted": 1.1123736562400028
                      },
                      "11-20": {
                        "gradient_l2": 13.150666236877441,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6130434782608696,
                        "train_loss": 4.051434726139594,
                        "val_acc": 0.6570043103448275,
                        "val_ce_original": 0.9054870772361756,
                        "val_ce_sample_weighted": 0.9175629251989825
                      },
                      "21-30": {
                        "gradient_l2": 14.611435604095458,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.648233695652174,
                        "train_loss": 3.7610940826350245,
                        "val_acc": 0.6891163793103448,
                        "val_ce_original": 0.8376314043998718,
                        "val_ce_sample_weighted": 0.8475453366493356
                      },
                      "81-90": {
                        "gradient_l2": 14.328649044036865,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7135869565217392,
                        "train_loss": 3.230515366587145,
                        "val_acc": 0.7360991379310344,
                        "val_ce_original": 0.7462858106692632,
                        "val_ce_sample_weighted": 0.7534066120098377
                      },
                      "91-100": {
                        "gradient_l2": 15.055283164978027,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7196195652173913,
                        "train_loss": 3.198682171311872,
                        "val_acc": 0.7345905172413794,
                        "val_ce_original": 0.7417076222101848,
                        "val_ce_sample_weighted": 0.7499132539691596
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.66877555847168,
                      "learning_rate": 0.001,
                      "train_acc": 0.7252717391304347,
                      "train_loss": 3.15141577967282,
                      "val_acc": 0.7586206896551724,
                      "val_ce_original": 0.7224963168303172,
                      "val_ce_sample_weighted": 0.7302672318343458
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed5-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.497254705429077,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5288586956521739,
                        "train_loss": 4.579777595503577,
                        "val_acc": 0.5817887931034483,
                        "val_ce_original": 1.0429481395085651,
                        "val_ce_sample_weighted": 1.0529536495948661
                      },
                      "11-20": {
                        "gradient_l2": 14.892104434967042,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.649891304347826,
                        "train_loss": 3.79236020589697,
                        "val_acc": 0.6961206896551724,
                        "val_ce_original": 0.834726880590121,
                        "val_ce_sample_weighted": 0.8444278124077567
                      },
                      "21-30": {
                        "gradient_l2": 17.805449295043946,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.683804347826087,
                        "train_loss": 3.52162610374648,
                        "val_acc": 0.7133620689655172,
                        "val_ce_original": 0.7779303630193074,
                        "val_ce_sample_weighted": 0.7853027721931195
                      },
                      "81-90": {
                        "gradient_l2": 16.309953212738037,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7364945652173913,
                        "train_loss": 3.028644495585869,
                        "val_acc": 0.761853448275862,
                        "val_ce_original": 0.6818673076232273,
                        "val_ce_sample_weighted": 0.6861793279647828
                      },
                      "91-100": {
                        "gradient_l2": 16.278233909606932,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7430978260869565,
                        "train_loss": 2.9887427860292894,
                        "val_acc": 0.7598060344827586,
                        "val_ce_original": 0.6810255195697149,
                        "val_ce_sample_weighted": 0.6857768206760801
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.04813575744629,
                      "learning_rate": 0.001,
                      "train_acc": 0.7426630434782608,
                      "train_loss": 3.0016725309963883,
                      "val_acc": 0.7726293103448276,
                      "val_ce_original": 0.6798829674720764,
                      "val_ce_sample_weighted": 0.684059714448863
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed5-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.372215986251831,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5279891304347826,
                        "train_loss": 4.563528172312111,
                        "val_acc": 0.5811422413793104,
                        "val_ce_original": 1.0483516498406729,
                        "val_ce_sample_weighted": 1.057463459721927
                      },
                      "11-20": {
                        "gradient_l2": 14.476270580291748,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6444293478260869,
                        "train_loss": 3.8116667973584137,
                        "val_acc": 0.6838362068965517,
                        "val_ce_original": 0.855364696184794,
                        "val_ce_sample_weighted": 0.8654058351598938
                      },
                      "21-30": {
                        "gradient_l2": 16.504815196990968,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.673233695652174,
                        "train_loss": 3.5410645053304477,
                        "val_acc": 0.7094827586206895,
                        "val_ce_original": 0.794938427011172,
                        "val_ce_sample_weighted": 0.8023031111421256
                      },
                      "81-90": {
                        "gradient_l2": 14.994697189331054,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7378260869565217,
                        "train_loss": 2.991202229877998,
                        "val_acc": 0.7484913793103448,
                        "val_ce_original": 0.7085087823867797,
                        "val_ce_sample_weighted": 0.7132328689098358
                      },
                      "91-100": {
                        "gradient_l2": 15.934315490722657,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7457880434782609,
                        "train_loss": 2.9476449469040182,
                        "val_acc": 0.7477370689655173,
                        "val_ce_original": 0.7052848436435064,
                        "val_ce_sample_weighted": 0.7103916127106239
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.733991622924805,
                      "learning_rate": 0.001,
                      "train_acc": 0.7377717391304348,
                      "train_loss": 2.9749514481116988,
                      "val_acc": 0.7640086206896551,
                      "val_ce_original": 0.6989683051904042,
                      "val_ce_sample_weighted": 0.7032146577177376
                    },
                    "selected_epoch": 84,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed5-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.003617095947266,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5339945652173913,
                        "train_loss": 4.537114316019519,
                        "val_acc": 0.5990301724137931,
                        "val_ce_original": 1.0222770075003305,
                        "val_ce_sample_weighted": 1.0330171934489547
                      },
                      "11-20": {
                        "gradient_l2": 14.59928102493286,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6564402173913043,
                        "train_loss": 3.732312252603729,
                        "val_acc": 0.7147629310344827,
                        "val_ce_original": 0.804358452161153,
                        "val_ce_sample_weighted": 0.8147073716952884
                      },
                      "21-30": {
                        "gradient_l2": 18.071071910858155,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6898097826086957,
                        "train_loss": 3.4334112903167466,
                        "val_acc": 0.7442887931034484,
                        "val_ce_original": 0.7392756255467733,
                        "val_ce_sample_weighted": 0.7470520710122995
                      },
                      "81-90": {
                        "gradient_l2": 16.66831817626953,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7502173913043478,
                        "train_loss": 2.899005773149688,
                        "val_acc": 0.7820043103448275,
                        "val_ce_original": 0.6385585663715998,
                        "val_ce_sample_weighted": 0.6391468956552703
                      },
                      "91-100": {
                        "gradient_l2": 18.363771820068358,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7580978260869565,
                        "train_loss": 2.8647939024300415,
                        "val_acc": 0.779094827586207,
                        "val_ce_original": 0.6374033937851589,
                        "val_ce_sample_weighted": 0.6385098280577824
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.006976127624512,
                      "learning_rate": 0.001,
                      "train_acc": 0.7502717391304348,
                      "train_loss": 2.9090600876972594,
                      "val_acc": 0.7963362068965517,
                      "val_ce_original": 0.631005980571111,
                      "val_ce_sample_weighted": 0.6298323109232146
                    },
                    "selected_epoch": 79,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed5-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.000785398483277,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5152717391304348,
                        "train_loss": 4.62296779073518,
                        "val_acc": 0.5734913793103449,
                        "val_ce_original": 1.0636435548464456,
                        "val_ce_sample_weighted": 1.0728181875985243
                      },
                      "11-20": {
                        "gradient_l2": 12.919326210021973,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.625054347826087,
                        "train_loss": 3.9316441494843053,
                        "val_acc": 0.6862068965517241,
                        "val_ce_original": 0.8793037545681,
                        "val_ce_sample_weighted": 0.8902978687450804
                      },
                      "21-30": {
                        "gradient_l2": 17.51650733947754,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6588586956521739,
                        "train_loss": 3.678081935438617,
                        "val_acc": 0.7049568965517242,
                        "val_ce_original": 0.8210777103900909,
                        "val_ce_sample_weighted": 0.8307802331858667
                      },
                      "81-90": {
                        "gradient_l2": 14.488191413879395,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7215760869565216,
                        "train_loss": 3.1350398811800724,
                        "val_acc": 0.7539870689655173,
                        "val_ce_original": 0.7217476383845012,
                        "val_ce_sample_weighted": 0.7258346008843388
                      },
                      "91-100": {
                        "gradient_l2": 15.356413745880127,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7272554347826088,
                        "train_loss": 3.1011230990804473,
                        "val_acc": 0.7518318965517242,
                        "val_ce_original": 0.7191698698202769,
                        "val_ce_sample_weighted": 0.72498116770695
                      }
                    },
                    "selected": {
                      "gradient_l2": 11.745980262756348,
                      "learning_rate": 0.001,
                      "train_acc": 0.7217391304347827,
                      "train_loss": 3.1518865782639076,
                      "val_acc": 0.7683189655172413,
                      "val_ce_original": 0.7139131406943003,
                      "val_ce_sample_weighted": 0.7163035191338638
                    },
                    "selected_epoch": 80,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed5-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.083752250671386,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5015489130434782,
                        "train_loss": 4.753799824056954,
                        "val_acc": 0.5515086206896551,
                        "val_ce_original": 1.0950908609231313,
                        "val_ce_sample_weighted": 1.1025748620773184
                      },
                      "11-20": {
                        "gradient_l2": 13.948770332336426,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6203532608695652,
                        "train_loss": 4.04409670706453,
                        "val_acc": 0.6704741379310345,
                        "val_ce_original": 0.894619632959366,
                        "val_ce_sample_weighted": 0.9046105499925285
                      },
                      "21-30": {
                        "gradient_l2": 15.56315803527832,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.655679347826087,
                        "train_loss": 3.7638962256497352,
                        "val_acc": 0.696551724137931,
                        "val_ce_original": 0.8269491910934448,
                        "val_ce_sample_weighted": 0.835222909573851
                      },
                      "81-90": {
                        "gradient_l2": 14.395402908325195,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7216032608695653,
                        "train_loss": 3.2005074887440124,
                        "val_acc": 0.7509698275862069,
                        "val_ce_original": 0.7190511894226075,
                        "val_ce_sample_weighted": 0.7243108044410574
                      },
                      "91-100": {
                        "gradient_l2": 15.764333629608155,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7243478260869566,
                        "train_loss": 3.1635562259575414,
                        "val_acc": 0.7466594827586206,
                        "val_ce_original": 0.716716558933258,
                        "val_ce_sample_weighted": 0.7220382698651018
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.510274887084961,
                      "learning_rate": 0.001,
                      "train_acc": 0.7228260869565217,
                      "train_loss": 3.164397173914416,
                      "val_acc": 0.7683189655172413,
                      "val_ce_original": 0.7118481238683064,
                      "val_ce_sample_weighted": 0.7180417961087721
                    },
                    "selected_epoch": 89,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed5-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.243734550476074,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5171195652173913,
                        "train_loss": 4.681311349211068,
                        "val_acc": 0.5784482758620689,
                        "val_ce_original": 1.0622025136152904,
                        "val_ce_sample_weighted": 1.0675370721981443
                      },
                      "11-20": {
                        "gradient_l2": 15.357326698303222,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6248369565217391,
                        "train_loss": 3.972378035249381,
                        "val_acc": 0.663793103448276,
                        "val_ce_original": 0.8786912333965301,
                        "val_ce_sample_weighted": 0.8828409774550077
                      },
                      "21-30": {
                        "gradient_l2": 17.801720333099365,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6577445652173912,
                        "train_loss": 3.7242492211276086,
                        "val_acc": 0.6855603448275863,
                        "val_ce_original": 0.8236593584219614,
                        "val_ce_sample_weighted": 0.8262917678931665
                      },
                      "81-90": {
                        "gradient_l2": 14.270937538146972,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7215217391304347,
                        "train_loss": 3.1874385858404226,
                        "val_acc": 0.7354525862068966,
                        "val_ce_original": 0.7151248437166214,
                        "val_ce_sample_weighted": 0.7164801542101236
                      },
                      "91-100": {
                        "gradient_l2": 14.824237155914307,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7264402173913045,
                        "train_loss": 3.138653822602897,
                        "val_acc": 0.7456896551724138,
                        "val_ce_original": 0.7037982922792434,
                        "val_ce_sample_weighted": 0.7053506882026277
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.477312088012695,
                      "learning_rate": 0.001,
                      "train_acc": 0.7154891304347826,
                      "train_loss": 3.192707583822053,
                      "val_acc": 0.7564655172413793,
                      "val_ce_original": 0.6960997839768728,
                      "val_ce_sample_weighted": 0.6974943650179896
                    },
                    "selected_epoch": 84,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-X-BNCI2014001-seed3-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.966219902038574,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4842391304347827,
                        "train_loss": 4.759927251832238,
                        "val_acc": 0.5252155172413793,
                        "val_ce_original": 1.126239045461019,
                        "val_ce_sample_weighted": 1.1345427381581275
                      },
                      "11-20": {
                        "gradient_l2": 13.787731170654297,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6145923913043478,
                        "train_loss": 3.9975280963141344,
                        "val_acc": 0.6417025862068966,
                        "val_ce_original": 0.9270961062113445,
                        "val_ce_sample_weighted": 0.9372566414290461
                      },
                      "21-30": {
                        "gradient_l2": 16.875498580932618,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6497554347826087,
                        "train_loss": 3.6674774194585864,
                        "val_acc": 0.6723060344827586,
                        "val_ce_original": 0.8519494521617889,
                        "val_ce_sample_weighted": 0.8634006393366846
                      },
                      "81-90": {
                        "gradient_l2": 17.069415283203124,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7177989130434782,
                        "train_loss": 3.1339243206484566,
                        "val_acc": 0.719396551724138,
                        "val_ce_original": 0.769037062327067,
                        "val_ce_sample_weighted": 0.7792168323335976
                      },
                      "91-100": {
                        "gradient_l2": 15.861629390716553,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7188586956521739,
                        "train_loss": 3.0955932530863532,
                        "val_acc": 0.721875,
                        "val_ce_original": 0.7592354126771291,
                        "val_ce_sample_weighted": 0.7698788918297866
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.0081205368042,
                      "learning_rate": 0.001,
                      "train_acc": 0.7152173913043478,
                      "train_loss": 3.1451839249709557,
                      "val_acc": 0.7424568965517241,
                      "val_ce_original": 0.7704904556274415,
                      "val_ce_sample_weighted": 0.7797871807525898
                    },
                    "selected_epoch": 82,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-X-BNCI2014001-seed3-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.055849695205689,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5150271739130435,
                        "train_loss": 4.576153303014822,
                        "val_acc": 0.555603448275862,
                        "val_ce_original": 1.0857060448328655,
                        "val_ce_sample_weighted": 1.091629765157042
                      },
                      "11-20": {
                        "gradient_l2": 15.200920009613037,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6403804347826088,
                        "train_loss": 3.7997888824035377,
                        "val_acc": 0.6688577586206896,
                        "val_ce_original": 0.8852196919918061,
                        "val_ce_sample_weighted": 0.891120900162335
                      },
                      "21-30": {
                        "gradient_l2": 15.851963520050049,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6724456521739129,
                        "train_loss": 3.4882156224086365,
                        "val_acc": 0.7018318965517241,
                        "val_ce_original": 0.8169882452487947,
                        "val_ce_sample_weighted": 0.8242083243254958
                      },
                      "81-90": {
                        "gradient_l2": 17.131560802459717,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.744375,
                        "train_loss": 2.8811959118678656,
                        "val_acc": 0.7505387931034483,
                        "val_ce_original": 0.7199903438488642,
                        "val_ce_sample_weighted": 0.7313848586945698
                      },
                      "91-100": {
                        "gradient_l2": 17.2706298828125,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7479891304347825,
                        "train_loss": 2.8366566053752242,
                        "val_acc": 0.7539870689655173,
                        "val_ce_original": 0.7168955276409785,
                        "val_ce_sample_weighted": 0.728669870927416
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.070463180541992,
                      "learning_rate": 0.001,
                      "train_acc": 0.7407608695652174,
                      "train_loss": 2.9641860764602135,
                      "val_acc": 0.7737068965517241,
                      "val_ce_original": 0.7094576001167298,
                      "val_ce_sample_weighted": 0.7197588394428122
                    },
                    "selected_epoch": 78,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-X-BNCI2014001-seed3-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.182050514221192,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4783423913043478,
                        "train_loss": 4.773631129593685,
                        "val_acc": 0.5219827586206897,
                        "val_ce_original": 1.1296126222610474,
                        "val_ce_sample_weighted": 1.1380348156238422
                      },
                      "11-20": {
                        "gradient_l2": 13.541490173339843,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5958423913043479,
                        "train_loss": 4.077199082127933,
                        "val_acc": 0.6355603448275862,
                        "val_ce_original": 0.9495927993456522,
                        "val_ce_sample_weighted": 0.9591817226903192
                      },
                      "21-30": {
                        "gradient_l2": 15.301323223114014,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6329619565217393,
                        "train_loss": 3.7752940149142824,
                        "val_acc": 0.6669181034482758,
                        "val_ce_original": 0.8851384699344635,
                        "val_ce_sample_weighted": 0.895662782110017
                      },
                      "81-90": {
                        "gradient_l2": 17.124068927764892,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6980706521739131,
                        "train_loss": 3.2264329162137266,
                        "val_acc": 0.7219827586206897,
                        "val_ce_original": 0.784622841278712,
                        "val_ce_sample_weighted": 0.7987390394868522
                      },
                      "91-100": {
                        "gradient_l2": 18.36981964111328,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7035597826086957,
                        "train_loss": 3.1800594712125845,
                        "val_acc": 0.7184267241379312,
                        "val_ce_original": 0.7870362782478332,
                        "val_ce_sample_weighted": 0.8017521466674475
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.105703353881836,
                      "learning_rate": 0.001,
                      "train_acc": 0.6760869565217391,
                      "train_loss": 3.352578956505348,
                      "val_acc": 0.7349137931034483,
                      "val_ce_original": 0.792046852906545,
                      "val_ce_sample_weighted": 0.804711060277347
                    },
                    "selected_epoch": 64,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-X-BNCI2014001-seed3-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.089846754074097,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.505625,
                        "train_loss": 4.619442827948209,
                        "val_acc": 0.5380387931034483,
                        "val_ce_original": 1.0985728311538696,
                        "val_ce_sample_weighted": 1.1062520140203937
                      },
                      "11-20": {
                        "gradient_l2": 14.532097721099854,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6283967391304348,
                        "train_loss": 3.861277767296495,
                        "val_acc": 0.6594827586206897,
                        "val_ce_original": 0.9057778875033062,
                        "val_ce_sample_weighted": 0.9149589437862922
                      },
                      "21-30": {
                        "gradient_l2": 15.019221591949464,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.661086956521739,
                        "train_loss": 3.5607119338265782,
                        "val_acc": 0.6838362068965517,
                        "val_ce_original": 0.8410214567184449,
                        "val_ce_sample_weighted": 0.8498860338638569
                      },
                      "81-90": {
                        "gradient_l2": 18.83456983566284,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7254891304347827,
                        "train_loss": 3.007278423473753,
                        "val_acc": 0.7334051724137931,
                        "val_ce_original": 0.7445302629470826,
                        "val_ce_sample_weighted": 0.7549626077043599
                      },
                      "91-100": {
                        "gradient_l2": 17.818568992614747,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.738179347826087,
                        "train_loss": 2.956723651803773,
                        "val_acc": 0.7309267241379309,
                        "val_ce_original": 0.7444879535833995,
                        "val_ce_sample_weighted": 0.7556080149165515
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.484588623046875,
                      "learning_rate": 0.001,
                      "train_acc": 0.7290760869565217,
                      "train_loss": 3.047242682555626,
                      "val_acc": 0.7478448275862069,
                      "val_ce_original": 0.7429923454920451,
                      "val_ce_sample_weighted": 0.7570994660772127
                    },
                    "selected_epoch": 75,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-X-BNCI2014001-seed3-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.399650430679321,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5125815217391304,
                        "train_loss": 4.558819990322508,
                        "val_acc": 0.5535560344827586,
                        "val_ce_original": 1.0822181280454,
                        "val_ce_sample_weighted": 1.0888725765820204
                      },
                      "11-20": {
                        "gradient_l2": 14.197152042388916,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6295923913043479,
                        "train_loss": 3.8233601228944187,
                        "val_acc": 0.6515086206896552,
                        "val_ce_original": 0.9015125731627146,
                        "val_ce_sample_weighted": 0.9100654877465347
                      },
                      "21-30": {
                        "gradient_l2": 13.630500411987304,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6595652173913044,
                        "train_loss": 3.563805491759859,
                        "val_acc": 0.6820043103448276,
                        "val_ce_original": 0.8427832843859993,
                        "val_ce_sample_weighted": 0.8519948768204657
                      },
                      "81-90": {
                        "gradient_l2": 15.792550849914551,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7286684782608697,
                        "train_loss": 2.9743583301018024,
                        "val_acc": 0.7446120689655172,
                        "val_ce_original": 0.742938943306605,
                        "val_ce_sample_weighted": 0.7545788331278439
                      },
                      "91-100": {
                        "gradient_l2": 17.743127727508544,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7328804347826088,
                        "train_loss": 2.9215099721119318,
                        "val_acc": 0.7408405172413792,
                        "val_ce_original": 0.7329498640696209,
                        "val_ce_sample_weighted": 0.7447501458998385
                      }
                    },
                    "selected": {
                      "gradient_l2": 22.817251205444336,
                      "learning_rate": 0.001,
                      "train_acc": 0.7377717391304348,
                      "train_loss": 2.9466719504060417,
                      "val_acc": 0.759698275862069,
                      "val_ce_original": 0.7218828201293945,
                      "val_ce_sample_weighted": 0.7335238538939377
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-X-BNCI2014001-seed3-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.671372938156129,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5072554347826086,
                        "train_loss": 4.580643609474445,
                        "val_acc": 0.5441810344827587,
                        "val_ce_original": 1.0930145641167959,
                        "val_ce_sample_weighted": 1.0999186661736717
                      },
                      "11-20": {
                        "gradient_l2": 15.511361408233643,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6389402173913045,
                        "train_loss": 3.7623597897332295,
                        "val_acc": 0.6706896551724137,
                        "val_ce_original": 0.8858373721440632,
                        "val_ce_sample_weighted": 0.8947680798070184
                      },
                      "21-30": {
                        "gradient_l2": 17.815804386138915,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6760326086956521,
                        "train_loss": 3.4430761789453443,
                        "val_acc": 0.6984913793103449,
                        "val_ce_original": 0.8108703019221624,
                        "val_ce_sample_weighted": 0.82138614685371
                      },
                      "81-90": {
                        "gradient_l2": 19.098147773742674,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7408695652173913,
                        "train_loss": 2.849718183895637,
                        "val_acc": 0.7448275862068965,
                        "val_ce_original": 0.703137614428997,
                        "val_ce_sample_weighted": 0.7172589008664263
                      },
                      "91-100": {
                        "gradient_l2": 20.90462656021118,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7453532608695653,
                        "train_loss": 2.784788298195806,
                        "val_acc": 0.7491379310344827,
                        "val_ce_original": 0.6831172255674998,
                        "val_ce_sample_weighted": 0.6974546662692366
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.78201961517334,
                      "learning_rate": 0.001,
                      "train_acc": 0.74375,
                      "train_loss": 2.895640260186689,
                      "val_acc": 0.7640086206896551,
                      "val_ce_original": 0.7003870050112406,
                      "val_ce_sample_weighted": 0.714715667839708
                    },
                    "selected_epoch": 73,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-X-BNCI2014001-seed3-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.503554344177246,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4992934782608695,
                        "train_loss": 4.629365017907373,
                        "val_acc": 0.5433189655172413,
                        "val_ce_original": 1.0992980146408082,
                        "val_ce_sample_weighted": 1.1056414001974566
                      },
                      "11-20": {
                        "gradient_l2": 14.228724479675293,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6151630434782609,
                        "train_loss": 3.928611340193913,
                        "val_acc": 0.6447198275862069,
                        "val_ce_original": 0.9331264793872831,
                        "val_ce_sample_weighted": 0.9405410863202194
                      },
                      "21-30": {
                        "gradient_l2": 14.412036228179932,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6448097826086956,
                        "train_loss": 3.6655761093928896,
                        "val_acc": 0.6761853448275862,
                        "val_ce_original": 0.869904927611351,
                        "val_ce_sample_weighted": 0.8778192047415109
                      },
                      "81-90": {
                        "gradient_l2": 16.812704181671144,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7096467391304347,
                        "train_loss": 3.0987756383830103,
                        "val_acc": 0.7273706896551724,
                        "val_ce_original": 0.7660745384295782,
                        "val_ce_sample_weighted": 0.7755271694783507
                      },
                      "91-100": {
                        "gradient_l2": 16.947705364227296,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7122554347826087,
                        "train_loss": 3.0762570113971313,
                        "val_acc": 0.7317887931034484,
                        "val_ce_original": 0.7600018950303394,
                        "val_ce_sample_weighted": 0.769760743194613
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.488458633422852,
                      "learning_rate": 0.001,
                      "train_acc": 0.7038043478260869,
                      "train_loss": 3.1852511496379456,
                      "val_acc": 0.7392241379310345,
                      "val_ce_original": 0.7669008374214172,
                      "val_ce_sample_weighted": 0.774527527134994
                    },
                    "selected_epoch": 72,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-X-BNCI2014001-seed3-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.39586181640625,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.47513586956521736,
                        "train_loss": 4.777055730079782,
                        "val_acc": 0.5002155172413792,
                        "val_ce_original": 1.1446838875611625,
                        "val_ce_sample_weighted": 1.1516080502806039
                      },
                      "11-20": {
                        "gradient_l2": 13.266422080993653,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.593967391304348,
                        "train_loss": 4.107271720623148,
                        "val_acc": 0.6325431034482759,
                        "val_ce_original": 0.9604935562610626,
                        "val_ce_sample_weighted": 0.9680037837603997
                      },
                      "21-30": {
                        "gradient_l2": 16.461343669891356,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.635788043478261,
                        "train_loss": 3.7983069510295473,
                        "val_acc": 0.6760775862068966,
                        "val_ce_original": 0.8899844904740652,
                        "val_ce_sample_weighted": 0.8983894541345793
                      },
                      "81-90": {
                        "gradient_l2": 16.703198623657226,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7101358695652173,
                        "train_loss": 3.1669418524051536,
                        "val_acc": 0.724676724137931,
                        "val_ce_original": 0.7740841060876846,
                        "val_ce_sample_weighted": 0.7847123428665358
                      },
                      "91-100": {
                        "gradient_l2": 17.871392250061035,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7130434782608697,
                        "train_loss": 3.1284613555875316,
                        "val_acc": 0.725323275862069,
                        "val_ce_original": 0.7685764008760452,
                        "val_ce_sample_weighted": 0.779184885066131
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.685774803161621,
                      "learning_rate": 0.001,
                      "train_acc": 0.7103260869565218,
                      "train_loss": 3.1681650712572296,
                      "val_acc": 0.7359913793103449,
                      "val_ce_original": 0.7594788869222006,
                      "val_ce_sample_weighted": 0.771320875348716
                    },
                    "selected_epoch": 88,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-X-BNCI2014001-seed3-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.163132429122925,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4943478260869565,
                        "train_loss": 4.717916255572747,
                        "val_acc": 0.5344827586206897,
                        "val_ce_original": 1.1328462612628938,
                        "val_ce_sample_weighted": 1.1367401419014764
                      },
                      "11-20": {
                        "gradient_l2": 14.66336088180542,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6140489130434783,
                        "train_loss": 3.980721606879399,
                        "val_acc": 0.6512931034482758,
                        "val_ce_original": 0.9375318392117817,
                        "val_ce_sample_weighted": 0.9433088956208066
                      },
                      "21-30": {
                        "gradient_l2": 15.550848770141602,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6394293478260871,
                        "train_loss": 3.7259095286500865,
                        "val_acc": 0.6691810344827587,
                        "val_ce_original": 0.8803926833470662,
                        "val_ce_sample_weighted": 0.886521194515557
                      },
                      "81-90": {
                        "gradient_l2": 18.928363704681395,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.711820652173913,
                        "train_loss": 3.10805507035091,
                        "val_acc": 0.7251077586206897,
                        "val_ce_original": 0.77803910891215,
                        "val_ce_sample_weighted": 0.7851239557923941
                      },
                      "91-100": {
                        "gradient_l2": 16.99498634338379,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7184239130434783,
                        "train_loss": 3.0611770465456205,
                        "val_acc": 0.7247844827586207,
                        "val_ce_original": 0.7729426983992259,
                        "val_ce_sample_weighted": 0.7798506506558123
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.702860832214355,
                      "learning_rate": 0.001,
                      "train_acc": 0.70625,
                      "train_loss": 3.1427729951924293,
                      "val_acc": 0.7435344827586207,
                      "val_ce_original": 0.7723550915718078,
                      "val_ce_sample_weighted": 0.7794328722460516
                    },
                    "selected_epoch": 84,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-X-BNCI2014001-seed5-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.977730464935302,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4812771739130435,
                        "train_loss": 4.768787032160266,
                        "val_acc": 0.5363146551724138,
                        "val_ce_original": 1.1305510735511781,
                        "val_ce_sample_weighted": 1.1411321919539879
                      },
                      "11-20": {
                        "gradient_l2": 12.744736480712891,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6012500000000001,
                        "train_loss": 4.055521225518193,
                        "val_acc": 0.6591594827586207,
                        "val_ce_original": 0.929677494764328,
                        "val_ce_sample_weighted": 0.9419768732169578
                      },
                      "21-30": {
                        "gradient_l2": 16.898690223693848,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6422826086956522,
                        "train_loss": 3.739245757563361,
                        "val_acc": 0.6889008620689655,
                        "val_ce_original": 0.8448841331402461,
                        "val_ce_sample_weighted": 0.8562851767087803
                      },
                      "81-90": {
                        "gradient_l2": 16.941021633148193,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7117663043478261,
                        "train_loss": 3.1656888813808046,
                        "val_acc": 0.7476293103448276,
                        "val_ce_original": 0.7300234731038412,
                        "val_ce_sample_weighted": 0.7376000363251258
                      },
                      "91-100": {
                        "gradient_l2": 16.514015865325927,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7184510869565217,
                        "train_loss": 3.1071679477033944,
                        "val_acc": 0.7480603448275861,
                        "val_ce_original": 0.7242245117823283,
                        "val_ce_sample_weighted": 0.7321797079053417
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.420259475708008,
                      "learning_rate": 0.001,
                      "train_acc": 0.7043478260869566,
                      "train_loss": 3.2243845175052512,
                      "val_acc": 0.7661637931034483,
                      "val_ce_original": 0.7303006490071614,
                      "val_ce_sample_weighted": 0.7360250579899755
                    },
                    "selected_epoch": 73,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-X-BNCI2014001-seed5-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.043712425231934,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5045380434782608,
                        "train_loss": 4.608552554146997,
                        "val_acc": 0.5615301724137931,
                        "val_ce_original": 1.0950789189338683,
                        "val_ce_sample_weighted": 1.1034327211051151
                      },
                      "11-20": {
                        "gradient_l2": 15.748250198364257,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6357608695652175,
                        "train_loss": 3.816876632591773,
                        "val_acc": 0.696228448275862,
                        "val_ce_original": 0.8660842597484588,
                        "val_ce_sample_weighted": 0.8756146731047794
                      },
                      "21-30": {
                        "gradient_l2": 18.32644691467285,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6740489130434784,
                        "train_loss": 3.496084243264692,
                        "val_acc": 0.7278017241379311,
                        "val_ce_original": 0.7843631583452224,
                        "val_ce_sample_weighted": 0.7919158438156392
                      },
                      "81-90": {
                        "gradient_l2": 17.15106334686279,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7405978260869565,
                        "train_loss": 2.911570918971094,
                        "val_acc": 0.7762931034482758,
                        "val_ce_original": 0.6725607391198476,
                        "val_ce_sample_weighted": 0.6769762177919518
                      },
                      "91-100": {
                        "gradient_l2": 17.673072814941406,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7433152173913044,
                        "train_loss": 2.8800345048822207,
                        "val_acc": 0.7813577586206897,
                        "val_ce_original": 0.6647303851445516,
                        "val_ce_sample_weighted": 0.6690857241893637
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.119653701782227,
                      "learning_rate": 0.001,
                      "train_acc": 0.7489130434782608,
                      "train_loss": 2.8747190689218454,
                      "val_acc": 0.7887931034482759,
                      "val_ce_original": 0.6557200133800507,
                      "val_ce_sample_weighted": 0.6610952615737915
                    },
                    "selected_epoch": 97,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-X-BNCI2014001-seed5-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.430433750152588,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4622826086956522,
                        "train_loss": 4.8152615534848175,
                        "val_acc": 0.5204741379310345,
                        "val_ce_original": 1.153927610317866,
                        "val_ce_sample_weighted": 1.1648030217351584
                      },
                      "11-20": {
                        "gradient_l2": 15.272011089324952,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5904347826086956,
                        "train_loss": 4.093677767802929,
                        "val_acc": 0.6480603448275862,
                        "val_ce_original": 0.9433975454171499,
                        "val_ce_sample_weighted": 0.956734785129284
                      },
                      "21-30": {
                        "gradient_l2": 16.496224212646485,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6314130434782609,
                        "train_loss": 3.8028021384929795,
                        "val_acc": 0.6783405172413792,
                        "val_ce_original": 0.8648587654034297,
                        "val_ce_sample_weighted": 0.8759515409839563
                      },
                      "81-90": {
                        "gradient_l2": 16.26494598388672,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6995108695652175,
                        "train_loss": 3.231661822878081,
                        "val_acc": 0.7183189655172414,
                        "val_ce_original": 0.7567726465066273,
                        "val_ce_sample_weighted": 0.7651184470489107
                      },
                      "91-100": {
                        "gradient_l2": 16.653121185302734,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7075271739130435,
                        "train_loss": 3.1758120096963025,
                        "val_acc": 0.727801724137931,
                        "val_ce_original": 0.7413336970408757,
                        "val_ce_sample_weighted": 0.7495779350913805
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.122474670410156,
                      "learning_rate": 0.001,
                      "train_acc": 0.7157608695652173,
                      "train_loss": 3.1498757970744165,
                      "val_acc": 0.7446120689655172,
                      "val_ce_original": 0.7437418003877004,
                      "val_ce_sample_weighted": 0.7532949437355173
                    },
                    "selected_epoch": 99,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-X-BNCI2014001-seed5-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.307945680618285,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4991847826086956,
                        "train_loss": 4.662149720356383,
                        "val_acc": 0.5432112068965518,
                        "val_ce_original": 1.1062248690923053,
                        "val_ce_sample_weighted": 1.1159946922598212
                      },
                      "11-20": {
                        "gradient_l2": 16.513567447662354,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6264945652173913,
                        "train_loss": 3.8941867170662716,
                        "val_acc": 0.6798491379310345,
                        "val_ce_original": 0.8858003461360932,
                        "val_ce_sample_weighted": 0.8961142632467993
                      },
                      "21-30": {
                        "gradient_l2": 18.01203966140747,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6658423913043479,
                        "train_loss": 3.584607553482056,
                        "val_acc": 0.7066810344827587,
                        "val_ce_original": 0.803367854555448,
                        "val_ce_sample_weighted": 0.8118171875846796
                      },
                      "81-90": {
                        "gradient_l2": 17.13375644683838,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7298913043478261,
                        "train_loss": 3.0057353714416766,
                        "val_acc": 0.7532327586206897,
                        "val_ce_original": 0.6895470150311788,
                        "val_ce_sample_weighted": 0.6934185080487153
                      },
                      "91-100": {
                        "gradient_l2": 17.259837055206297,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7345380434782609,
                        "train_loss": 2.945505243334277,
                        "val_acc": 0.7493534482758621,
                        "val_ce_original": 0.6868695976336798,
                        "val_ce_sample_weighted": 0.6909922088014667
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.94338035583496,
                      "learning_rate": 0.001,
                      "train_acc": 0.7293478260869565,
                      "train_loss": 3.0112565961377373,
                      "val_acc": 0.7758620689655172,
                      "val_ce_original": 0.6969898899396261,
                      "val_ce_sample_weighted": 0.6984779012614283
                    },
                    "selected_epoch": 79,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-X-BNCI2014001-seed5-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.64943199157715,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4955978260869565,
                        "train_loss": 4.615713495632697,
                        "val_acc": 0.5545258620689655,
                        "val_ce_original": 1.0984701577822367,
                        "val_ce_sample_weighted": 1.1062324188906572
                      },
                      "11-20": {
                        "gradient_l2": 16.05719575881958,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6142934782608697,
                        "train_loss": 3.915245951044148,
                        "val_acc": 0.6641163793103448,
                        "val_ce_original": 0.9111874485015867,
                        "val_ce_sample_weighted": 0.9193851824464471
                      },
                      "21-30": {
                        "gradient_l2": 15.501030540466308,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6502173913043479,
                        "train_loss": 3.6293092365922597,
                        "val_acc": 0.694073275862069,
                        "val_ce_original": 0.8385235871871313,
                        "val_ce_sample_weighted": 0.8457845776245513
                      },
                      "81-90": {
                        "gradient_l2": 14.596171569824218,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7235054347826086,
                        "train_loss": 3.0219776827713534,
                        "val_acc": 0.740301724137931,
                        "val_ce_original": 0.7214525647958119,
                        "val_ce_sample_weighted": 0.7259037465884768
                      },
                      "91-100": {
                        "gradient_l2": 15.866342449188233,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7276358695652174,
                        "train_loss": 2.975460694165065,
                        "val_acc": 0.7485991379310345,
                        "val_ce_original": 0.7066395515203475,
                        "val_ce_sample_weighted": 0.7114225654766477
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.055962562561035,
                      "learning_rate": 0.001,
                      "train_acc": 0.7258152173913044,
                      "train_loss": 2.9446502348472334,
                      "val_acc": 0.7553879310344828,
                      "val_ce_original": 0.6905595660209656,
                      "val_ce_sample_weighted": 0.6949546419340988
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-X-BNCI2014001-seed5-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.466906929016114,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5049184782608696,
                        "train_loss": 4.58870070843861,
                        "val_acc": 0.5689655172413792,
                        "val_ce_original": 1.07281685590744,
                        "val_ce_sample_weighted": 1.083648913687673
                      },
                      "11-20": {
                        "gradient_l2": 17.05502233505249,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6306521739130434,
                        "train_loss": 3.8052419662475585,
                        "val_acc": 0.7021551724137931,
                        "val_ce_original": 0.8494302829106649,
                        "val_ce_sample_weighted": 0.8600125621105063
                      },
                      "21-30": {
                        "gradient_l2": 19.990366744995118,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6734782608695652,
                        "train_loss": 3.4746032686069093,
                        "val_acc": 0.7326508620689655,
                        "val_ce_original": 0.7622125905752182,
                        "val_ce_sample_weighted": 0.7701123040297937
                      },
                      "81-90": {
                        "gradient_l2": 18.29249486923218,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7394293478260869,
                        "train_loss": 2.867347022788278,
                        "val_acc": 0.7729525862068967,
                        "val_ce_original": 0.6463323895136515,
                        "val_ce_sample_weighted": 0.6470197722829621
                      },
                      "91-100": {
                        "gradient_l2": 20.890912818908692,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7452445652173914,
                        "train_loss": 2.834769143729374,
                        "val_acc": 0.7752155172413794,
                        "val_ce_original": 0.6411463278532029,
                        "val_ce_sample_weighted": 0.6430192607230154
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.017993927001953,
                      "learning_rate": 0.001,
                      "train_acc": 0.7361413043478261,
                      "train_loss": 2.846352725193418,
                      "val_acc": 0.7866379310344828,
                      "val_ce_original": 0.6440538505713145,
                      "val_ce_sample_weighted": 0.6474688772497506
                    },
                    "selected_epoch": 91,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-X-BNCI2014001-seed5-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.495579862594605,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.49043478260869566,
                        "train_loss": 4.650045457790638,
                        "val_acc": 0.5436422413793104,
                        "val_ce_original": 1.1022453514734907,
                        "val_ce_sample_weighted": 1.110942423960258
                      },
                      "11-20": {
                        "gradient_l2": 14.88421564102173,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6053804347826087,
                        "train_loss": 3.972267279542726,
                        "val_acc": 0.6539870689655174,
                        "val_ce_original": 0.9262456782658894,
                        "val_ce_sample_weighted": 0.9364733038277462
                      },
                      "21-30": {
                        "gradient_l2": 16.428905773162843,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6395652173913045,
                        "train_loss": 3.7262587423982287,
                        "val_acc": 0.6904094827586207,
                        "val_ce_original": 0.8596142896016439,
                        "val_ce_sample_weighted": 0.8686324043520566
                      },
                      "81-90": {
                        "gradient_l2": 15.822062778472901,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7048913043478261,
                        "train_loss": 3.162228714597636,
                        "val_acc": 0.7369612068965516,
                        "val_ce_original": 0.7459996813535691,
                        "val_ce_sample_weighted": 0.7514639515301276
                      },
                      "91-100": {
                        "gradient_l2": 16.148773765563966,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7100271739130435,
                        "train_loss": 3.1136384244622852,
                        "val_acc": 0.7393318965517242,
                        "val_ce_original": 0.735102254152298,
                        "val_ce_sample_weighted": 0.741029054748601
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.678556442260742,
                      "learning_rate": 0.001,
                      "train_acc": 0.7086956521739131,
                      "train_loss": 3.136233798388777,
                      "val_acc": 0.7510775862068966,
                      "val_ce_original": 0.7350614408651988,
                      "val_ce_sample_weighted": 0.7401100150470076
                    },
                    "selected_epoch": 97,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-X-BNCI2014001-seed5-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.587532663345337,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.473695652173913,
                        "train_loss": 4.7968300737183664,
                        "val_acc": 0.5247844827586207,
                        "val_ce_original": 1.1393414187431337,
                        "val_ce_sample_weighted": 1.147990711804094
                      },
                      "11-20": {
                        "gradient_l2": 14.81285057067871,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.595570652173913,
                        "train_loss": 4.118758111164487,
                        "val_acc": 0.647521551724138,
                        "val_ce_original": 0.951256597439448,
                        "val_ce_sample_weighted": 0.9619226373475172
                      },
                      "21-30": {
                        "gradient_l2": 16.162151718139647,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6310869565217392,
                        "train_loss": 3.8218266417240274,
                        "val_acc": 0.681573275862069,
                        "val_ce_original": 0.8672728963692984,
                        "val_ce_sample_weighted": 0.8757634019029551
                      },
                      "81-90": {
                        "gradient_l2": 16.69775609970093,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7045923913043478,
                        "train_loss": 3.215023249593274,
                        "val_acc": 0.7390086206896551,
                        "val_ce_original": 0.7401981153090794,
                        "val_ce_sample_weighted": 0.7462245519818931
                      },
                      "91-100": {
                        "gradient_l2": 17.061842346191405,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.709429347826087,
                        "train_loss": 3.168568325042725,
                        "val_acc": 0.7421336206896552,
                        "val_ce_original": 0.7291064379612605,
                        "val_ce_sample_weighted": 0.7353202392315042
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.576544761657715,
                      "learning_rate": 0.001,
                      "train_acc": 0.7111413043478261,
                      "train_loss": 3.2052118901548714,
                      "val_acc": 0.7521551724137931,
                      "val_ce_original": 0.7275650878747304,
                      "val_ce_sample_weighted": 0.7341774023812393
                    },
                    "selected_epoch": 91,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-X-BNCI2014001-seed5-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.00693302154541,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4887771739130435,
                        "train_loss": 4.729789440385227,
                        "val_acc": 0.5530172413793103,
                        "val_ce_original": 1.1174983640511829,
                        "val_ce_sample_weighted": 1.1227789258134777
                      },
                      "11-20": {
                        "gradient_l2": 15.381257343292237,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.609375,
                        "train_loss": 4.0083562287791015,
                        "val_acc": 0.6701508620689655,
                        "val_ce_original": 0.910527825752894,
                        "val_ce_sample_weighted": 0.9165998966529451
                      },
                      "21-30": {
                        "gradient_l2": 16.763900375366212,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6392934782608696,
                        "train_loss": 3.724104881697687,
                        "val_acc": 0.6965517241379311,
                        "val_ce_original": 0.8367277999718985,
                        "val_ce_sample_weighted": 0.8410232186317443
                      },
                      "81-90": {
                        "gradient_l2": 15.963770961761474,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7086141304347826,
                        "train_loss": 3.1573978826917455,
                        "val_acc": 0.7423491379310345,
                        "val_ce_original": 0.728507951895396,
                        "val_ce_sample_weighted": 0.73160903207187
                      },
                      "91-100": {
                        "gradient_l2": 17.580174827575682,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.713179347826087,
                        "train_loss": 3.112044242743788,
                        "val_acc": 0.7494612068965517,
                        "val_ce_original": 0.7175304232041041,
                        "val_ce_sample_weighted": 0.7203198073239162
                      }
                    },
                    "selected": {
                      "gradient_l2": 27.227767944335938,
                      "learning_rate": 0.001,
                      "train_acc": 0.7084239130434783,
                      "train_loss": 3.128046150865226,
                      "val_acc": 0.7618534482758621,
                      "val_ce_original": 0.7113998115062714,
                      "val_ce_sample_weighted": 0.7133603260434908
                    },
                    "selected_epoch": 92,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  }
                }
              },
              "disposition": "STOP_NO_WHOLE_UTILITY",
              "fold_metrics": {
                "seed3-outer0": {
                  "M4": {
                    "brier": 0.4941209993385303,
                    "confusion": [
                      [
                        93,
                        31,
                        13,
                        7
                      ],
                      [
                        38,
                        95,
                        8,
                        3
                      ],
                      [
                        9,
                        14,
                        98,
                        23
                      ],
                      [
                        15,
                        2,
                        40,
                        87
                      ]
                    ],
                    "correct": 373,
                    "counts": [
                      155,
                      142,
                      159,
                      120
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.5625,
                      "feet_tongue_direct": 72.91666666666667,
                      "group_accuracy": 87.67361111111111,
                      "group_errors": 71,
                      "hand_pred_pct": 51.5625,
                      "nll_group": 0.32828759421444864,
                      "nll_within": 0.5763956212360168,
                      "true_hand_direct": 72.22222222222223,
                      "within_blocked": 45,
                      "within_correct": 418
                    },
                    "macro_f1_pct": 64.80912096226345,
                    "minimum_count_errors": 26,
                    "nll": 0.9046832154504655,
                    "pairwise_auc": {
                      "0-1": 0.8107638888888888,
                      "0-2": 0.9500868055555556,
                      "0-3": 0.9283371913580247,
                      "1-2": 0.9603105709876543,
                      "1-3": 0.9690393518518519,
                      "2-3": 0.7926793981481481
                    },
                    "recall_pct": {
                      "0": 64.58333333333333,
                      "1": 65.97222222222223,
                      "2": 68.05555555555556,
                      "3": 60.416666666666664
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.44282029539808104,
                    "confusion": [
                      [
                        110,
                        19,
                        12,
                        3
                      ],
                      [
                        38,
                        100,
                        6,
                        0
                      ],
                      [
                        12,
                        3,
                        105,
                        24
                      ],
                      [
                        17,
                        2,
                        35,
                        90
                      ]
                    ],
                    "correct": 405,
                    "counts": [
                      177,
                      124,
                      158,
                      117
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.2569444444444446,
                      "feet_tongue_direct": 76.04166666666667,
                      "group_accuracy": 90.45138888888889,
                      "group_errors": 55,
                      "hand_pred_pct": 52.25694444444444,
                      "nll_group": 0.3134908377466974,
                      "nll_within": 0.5047769987212567,
                      "true_hand_direct": 78.125,
                      "within_blocked": 39,
                      "within_correct": 444
                    },
                    "macro_f1_pct": 70.41615807481301,
                    "minimum_count_errors": 47,
                    "nll": 0.8182678364679541,
                    "pairwise_auc": {
                      "0-1": 0.8829089506172839,
                      "0-2": 0.9618055555555556,
                      "0-3": 0.9496045524691358,
                      "1-2": 0.9791666666666666,
                      "1-3": 0.9811921296296297,
                      "2-3": 0.8160204475308642
                    },
                    "recall_pct": {
                      "0": 76.38888888888889,
                      "1": 69.44444444444444,
                      "2": 72.91666666666667,
                      "3": 62.5
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Q": {
                    "brier": 0.45784139523088463,
                    "confusion": [
                      [
                        104,
                        22,
                        12,
                        6
                      ],
                      [
                        39,
                        98,
                        7,
                        0
                      ],
                      [
                        12,
                        7,
                        100,
                        25
                      ],
                      [
                        18,
                        1,
                        42,
                        83
                      ]
                    ],
                    "correct": 385,
                    "counts": [
                      173,
                      128,
                      161,
                      114
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.2569444444444446,
                      "feet_tongue_direct": 73.95833333333333,
                      "group_accuracy": 89.0625,
                      "group_errors": 63,
                      "hand_pred_pct": 52.25694444444444,
                      "nll_group": 0.29672335033594216,
                      "nll_within": 0.5426697194909313,
                      "true_hand_direct": 77.08333333333333,
                      "within_blocked": 50,
                      "within_correct": 435
                    },
                    "macro_f1_pct": 66.8972053120922,
                    "minimum_count_errors": 46,
                    "nll": 0.8393930698268736,
                    "pairwise_auc": {
                      "0-1": 0.8703221450617284,
                      "0-2": 0.9599247685185185,
                      "0-3": 0.9368730709876543,
                      "1-2": 0.97265625,
                      "1-3": 0.9796971450617284,
                      "2-3": 0.8026138117283951
                    },
                    "recall_pct": {
                      "0": 72.22222222222223,
                      "1": 68.05555555555556,
                      "2": 69.44444444444444,
                      "3": 57.638888888888886
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "X": {
                    "brier": 0.4732520745976957,
                    "confusion": [
                      [
                        102,
                        17,
                        20,
                        5
                      ],
                      [
                        37,
                        99,
                        6,
                        2
                      ],
                      [
                        11,
                        5,
                        102,
                        26
                      ],
                      [
                        17,
                        4,
                        46,
                        77
                      ]
                    ],
                    "correct": 380,
                    "counts": [
                      167,
                      125,
                      174,
                      110
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.6944444444444444,
                      "feet_tongue_direct": 71.52777777777777,
                      "group_accuracy": 87.84722222222223,
                      "group_errors": 70,
                      "hand_pred_pct": 50.69444444444444,
                      "nll_group": 0.3087327501134951,
                      "nll_within": 0.5502620429226114,
                      "true_hand_direct": 78.47222222222223,
                      "within_blocked": 52,
                      "within_correct": 432
                    },
                    "macro_f1_pct": 65.99541697923136,
                    "minimum_count_errors": 53,
                    "nll": 0.8589947930361065,
                    "pairwise_auc": {
                      "0-1": 0.8573495370370371,
                      "0-2": 0.9588638117283951,
                      "0-3": 0.9448302469135802,
                      "1-2": 0.9784432870370371,
                      "1-3": 0.9754050925925926,
                      "2-3": 0.7946084104938271
                    },
                    "recall_pct": {
                      "0": 70.83333333333333,
                      "1": 68.75,
                      "2": 70.83333333333333,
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
                "seed3-outer1": {
                  "M4": {
                    "brier": 0.6670560563776188,
                    "confusion": [
                      [
                        36,
                        12,
                        53,
                        43
                      ],
                      [
                        14,
                        48,
                        48,
                        34
                      ],
                      [
                        7,
                        10,
                        100,
                        27
                      ],
                      [
                        8,
                        29,
                        27,
                        80
                      ]
                    ],
                    "correct": 264,
                    "counts": [
                      65,
                      99,
                      228,
                      184
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 21.52777777777778,
                      "feet_tongue_direct": 72.22222222222223,
                      "group_accuracy": 59.72222222222222,
                      "group_errors": 232,
                      "hand_pred_pct": 28.47222222222222,
                      "nll_group": 0.6814403810115937,
                      "nll_within": 0.5557286139700373,
                      "true_hand_direct": 70.13888888888889,
                      "within_blocked": 146,
                      "within_correct": 410
                    },
                    "macro_f1_pct": 44.12496556753738,
                    "minimum_count_errors": 124,
                    "nll": 1.237168994981631,
                    "pairwise_auc": {
                      "0-1": 0.7739679783950617,
                      "0-2": 0.7732445987654321,
                      "0-3": 0.7765721450617284,
                      "1-2": 0.8061824845679012,
                      "1-3": 0.7230902777777778,
                      "2-3": 0.8155381944444444
                    },
                    "recall_pct": {
                      "0": 25.0,
                      "1": 33.333333333333336,
                      "2": 69.44444444444444,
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
                    "brier": 0.6965737317594534,
                    "confusion": [
                      [
                        30,
                        8,
                        41,
                        65
                      ],
                      [
                        9,
                        34,
                        34,
                        67
                      ],
                      [
                        4,
                        11,
                        79,
                        50
                      ],
                      [
                        15,
                        11,
                        12,
                        106
                      ]
                    ],
                    "correct": 249,
                    "counts": [
                      58,
                      64,
                      166,
                      288
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 28.819444444444443,
                      "feet_tongue_direct": 75.0,
                      "group_accuracy": 56.94444444444444,
                      "group_errors": 248,
                      "hand_pred_pct": 21.180555555555557,
                      "nll_group": 0.7205201742013968,
                      "nll_within": 0.5680449645300081,
                      "true_hand_direct": 69.44444444444444,
                      "within_blocked": 167,
                      "within_correct": 416
                    },
                    "macro_f1_pct": 40.609273499723834,
                    "minimum_count_errors": 166,
                    "nll": 1.288565138731405,
                    "pairwise_auc": {
                      "0-1": 0.7638888888888888,
                      "0-2": 0.7288290895061729,
                      "0-3": 0.6902006172839507,
                      "1-2": 0.7635030864197531,
                      "1-3": 0.6954571759259259,
                      "2-3": 0.8111014660493827
                    },
                    "recall_pct": {
                      "0": 20.833333333333332,
                      "1": 23.61111111111111,
                      "2": 54.861111111111114,
                      "3": 73.61111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Q": {
                    "brier": 0.6741708983994125,
                    "confusion": [
                      [
                        34,
                        17,
                        58,
                        35
                      ],
                      [
                        13,
                        47,
                        47,
                        37
                      ],
                      [
                        4,
                        10,
                        99,
                        31
                      ],
                      [
                        15,
                        24,
                        24,
                        81
                      ]
                    ],
                    "correct": 261,
                    "counts": [
                      66,
                      98,
                      228,
                      184
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 21.52777777777778,
                      "feet_tongue_direct": 72.22222222222223,
                      "group_accuracy": 60.06944444444444,
                      "group_errors": 230,
                      "hand_pred_pct": 28.47222222222222,
                      "nll_group": 0.7027403238059343,
                      "nll_within": 0.5542620263239039,
                      "true_hand_direct": 68.05555555555556,
                      "within_blocked": 143,
                      "within_correct": 404
                    },
                    "macro_f1_pct": 43.45999448540397,
                    "minimum_count_errors": 124,
                    "nll": 1.257002350129838,
                    "pairwise_auc": {
                      "0-1": 0.7624421296296297,
                      "0-2": 0.7593074845679012,
                      "0-3": 0.7356288580246914,
                      "1-2": 0.7743055555555556,
                      "1-3": 0.7203896604938271,
                      "2-3": 0.8228202160493827
                    },
                    "recall_pct": {
                      "0": 23.61111111111111,
                      "1": 32.638888888888886,
                      "2": 68.75,
                      "3": 56.25
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "X": {
                    "brier": 0.6690787964528785,
                    "confusion": [
                      [
                        41,
                        20,
                        29,
                        54
                      ],
                      [
                        18,
                        45,
                        31,
                        50
                      ],
                      [
                        6,
                        19,
                        67,
                        52
                      ],
                      [
                        13,
                        18,
                        10,
                        103
                      ]
                    ],
                    "correct": 256,
                    "counts": [
                      78,
                      102,
                      137,
                      259
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 18.75,
                      "feet_tongue_direct": 72.91666666666667,
                      "group_accuracy": 61.80555555555556,
                      "group_errors": 220,
                      "hand_pred_pct": 31.25,
                      "nll_group": 0.6573798636929215,
                      "nll_within": 0.5813824149445838,
                      "true_hand_direct": 67.70833333333333,
                      "within_blocked": 149,
                      "within_correct": 405
                    },
                    "macro_f1_pct": 43.08144021024568,
                    "minimum_count_errors": 115,
                    "nll": 1.2387622786375052,
                    "pairwise_auc": {
                      "0-1": 0.7467206790123457,
                      "0-2": 0.7683256172839507,
                      "0-3": 0.7386188271604939,
                      "1-2": 0.7648533950617284,
                      "1-3": 0.7373649691358025,
                      "2-3": 0.8048804012345679
                    },
                    "recall_pct": {
                      "0": 28.47222222222222,
                      "1": 31.25,
                      "2": 46.52777777777778,
                      "3": 71.52777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed3-outer2": {
                  "M4": {
                    "brier": 0.3515391323726734,
                    "confusion": [
                      [
                        128,
                        4,
                        7,
                        5
                      ],
                      [
                        45,
                        72,
                        20,
                        7
                      ],
                      [
                        12,
                        3,
                        123,
                        6
                      ],
                      [
                        11,
                        5,
                        11,
                        117
                      ]
                    ],
                    "correct": 440,
                    "counts": [
                      196,
                      84,
                      161,
                      135
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.3888888888888888,
                      "feet_tongue_direct": 90.97222222222223,
                      "group_accuracy": 87.84722222222223,
                      "group_errors": 70,
                      "hand_pred_pct": 48.611111111111114,
                      "nll_group": 0.3272761958244033,
                      "nll_within": 0.33696484093210344,
                      "true_hand_direct": 79.16666666666667,
                      "within_blocked": 50,
                      "within_correct": 490
                    },
                    "macro_f1_pct": 75.74467945768862,
                    "minimum_count_errors": 69,
                    "nll": 0.6642410367565067,
                    "pairwise_auc": {
                      "0-1": 0.9298321759259259,
                      "0-2": 0.9780574845679012,
                      "0-3": 0.9741512345679012,
                      "1-2": 0.9653260030864198,
                      "1-3": 0.9749710648148148,
                      "2-3": 0.9746817129629629
                    },
                    "recall_pct": {
                      "0": 88.88888888888889,
                      "1": 50.0,
                      "2": 85.41666666666667,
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
                    "brier": 0.31781206509059645,
                    "confusion": [
                      [
                        124,
                        6,
                        11,
                        3
                      ],
                      [
                        27,
                        102,
                        10,
                        5
                      ],
                      [
                        11,
                        2,
                        125,
                        6
                      ],
                      [
                        16,
                        5,
                        13,
                        110
                      ]
                    ],
                    "correct": 461,
                    "counts": [
                      178,
                      115,
                      159,
                      124
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.8680555555555556,
                      "feet_tongue_direct": 89.58333333333333,
                      "group_accuracy": 89.0625,
                      "group_errors": 63,
                      "hand_pred_pct": 50.86805555555556,
                      "nll_group": 0.3272518147598157,
                      "nll_within": 0.28139841987545444,
                      "true_hand_direct": 87.15277777777777,
                      "within_blocked": 48,
                      "within_correct": 509
                    },
                    "macro_f1_pct": 80.09522884218498,
                    "minimum_count_errors": 49,
                    "nll": 0.6086502346352702,
                    "pairwise_auc": {
                      "0-1": 0.9657118055555556,
                      "0-2": 0.9690393518518519,
                      "0-3": 0.9657600308641975,
                      "1-2": 0.9887152777777778,
                      "1-3": 0.9794560185185185,
                      "2-3": 0.9727527006172839
                    },
                    "recall_pct": {
                      "0": 86.11111111111111,
                      "1": 70.83333333333333,
                      "2": 86.80555555555556,
                      "3": 76.38888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Q": {
                    "brier": 0.2986008734541232,
                    "confusion": [
                      [
                        128,
                        5,
                        6,
                        5
                      ],
                      [
                        25,
                        104,
                        12,
                        3
                      ],
                      [
                        12,
                        3,
                        125,
                        4
                      ],
                      [
                        6,
                        6,
                        12,
                        120
                      ]
                    ],
                    "correct": 477,
                    "counts": [
                      171,
                      118,
                      155,
                      132
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.1736111111111111,
                      "feet_tongue_direct": 92.36111111111111,
                      "group_accuracy": 90.79861111111111,
                      "group_errors": 53,
                      "hand_pred_pct": 50.173611111111114,
                      "nll_group": 0.3086065841116467,
                      "nll_within": 0.26682876698264163,
                      "true_hand_direct": 87.5,
                      "within_blocked": 41,
                      "within_correct": 518
                    },
                    "macro_f1_pct": 82.80692902996255,
                    "minimum_count_errors": 38,
                    "nll": 0.5754353510942883,
                    "pairwise_auc": {
                      "0-1": 0.9598765432098766,
                      "0-2": 0.9823013117283951,
                      "0-3": 0.9810956790123457,
                      "1-2": 0.9836516203703703,
                      "1-3": 0.980420524691358,
                      "2-3": 0.9761284722222222
                    },
                    "recall_pct": {
                      "0": 88.88888888888889,
                      "1": 72.22222222222223,
                      "2": 86.80555555555556,
                      "3": 83.33333333333333
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "X": {
                    "brier": 0.3119077149347127,
                    "confusion": [
                      [
                        133,
                        3,
                        3,
                        5
                      ],
                      [
                        26,
                        102,
                        8,
                        8
                      ],
                      [
                        9,
                        8,
                        118,
                        9
                      ],
                      [
                        9,
                        8,
                        11,
                        116
                      ]
                    ],
                    "correct": 469,
                    "counts": [
                      177,
                      121,
                      140,
                      138
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.7361111111111112,
                      "feet_tongue_direct": 90.27777777777777,
                      "group_accuracy": 89.93055555555556,
                      "group_errors": 58,
                      "hand_pred_pct": 51.736111111111114,
                      "nll_group": 0.31559852784278636,
                      "nll_within": 0.28305475355723186,
                      "true_hand_direct": 88.54166666666667,
                      "within_blocked": 46,
                      "within_correct": 515
                    },
                    "macro_f1_pct": 81.30381769614348,
                    "minimum_count_errors": 33,
                    "nll": 0.5986532814000183,
                    "pairwise_auc": {
                      "0-1": 0.9638792438271605,
                      "0-2": 0.9824942129629629,
                      "0-3": 0.9756462191358025,
                      "1-2": 0.9795524691358025,
                      "1-3": 0.9722704475308642,
                      "2-3": 0.9693769290123457
                    },
                    "recall_pct": {
                      "0": 92.36111111111111,
                      "1": 70.83333333333333,
                      "2": 81.94444444444444,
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
                "seed3-outer3": {
                  "M4": {
                    "brier": 0.5994689926305428,
                    "confusion": [
                      [
                        60,
                        31,
                        48,
                        5
                      ],
                      [
                        17,
                        89,
                        32,
                        6
                      ],
                      [
                        11,
                        26,
                        99,
                        8
                      ],
                      [
                        11,
                        36,
                        47,
                        50
                      ]
                    ],
                    "correct": 298,
                    "counts": [
                      99,
                      182,
                      226,
                      69
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.2152777777777777,
                      "feet_tongue_direct": 73.26388888888889,
                      "group_accuracy": 69.61805555555556,
                      "group_errors": 175,
                      "hand_pred_pct": 48.78472222222222,
                      "nll_group": 0.5515390364878792,
                      "nll_within": 0.5308142562705539,
                      "true_hand_direct": 73.61111111111111,
                      "within_blocked": 125,
                      "within_correct": 423
                    },
                    "macro_f1_pct": 51.11145334106825,
                    "minimum_count_errors": 120,
                    "nll": 1.082353292758433,
                    "pairwise_auc": {
                      "0-1": 0.812548225308642,
                      "0-2": 0.8175636574074074,
                      "0-3": 0.9198495370370371,
                      "1-2": 0.851610725308642,
                      "1-3": 0.8892746913580247,
                      "2-3": 0.8692129629629629
                    },
                    "recall_pct": {
                      "0": 41.666666666666664,
                      "1": 61.80555555555556,
                      "2": 68.75,
                      "3": 34.72222222222222
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.6113241922364635,
                    "confusion": [
                      [
                        25,
                        45,
                        61,
                        13
                      ],
                      [
                        0,
                        105,
                        34,
                        5
                      ],
                      [
                        4,
                        27,
                        98,
                        15
                      ],
                      [
                        3,
                        39,
                        30,
                        72
                      ]
                    ],
                    "correct": 300,
                    "counts": [
                      32,
                      216,
                      223,
                      105
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 6.944444444444445,
                      "feet_tongue_direct": 77.08333333333333,
                      "group_accuracy": 67.70833333333333,
                      "group_errors": 186,
                      "hand_pred_pct": 43.05555555555556,
                      "nll_group": 0.5716885031401167,
                      "nll_within": 0.5505508245291478,
                      "true_hand_direct": 65.97222222222223,
                      "within_blocked": 112,
                      "within_correct": 412
                    },
                    "macro_f1_pct": 49.49493602350945,
                    "minimum_count_errors": 151,
                    "nll": 1.1222393276692644,
                    "pairwise_auc": {
                      "0-1": 0.8338638117283951,
                      "0-2": 0.7830825617283951,
                      "0-3": 0.9194155092592593,
                      "1-2": 0.839795524691358,
                      "1-3": 0.9046103395061729,
                      "2-3": 0.8635223765432098
                    },
                    "recall_pct": {
                      "0": 17.36111111111111,
                      "1": 72.91666666666667,
                      "2": 68.05555555555556,
                      "3": 50.0
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Q": {
                    "brier": 0.5960675279995892,
                    "confusion": [
                      [
                        43,
                        45,
                        53,
                        3
                      ],
                      [
                        6,
                        99,
                        35,
                        4
                      ],
                      [
                        8,
                        25,
                        97,
                        14
                      ],
                      [
                        6,
                        41,
                        31,
                        66
                      ]
                    ],
                    "correct": 305,
                    "counts": [
                      63,
                      210,
                      216,
                      87
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.6041666666666665,
                      "feet_tongue_direct": 78.125,
                      "group_accuracy": 69.61805555555556,
                      "group_errors": 175,
                      "hand_pred_pct": 47.395833333333336,
                      "nll_group": 0.5639856449162806,
                      "nll_within": 0.525092496444743,
                      "true_hand_direct": 71.52777777777777,
                      "within_blocked": 126,
                      "within_correct": 431
                    },
                    "macro_f1_pct": 52.127460785345825,
                    "minimum_count_errors": 138,
                    "nll": 1.0890781413610238,
                    "pairwise_auc": {
                      "0-1": 0.8410011574074074,
                      "0-2": 0.7895447530864198,
                      "0-3": 0.9201388888888888,
                      "1-2": 0.8357928240740741,
                      "1-3": 0.8956404320987654,
                      "2-3": 0.8643422067901234
                    },
                    "recall_pct": {
                      "0": 29.86111111111111,
                      "1": 68.75,
                      "2": 67.36111111111111,
                      "3": 45.833333333333336
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "X": {
                    "brier": 0.5802584802423415,
                    "confusion": [
                      [
                        64,
                        33,
                        41,
                        6
                      ],
                      [
                        11,
                        97,
                        30,
                        6
                      ],
                      [
                        12,
                        28,
                        88,
                        16
                      ],
                      [
                        8,
                        30,
                        30,
                        76
                      ]
                    ],
                    "correct": 325,
                    "counts": [
                      95,
                      188,
                      189,
                      104
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.8680555555555556,
                      "feet_tongue_direct": 77.43055555555556,
                      "group_accuracy": 72.04861111111111,
                      "group_errors": 161,
                      "hand_pred_pct": 49.13194444444444,
                      "nll_group": 0.5462775206692556,
                      "nll_within": 0.5121304479914938,
                      "true_hand_direct": 77.08333333333333,
                      "within_blocked": 120,
                      "within_correct": 445
                    },
                    "macro_f1_pct": 56.53334893222639,
                    "minimum_count_errors": 89,
                    "nll": 1.0584079686607495,
                    "pairwise_auc": {
                      "0-1": 0.8305844907407407,
                      "0-2": 0.798852237654321,
                      "0-3": 0.9149305555555556,
                      "1-2": 0.835985725308642,
                      "1-3": 0.9003182870370371,
                      "2-3": 0.8561921296296297
                    },
                    "recall_pct": {
                      "0": 44.44444444444444,
                      "1": 67.36111111111111,
                      "2": 61.111111111111114,
                      "3": 52.77777777777778
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed3-outer4": {
                  "M4": {
                    "brier": 0.6472612810774938,
                    "confusion": [
                      [
                        133,
                        10,
                        0,
                        1
                      ],
                      [
                        23,
                        119,
                        0,
                        2
                      ],
                      [
                        74,
                        51,
                        18,
                        1
                      ],
                      [
                        81,
                        57,
                        0,
                        6
                      ]
                    ],
                    "correct": 276,
                    "counts": [
                      311,
                      237,
                      18,
                      10
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 45.138888888888886,
                      "feet_tongue_direct": 80.90277777777777,
                      "group_accuracy": 53.81944444444444,
                      "group_errors": 266,
                      "hand_pred_pct": 95.13888888888889,
                      "nll_group": 0.8834704999640806,
                      "nll_within": 0.39109670773034505,
                      "true_hand_direct": 88.19444444444444,
                      "within_blocked": 211,
                      "within_correct": 487
                    },
                    "macro_f1_pct": 37.73579001925459,
                    "minimum_count_errors": 260,
                    "nll": 1.2745672076944257,
                    "pairwise_auc": {
                      "0-1": 0.9480613425925926,
                      "0-2": 0.9241898148148148,
                      "0-3": 0.8529610339506173,
                      "1-2": 0.9079861111111112,
                      "1-3": 0.8056037808641975,
                      "2-3": 0.8965567129629629
                    },
                    "recall_pct": {
                      "0": 92.36111111111111,
                      "1": 82.63888888888889,
                      "2": 12.5,
                      "3": 4.166666666666667
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.677828441114044,
                    "confusion": [
                      [
                        138,
                        6,
                        0,
                        0
                      ],
                      [
                        41,
                        100,
                        2,
                        1
                      ],
                      [
                        97,
                        29,
                        18,
                        0
                      ],
                      [
                        122,
                        21,
                        0,
                        1
                      ]
                    ],
                    "correct": 257,
                    "counts": [
                      398,
                      156,
                      20,
                      2
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 46.18055555555556,
                      "feet_tongue_direct": 82.29166666666667,
                      "group_accuracy": 52.77777777777778,
                      "group_errors": 272,
                      "hand_pred_pct": 96.18055555555556,
                      "nll_group": 0.8479665486367891,
                      "nll_within": 0.4428672319247975,
                      "true_hand_direct": 83.33333333333333,
                      "within_blocked": 220,
                      "within_correct": 477
                    },
                    "macro_f1_pct": 35.22756460441317,
                    "minimum_count_errors": 266,
                    "nll": 1.2908337805615866,
                    "pairwise_auc": {
                      "0-1": 0.9565489969135802,
                      "0-2": 0.9230324074074074,
                      "0-3": 0.8285590277777778,
                      "1-2": 0.8938560956790124,
                      "1-3": 0.8244116512345679,
                      "2-3": 0.9069251543209876
                    },
                    "recall_pct": {
                      "0": 95.83333333333333,
                      "1": 69.44444444444444,
                      "2": 12.5,
                      "3": 0.6944444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Q": {
                    "brier": 0.6567469240648762,
                    "confusion": [
                      [
                        134,
                        9,
                        0,
                        1
                      ],
                      [
                        27,
                        115,
                        0,
                        2
                      ],
                      [
                        76,
                        46,
                        20,
                        2
                      ],
                      [
                        91,
                        48,
                        0,
                        5
                      ]
                    ],
                    "correct": 274,
                    "counts": [
                      328,
                      218,
                      20,
                      10
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 44.791666666666664,
                      "feet_tongue_direct": 81.25,
                      "group_accuracy": 54.166666666666664,
                      "group_errors": 264,
                      "hand_pred_pct": 94.79166666666667,
                      "nll_group": 0.8392737028647962,
                      "nll_within": 0.4039948224894482,
                      "true_hand_direct": 87.15277777777777,
                      "within_blocked": 211,
                      "within_correct": 485
                    },
                    "macro_f1_pct": 37.799830753776156,
                    "minimum_count_errors": 258,
                    "nll": 1.2432685253542441,
                    "pairwise_auc": {
                      "0-1": 0.9435281635802469,
                      "0-2": 0.9270833333333334,
                      "0-3": 0.8393132716049383,
                      "1-2": 0.9054301697530864,
                      "1-3": 0.8276427469135802,
                      "2-3": 0.9033082561728395
                    },
                    "recall_pct": {
                      "0": 93.05555555555556,
                      "1": 79.86111111111111,
                      "2": 13.88888888888889,
                      "3": 3.4722222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "X": {
                    "brier": 0.6711183493983114,
                    "confusion": [
                      [
                        139,
                        5,
                        0,
                        0
                      ],
                      [
                        35,
                        109,
                        0,
                        0
                      ],
                      [
                        84,
                        40,
                        19,
                        1
                      ],
                      [
                        104,
                        35,
                        0,
                        5
                      ]
                    ],
                    "correct": 272,
                    "counts": [
                      362,
                      189,
                      19,
                      6
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 45.65972222222222,
                      "feet_tongue_direct": 83.33333333333333,
                      "group_accuracy": 54.34027777777778,
                      "group_errors": 263,
                      "hand_pred_pct": 95.65972222222223,
                      "nll_group": 0.8798370986558859,
                      "nll_within": 0.4160183221304339,
                      "true_hand_direct": 86.11111111111111,
                      "within_blocked": 216,
                      "within_correct": 488
                    },
                    "macro_f1_pct": 37.59643175754139,
                    "minimum_count_errors": 263,
                    "nll": 1.2958554207863198,
                    "pairwise_auc": {
                      "0-1": 0.9482060185185185,
                      "0-2": 0.9117959104938271,
                      "0-3": 0.8521412037037037,
                      "1-2": 0.9099633487654321,
                      "1-3": 0.8191550925925926,
                      "2-3": 0.9016203703703703
                    },
                    "recall_pct": {
                      "0": 96.52777777777777,
                      "1": 75.69444444444444,
                      "2": 13.194444444444445,
                      "3": 3.4722222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed3-outer5": {
                  "M4": {
                    "brier": 0.8570299649081552,
                    "confusion": [
                      [
                        40,
                        7,
                        35,
                        62
                      ],
                      [
                        8,
                        23,
                        49,
                        64
                      ],
                      [
                        7,
                        2,
                        90,
                        45
                      ],
                      [
                        12,
                        2,
                        18,
                        112
                      ]
                    ],
                    "correct": 265,
                    "counts": [
                      67,
                      34,
                      192,
                      283
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 32.46527777777778,
                      "feet_tongue_direct": 75.34722222222223,
                      "group_accuracy": 59.548611111111114,
                      "group_errors": 233,
                      "hand_pred_pct": 17.53472222222222,
                      "nll_group": 1.618579208384436,
                      "nll_within": 0.7498653141814736,
                      "true_hand_direct": 77.77777777777777,
                      "within_blocked": 176,
                      "within_correct": 441
                    },
                    "macro_f1_pct": 42.44695838430316,
                    "minimum_count_errors": 187,
                    "nll": 2.36844452256591,
                    "pairwise_auc": {
                      "0-1": 0.8569637345679012,
                      "0-2": 0.8598090277777778,
                      "0-3": 0.8334297839506173,
                      "1-2": 0.8016493055555556,
                      "1-3": 0.7899305555555556,
                      "2-3": 0.8094618055555556
                    },
                    "recall_pct": {
                      "0": 27.77777777777778,
                      "1": 15.972222222222221,
                      "2": 62.5,
                      "3": 77.77777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.8924645186801938,
                    "confusion": [
                      [
                        19,
                        8,
                        38,
                        79
                      ],
                      [
                        4,
                        19,
                        44,
                        77
                      ],
                      [
                        3,
                        1,
                        89,
                        51
                      ],
                      [
                        5,
                        1,
                        23,
                        115
                      ]
                    ],
                    "correct": 242,
                    "counts": [
                      31,
                      29,
                      194,
                      322
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 39.583333333333336,
                      "feet_tongue_direct": 72.91666666666667,
                      "group_accuracy": 56.94444444444444,
                      "group_errors": 248,
                      "hand_pred_pct": 10.416666666666666,
                      "nll_group": 1.7530534480410533,
                      "nll_within": 0.6285717842885016,
                      "true_hand_direct": 79.16666666666667,
                      "within_blocked": 196,
                      "within_correct": 438
                    },
                    "macro_f1_pct": 36.42463717570441,
                    "minimum_count_errors": 228,
                    "nll": 2.3816252323295544,
                    "pairwise_auc": {
                      "0-1": 0.8792920524691358,
                      "0-2": 0.898389274691358,
                      "0-3": 0.8355516975308642,
                      "1-2": 0.8569637345679012,
                      "1-3": 0.8175636574074074,
                      "2-3": 0.7933545524691358
                    },
                    "recall_pct": {
                      "0": 13.194444444444445,
                      "1": 13.194444444444445,
                      "2": 61.80555555555556,
                      "3": 79.86111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Q": {
                    "brier": 0.8125185575745157,
                    "confusion": [
                      [
                        33,
                        10,
                        40,
                        61
                      ],
                      [
                        6,
                        34,
                        47,
                        57
                      ],
                      [
                        5,
                        5,
                        97,
                        37
                      ],
                      [
                        7,
                        5,
                        30,
                        102
                      ]
                    ],
                    "correct": 266,
                    "counts": [
                      51,
                      54,
                      214,
                      257
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 31.770833333333332,
                      "feet_tongue_direct": 74.65277777777777,
                      "group_accuracy": 60.59027777777778,
                      "group_errors": 227,
                      "hand_pred_pct": 18.229166666666668,
                      "nll_group": 1.3786253873006522,
                      "nll_within": 0.6603992378142607,
                      "true_hand_direct": 76.73611111111111,
                      "within_blocked": 170,
                      "within_correct": 436
                    },
                    "macro_f1_pct": 43.31308756969465,
                    "minimum_count_errors": 183,
                    "nll": 2.039024625114913,
                    "pairwise_auc": {
                      "0-1": 0.8668016975308642,
                      "0-2": 0.8824749228395061,
                      "0-3": 0.8365644290123457,
                      "1-2": 0.8347318672839507,
                      "1-3": 0.8006365740740741,
                      "2-3": 0.802710262345679
                    },
                    "recall_pct": {
                      "0": 22.916666666666668,
                      "1": 23.61111111111111,
                      "2": 67.36111111111111,
                      "3": 70.83333333333333
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "X": {
                    "brier": 0.813400925700734,
                    "confusion": [
                      [
                        32,
                        8,
                        47,
                        57
                      ],
                      [
                        6,
                        23,
                        58,
                        57
                      ],
                      [
                        6,
                        4,
                        103,
                        31
                      ],
                      [
                        8,
                        2,
                        33,
                        101
                      ]
                    ],
                    "correct": 259,
                    "counts": [
                      52,
                      37,
                      241,
                      246
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 34.548611111111114,
                      "feet_tongue_direct": 73.95833333333333,
                      "group_accuracy": 58.50694444444444,
                      "group_errors": 239,
                      "hand_pred_pct": 15.45138888888889,
                      "nll_group": 1.4993153628012201,
                      "nll_within": 0.5903919523971984,
                      "true_hand_direct": 80.20833333333333,
                      "within_blocked": 185,
                      "within_correct": 444
                    },
                    "macro_f1_pct": 40.84219779168477,
                    "minimum_count_errors": 199,
                    "nll": 2.089707315198419,
                    "pairwise_auc": {
                      "0-1": 0.8706114969135802,
                      "0-2": 0.8836805555555556,
                      "0-3": 0.8351176697530864,
                      "1-2": 0.8260030864197531,
                      "1-3": 0.7915702160493827,
                      "2-3": 0.8054591049382716
                    },
                    "recall_pct": {
                      "0": 22.22222222222222,
                      "1": 15.972222222222221,
                      "2": 71.52777777777777,
                      "3": 70.13888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed3-outer6": {
                  "M4": {
                    "brier": 0.4673957583490065,
                    "confusion": [
                      [
                        125,
                        9,
                        5,
                        5
                      ],
                      [
                        17,
                        110,
                        3,
                        14
                      ],
                      [
                        44,
                        24,
                        72,
                        4
                      ],
                      [
                        29,
                        30,
                        4,
                        81
                      ]
                    ],
                    "correct": 388,
                    "counts": [
                      215,
                      173,
                      84,
                      104
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 17.36111111111111,
                      "feet_tongue_direct": 89.58333333333333,
                      "group_accuracy": 73.26388888888889,
                      "group_errors": 154,
                      "hand_pred_pct": 67.36111111111111,
                      "nll_group": 0.5628182047226263,
                      "nll_within": 0.30579228828167104,
                      "true_hand_direct": 87.5,
                      "within_blocked": 122,
                      "within_correct": 510
                    },
                    "macro_f1_pct": 66.87974732629661,
                    "minimum_count_errors": 100,
                    "nll": 0.8686104930042974,
                    "pairwise_auc": {
                      "0-1": 0.9484953703703703,
                      "0-2": 0.9065393518518519,
                      "0-3": 0.9299286265432098,
                      "1-2": 0.9347993827160493,
                      "1-3": 0.8793885030864198,
                      "2-3": 0.9524980709876543
                    },
                    "recall_pct": {
                      "0": 86.80555555555556,
                      "1": 76.38888888888889,
                      "2": 50.0,
                      "3": 56.25
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.5399193811540202,
                    "confusion": [
                      [
                        121,
                        16,
                        6,
                        1
                      ],
                      [
                        17,
                        120,
                        4,
                        3
                      ],
                      [
                        47,
                        40,
                        54,
                        3
                      ],
                      [
                        46,
                        49,
                        6,
                        43
                      ]
                    ],
                    "correct": 338,
                    "counts": [
                      231,
                      225,
                      70,
                      50
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 29.166666666666668,
                      "feet_tongue_direct": 85.41666666666667,
                      "group_accuracy": 65.97222222222223,
                      "group_errors": 196,
                      "hand_pred_pct": 79.16666666666667,
                      "nll_group": 0.6372886358152184,
                      "nll_within": 0.36616113415032925,
                      "true_hand_direct": 86.45833333333333,
                      "within_blocked": 157,
                      "within_correct": 495
                    },
                    "macro_f1_pct": 56.09279259167002,
                    "minimum_count_errors": 168,
                    "nll": 1.0034497699655476,
                    "pairwise_auc": {
                      "0-1": 0.9408757716049383,
                      "0-2": 0.8608699845679012,
                      "0-3": 0.8984375,
                      "1-2": 0.8914930555555556,
                      "1-3": 0.9172453703703703,
                      "2-3": 0.9272762345679012
                    },
                    "recall_pct": {
                      "0": 84.02777777777777,
                      "1": 83.33333333333333,
                      "2": 37.5,
                      "3": 29.86111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Q": {
                    "brier": 0.46973462170346736,
                    "confusion": [
                      [
                        124,
                        10,
                        6,
                        4
                      ],
                      [
                        14,
                        116,
                        3,
                        11
                      ],
                      [
                        46,
                        28,
                        65,
                        5
                      ],
                      [
                        37,
                        21,
                        5,
                        81
                      ]
                    ],
                    "correct": 386,
                    "counts": [
                      221,
                      175,
                      79,
                      101
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 18.75,
                      "feet_tongue_direct": 88.88888888888889,
                      "group_accuracy": 72.91666666666667,
                      "group_errors": 156,
                      "hand_pred_pct": 68.75,
                      "nll_group": 0.5660791688150157,
                      "nll_within": 0.31240464692392617,
                      "true_hand_direct": 89.23611111111111,
                      "within_blocked": 127,
                      "within_correct": 513
                    },
                    "macro_f1_pct": 66.27272282796929,
                    "minimum_count_errors": 108,
                    "nll": 0.8784838157389417,
                    "pairwise_auc": {
                      "0-1": 0.9562114197530864,
                      "0-2": 0.8924093364197531,
                      "0-3": 0.9282407407407407,
                      "1-2": 0.9134355709876543,
                      "1-3": 0.9186921296296297,
                      "2-3": 0.9510030864197531
                    },
                    "recall_pct": {
                      "0": 86.11111111111111,
                      "1": 80.55555555555556,
                      "2": 45.138888888888886,
                      "3": 56.25
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "X": {
                    "brier": 0.4930293136293015,
                    "confusion": [
                      [
                        125,
                        9,
                        6,
                        4
                      ],
                      [
                        23,
                        109,
                        4,
                        8
                      ],
                      [
                        50,
                        17,
                        73,
                        4
                      ],
                      [
                        46,
                        20,
                        8,
                        70
                      ]
                    ],
                    "correct": 377,
                    "counts": [
                      244,
                      155,
                      91,
                      86
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 19.270833333333332,
                      "feet_tongue_direct": 86.45833333333333,
                      "group_accuracy": 73.09027777777777,
                      "group_errors": 155,
                      "hand_pred_pct": 69.27083333333333,
                      "nll_group": 0.5710096473747848,
                      "nll_within": 0.3519373056636032,
                      "true_hand_direct": 85.41666666666667,
                      "within_blocked": 118,
                      "within_correct": 495
                    },
                    "macro_f1_pct": 65.08497836980914,
                    "minimum_count_errors": 111,
                    "nll": 0.9229469530383879,
                    "pairwise_auc": {
                      "0-1": 0.9417920524691358,
                      "0-2": 0.8733603395061729,
                      "0-3": 0.9192708333333334,
                      "1-2": 0.8954957561728395,
                      "1-3": 0.8990644290123457,
                      "2-3": 0.9360050154320988
                    },
                    "recall_pct": {
                      "0": 86.80555555555556,
                      "1": 75.69444444444444,
                      "2": 50.69444444444444,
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
                "seed3-outer7": {
                  "M4": {
                    "brier": 0.3780102832557186,
                    "confusion": [
                      [
                        106,
                        8,
                        11,
                        19
                      ],
                      [
                        2,
                        124,
                        5,
                        13
                      ],
                      [
                        9,
                        38,
                        70,
                        27
                      ],
                      [
                        2,
                        11,
                        10,
                        121
                      ]
                    ],
                    "correct": 421,
                    "counts": [
                      119,
                      181,
                      96,
                      180
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.0833333333333335,
                      "feet_tongue_direct": 82.98611111111111,
                      "group_accuracy": 81.25,
                      "group_errors": 108,
                      "hand_pred_pct": 52.083333333333336,
                      "nll_group": 0.4086825483700113,
                      "nll_within": 0.2982556991093672,
                      "true_hand_direct": 91.66666666666667,
                      "within_blocked": 82,
                      "within_correct": 503
                    },
                    "macro_f1_pct": 72.4851871711821,
                    "minimum_count_errors": 73,
                    "nll": 0.7069382474793785,
                    "pairwise_auc": {
                      "0-1": 0.9792631172839507,
                      "0-2": 0.9291570216049383,
                      "0-3": 0.9749228395061729,
                      "1-2": 0.9426601080246914,
                      "1-3": 0.9594907407407407,
                      "2-3": 0.9320023148148148
                    },
                    "recall_pct": {
                      "0": 73.61111111111111,
                      "1": 86.11111111111111,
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
                  "P": {
                    "brier": 0.38566997276913156,
                    "confusion": [
                      [
                        102,
                        13,
                        6,
                        23
                      ],
                      [
                        3,
                        122,
                        2,
                        17
                      ],
                      [
                        10,
                        52,
                        61,
                        21
                      ],
                      [
                        2,
                        14,
                        5,
                        123
                      ]
                    ],
                    "correct": 408,
                    "counts": [
                      117,
                      201,
                      74,
                      184
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.208333333333333,
                      "feet_tongue_direct": 82.98611111111111,
                      "group_accuracy": 78.125,
                      "group_errors": 126,
                      "hand_pred_pct": 55.208333333333336,
                      "nll_group": 0.43216293985840365,
                      "nll_within": 0.28700634989538515,
                      "true_hand_direct": 89.93055555555556,
                      "within_blocked": 90,
                      "within_correct": 498
                    },
                    "macro_f1_pct": 69.96221499342073,
                    "minimum_count_errors": 97,
                    "nll": 0.7191692897537888,
                    "pairwise_auc": {
                      "0-1": 0.9797453703703703,
                      "0-2": 0.9319058641975309,
                      "0-3": 0.9675443672839507,
                      "1-2": 0.9510513117283951,
                      "1-3": 0.9588155864197531,
                      "2-3": 0.9555844907407407
                    },
                    "recall_pct": {
                      "0": 70.83333333333333,
                      "1": 84.72222222222223,
                      "2": 42.361111111111114,
                      "3": 85.41666666666667
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Q": {
                    "brier": 0.3960541597019814,
                    "confusion": [
                      [
                        98,
                        10,
                        9,
                        27
                      ],
                      [
                        1,
                        124,
                        2,
                        17
                      ],
                      [
                        9,
                        47,
                        57,
                        31
                      ],
                      [
                        0,
                        12,
                        5,
                        127
                      ]
                    ],
                    "correct": 406,
                    "counts": [
                      108,
                      193,
                      73,
                      202
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.2569444444444446,
                      "feet_tongue_direct": 81.59722222222223,
                      "group_accuracy": 78.64583333333333,
                      "group_errors": 123,
                      "hand_pred_pct": 52.25694444444444,
                      "nll_group": 0.4401065355667989,
                      "nll_within": 0.301573320325617,
                      "true_hand_direct": 92.01388888888889,
                      "within_blocked": 94,
                      "within_correct": 500
                    },
                    "macro_f1_pct": 69.32831226626884,
                    "minimum_count_errors": 107,
                    "nll": 0.7416798558924159,
                    "pairwise_auc": {
                      "0-1": 0.9824942129629629,
                      "0-2": 0.9349922839506173,
                      "0-3": 0.9743923611111112,
                      "1-2": 0.9395736882716049,
                      "1-3": 0.9622878086419753,
                      "2-3": 0.9527874228395061
                    },
                    "recall_pct": {
                      "0": 68.05555555555556,
                      "1": 86.11111111111111,
                      "2": 39.583333333333336,
                      "3": 88.19444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "X": {
                    "brier": 0.4260369211060422,
                    "confusion": [
                      [
                        87,
                        12,
                        13,
                        32
                      ],
                      [
                        1,
                        125,
                        1,
                        17
                      ],
                      [
                        6,
                        46,
                        55,
                        37
                      ],
                      [
                        0,
                        9,
                        5,
                        130
                      ]
                    ],
                    "correct": 397,
                    "counts": [
                      94,
                      192,
                      74,
                      216
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.3472222222222222,
                      "feet_tongue_direct": 78.47222222222223,
                      "group_accuracy": 78.47222222222223,
                      "group_errors": 124,
                      "hand_pred_pct": 49.65277777777778,
                      "nll_group": 0.4572121220842978,
                      "nll_within": 0.3489930043060733,
                      "true_hand_direct": 89.58333333333333,
                      "within_blocked": 87,
                      "within_correct": 484
                    },
                    "macro_f1_pct": 67.54873585519834,
                    "minimum_count_errors": 120,
                    "nll": 0.8062051263903711,
                    "pairwise_auc": {
                      "0-1": 0.9795042438271605,
                      "0-2": 0.9117476851851852,
                      "0-3": 0.9711130401234568,
                      "1-2": 0.9368248456790124,
                      "1-3": 0.9623360339506173,
                      "2-3": 0.9418402777777778
                    },
                    "recall_pct": {
                      "0": 60.416666666666664,
                      "1": 86.80555555555556,
                      "2": 38.19444444444444,
                      "3": 90.27777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed3-outer8": {
                  "M4": {
                    "brier": 0.5418205748017392,
                    "confusion": [
                      [
                        90,
                        43,
                        10,
                        1
                      ],
                      [
                        2,
                        81,
                        43,
                        18
                      ],
                      [
                        10,
                        23,
                        79,
                        32
                      ],
                      [
                        4,
                        1,
                        24,
                        115
                      ]
                    ],
                    "correct": 365,
                    "counts": [
                      106,
                      148,
                      156,
                      166
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.902777777777778,
                      "feet_tongue_direct": 77.08333333333333,
                      "group_accuracy": 80.90277777777777,
                      "group_errors": 110,
                      "hand_pred_pct": 44.09722222222222,
                      "nll_group": 0.6931873105216579,
                      "nll_within": 0.563724993893278,
                      "true_hand_direct": 77.77777777777777,
                      "within_blocked": 81,
                      "within_correct": 446
                    },
                    "macro_f1_pct": 63.58491677713949,
                    "minimum_count_errors": 38,
                    "nll": 1.256912304414936,
                    "pairwise_auc": {
                      "0-1": 0.9047550154320988,
                      "0-2": 0.9592978395061729,
                      "0-3": 0.9962384259259259,
                      "1-2": 0.7935474537037037,
                      "1-3": 0.9470486111111112,
                      "2-3": 0.871045524691358
                    },
                    "recall_pct": {
                      "0": 62.5,
                      "1": 56.25,
                      "2": 54.861111111111114,
                      "3": 79.86111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.46619837242767737,
                    "confusion": [
                      [
                        93,
                        47,
                        3,
                        1
                      ],
                      [
                        4,
                        91,
                        33,
                        16
                      ],
                      [
                        11,
                        23,
                        93,
                        17
                      ],
                      [
                        3,
                        1,
                        17,
                        123
                      ]
                    ],
                    "correct": 400,
                    "counts": [
                      111,
                      162,
                      146,
                      157
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.6041666666666665,
                      "feet_tongue_direct": 86.80555555555556,
                      "group_accuracy": 84.20138888888889,
                      "group_errors": 91,
                      "hand_pred_pct": 47.395833333333336,
                      "nll_group": 0.554539879302956,
                      "nll_within": 0.4823112800328557,
                      "true_hand_direct": 77.43055555555556,
                      "within_blocked": 73,
                      "within_correct": 473
                    },
                    "macro_f1_pct": 69.57095160972702,
                    "minimum_count_errors": 33,
                    "nll": 1.0368511593358118,
                    "pairwise_auc": {
                      "0-1": 0.9132426697530864,
                      "0-2": 0.9746817129629629,
                      "0-3": 0.9963831018518519,
                      "1-2": 0.8429783950617284,
                      "1-3": 0.9487364969135802,
                      "2-3": 0.9293499228395061
                    },
                    "recall_pct": {
                      "0": 64.58333333333333,
                      "1": 63.19444444444444,
                      "2": 64.58333333333333,
                      "3": 85.41666666666667
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Q": {
                    "brier": 0.5343943718692892,
                    "confusion": [
                      [
                        86,
                        50,
                        7,
                        1
                      ],
                      [
                        2,
                        85,
                        49,
                        8
                      ],
                      [
                        6,
                        23,
                        102,
                        13
                      ],
                      [
                        4,
                        3,
                        34,
                        103
                      ]
                    ],
                    "correct": 376,
                    "counts": [
                      98,
                      161,
                      192,
                      125
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.034722222222222,
                      "feet_tongue_direct": 81.94444444444444,
                      "group_accuracy": 82.46527777777777,
                      "group_errors": 101,
                      "hand_pred_pct": 44.96527777777778,
                      "nll_group": 0.624422189535176,
                      "nll_within": 0.5675544068626667,
                      "true_hand_direct": 77.43055555555556,
                      "within_blocked": 83,
                      "within_correct": 459
                    },
                    "macro_f1_pct": 66.02657411204135,
                    "minimum_count_errors": 65,
                    "nll": 1.1919765963978426,
                    "pairwise_auc": {
                      "0-1": 0.9265046296296297,
                      "0-2": 0.9692322530864198,
                      "0-3": 0.9950327932098766,
                      "1-2": 0.8231095679012346,
                      "1-3": 0.9464216820987654,
                      "2-3": 0.8996913580246914
                    },
                    "recall_pct": {
                      "0": 59.72222222222222,
                      "1": 59.02777777777778,
                      "2": 70.83333333333333,
                      "3": 71.52777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "X": {
                    "brier": 0.5238252027217828,
                    "confusion": [
                      [
                        105,
                        34,
                        4,
                        1
                      ],
                      [
                        2,
                        86,
                        39,
                        17
                      ],
                      [
                        12,
                        27,
                        73,
                        32
                      ],
                      [
                        6,
                        1,
                        27,
                        110
                      ]
                    ],
                    "correct": 374,
                    "counts": [
                      125,
                      148,
                      143,
                      160
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.6041666666666665,
                      "feet_tongue_direct": 77.77777777777777,
                      "group_accuracy": 81.42361111111111,
                      "group_errors": 107,
                      "hand_pred_pct": 47.395833333333336,
                      "nll_group": 0.6363623389133399,
                      "nll_within": 0.5423760590449846,
                      "true_hand_direct": 81.25,
                      "within_blocked": 84,
                      "within_correct": 458
                    },
                    "macro_f1_pct": 65.05263131979669,
                    "minimum_count_errors": 20,
                    "nll": 1.1787383979583244,
                    "pairwise_auc": {
                      "0-1": 0.9116512345679012,
                      "0-2": 0.970679012345679,
                      "0-3": 0.9958043981481481,
                      "1-2": 0.8139949845679012,
                      "1-3": 0.9445408950617284,
                      "2-3": 0.8624131944444444
                    },
                    "recall_pct": {
                      "0": 72.91666666666667,
                      "1": 59.72222222222222,
                      "2": 50.69444444444444,
                      "3": 76.38888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed5-outer0": {
                  "M4": {
                    "brier": 0.49228521261523284,
                    "confusion": [
                      [
                        102,
                        17,
                        12,
                        13
                      ],
                      [
                        47,
                        82,
                        10,
                        5
                      ],
                      [
                        8,
                        8,
                        102,
                        26
                      ],
                      [
                        12,
                        3,
                        46,
                        83
                      ]
                    ],
                    "correct": 369,
                    "counts": [
                      169,
                      110,
                      170,
                      127
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.5625,
                      "feet_tongue_direct": 72.56944444444444,
                      "group_accuracy": 87.67361111111111,
                      "group_errors": 71,
                      "hand_pred_pct": 48.4375,
                      "nll_group": 0.30755585461065327,
                      "nll_within": 0.5832606678316472,
                      "true_hand_direct": 72.22222222222223,
                      "within_blocked": 48,
                      "within_correct": 417
                    },
                    "macro_f1_pct": 63.991353349016514,
                    "minimum_count_errors": 51,
                    "nll": 0.8908165224423004,
                    "pairwise_auc": {
                      "0-1": 0.824266975308642,
                      "0-2": 0.9605034722222222,
                      "0-3": 0.9332079475308642,
                      "1-2": 0.9632040895061729,
                      "1-3": 0.9675925925925926,
                      "2-3": 0.7882426697530864
                    },
                    "recall_pct": {
                      "0": 70.83333333333333,
                      "1": 56.94444444444444,
                      "2": 70.83333333333333,
                      "3": 57.638888888888886
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.46353644973251673,
                    "confusion": [
                      [
                        119,
                        10,
                        14,
                        1
                      ],
                      [
                        41,
                        96,
                        4,
                        3
                      ],
                      [
                        11,
                        5,
                        105,
                        23
                      ],
                      [
                        18,
                        2,
                        46,
                        78
                      ]
                    ],
                    "correct": 398,
                    "counts": [
                      189,
                      113,
                      169,
                      105
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.4305555555555554,
                      "feet_tongue_direct": 71.875,
                      "group_accuracy": 89.93055555555556,
                      "group_errors": 58,
                      "hand_pred_pct": 52.43055555555556,
                      "nll_group": 0.33626343899763333,
                      "nll_within": 0.5030156964194132,
                      "true_hand_direct": 80.55555555555556,
                      "within_blocked": 41,
                      "within_correct": 439
                    },
                    "macro_f1_pct": 68.98072421113106,
                    "minimum_count_errors": 70,
                    "nll": 0.8392791354170465,
                    "pairwise_auc": {
                      "0-1": 0.9001253858024691,
                      "0-2": 0.9659047067901234,
                      "0-3": 0.9387538580246914,
                      "1-2": 0.9723668981481481,
                      "1-3": 0.9767071759259259,
                      "2-3": 0.814429012345679
                    },
                    "recall_pct": {
                      "0": 82.63888888888889,
                      "1": 66.66666666666667,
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
                  "Q": {
                    "brier": 0.4662561974454904,
                    "confusion": [
                      [
                        98,
                        22,
                        14,
                        10
                      ],
                      [
                        32,
                        102,
                        5,
                        5
                      ],
                      [
                        12,
                        7,
                        97,
                        28
                      ],
                      [
                        14,
                        1,
                        42,
                        87
                      ]
                    ],
                    "correct": 384,
                    "counts": [
                      156,
                      132,
                      158,
                      130
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.0,
                      "feet_tongue_direct": 71.52777777777777,
                      "group_accuracy": 88.19444444444444,
                      "group_errors": 68,
                      "hand_pred_pct": 50.0,
                      "nll_group": 0.3221657729456995,
                      "nll_within": 0.514775409413859,
                      "true_hand_direct": 77.77777777777777,
                      "within_blocked": 46,
                      "within_correct": 430
                    },
                    "macro_f1_pct": 66.74710926066429,
                    "minimum_count_errors": 26,
                    "nll": 0.8369411823595585,
                    "pairwise_auc": {
                      "0-1": 0.8708526234567902,
                      "0-2": 0.9534143518518519,
                      "0-3": 0.9252025462962963,
                      "1-2": 0.9736689814814815,
                      "1-3": 0.9833622685185185,
                      "2-3": 0.7974054783950617
                    },
                    "recall_pct": {
                      "0": 68.05555555555556,
                      "1": 70.83333333333333,
                      "2": 67.36111111111111,
                      "3": 60.416666666666664
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "X": {
                    "brier": 0.47739919657067365,
                    "confusion": [
                      [
                        108,
                        14,
                        16,
                        6
                      ],
                      [
                        43,
                        86,
                        12,
                        3
                      ],
                      [
                        9,
                        5,
                        105,
                        25
                      ],
                      [
                        14,
                        0,
                        55,
                        75
                      ]
                    ],
                    "correct": 374,
                    "counts": [
                      174,
                      105,
                      188,
                      109
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.5625,
                      "feet_tongue_direct": 68.75,
                      "group_accuracy": 88.71527777777777,
                      "group_errors": 65,
                      "hand_pred_pct": 48.4375,
                      "nll_group": 0.30053635054993183,
                      "nll_within": 0.5628864794161691,
                      "true_hand_direct": 77.08333333333333,
                      "within_blocked": 46,
                      "within_correct": 420
                    },
                    "macro_f1_pct": 64.88559578009256,
                    "minimum_count_errors": 74,
                    "nll": 0.8634228299661009,
                    "pairwise_auc": {
                      "0-1": 0.8796296296296297,
                      "0-2": 0.9671585648148148,
                      "0-3": 0.9402006172839507,
                      "1-2": 0.9760320216049383,
                      "1-3": 0.9787326388888888,
                      "2-3": 0.7854938271604939
                    },
                    "recall_pct": {
                      "0": 75.0,
                      "1": 59.72222222222222,
                      "2": 72.91666666666667,
                      "3": 52.083333333333336
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed5-outer1": {
                  "M4": {
                    "brier": 0.6586256248114797,
                    "confusion": [
                      [
                        36,
                        20,
                        60,
                        28
                      ],
                      [
                        12,
                        47,
                        54,
                        31
                      ],
                      [
                        8,
                        11,
                        108,
                        17
                      ],
                      [
                        7,
                        31,
                        32,
                        74
                      ]
                    ],
                    "correct": 265,
                    "counts": [
                      63,
                      109,
                      254,
                      150
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 20.13888888888889,
                      "feet_tongue_direct": 75.34722222222223,
                      "group_accuracy": 60.06944444444444,
                      "group_errors": 230,
                      "hand_pred_pct": 29.86111111111111,
                      "nll_group": 0.696260502836108,
                      "nll_within": 0.5467297947496503,
                      "true_hand_direct": 69.44444444444444,
                      "within_blocked": 152,
                      "within_correct": 417
                    },
                    "macro_f1_pct": 44.1370629329055,
                    "minimum_count_errors": 116,
                    "nll": 1.2429902975857583,
                    "pairwise_auc": {
                      "0-1": 0.7556423611111112,
                      "0-2": 0.7729552469135802,
                      "0-3": 0.7780189043209876,
                      "1-2": 0.7900752314814815,
                      "1-3": 0.7396797839506173,
                      "2-3": 0.8540219907407407
                    },
                    "recall_pct": {
                      "0": 25.0,
                      "1": 32.638888888888886,
                      "2": 75.0,
                      "3": 51.388888888888886
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.6901043902766568,
                    "confusion": [
                      [
                        30,
                        26,
                        53,
                        35
                      ],
                      [
                        7,
                        50,
                        39,
                        48
                      ],
                      [
                        3,
                        16,
                        88,
                        37
                      ],
                      [
                        15,
                        31,
                        11,
                        87
                      ]
                    ],
                    "correct": 255,
                    "counts": [
                      55,
                      123,
                      191,
                      207
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 19.09722222222222,
                      "feet_tongue_direct": 74.65277777777777,
                      "group_accuracy": 58.333333333333336,
                      "group_errors": 240,
                      "hand_pred_pct": 30.90277777777778,
                      "nll_group": 0.7171549596480524,
                      "nll_within": 0.5775581034471489,
                      "true_hand_direct": 65.27777777777777,
                      "within_blocked": 148,
                      "within_correct": 403
                    },
                    "macro_f1_pct": 42.428475073732216,
                    "minimum_count_errors": 110,
                    "nll": 1.2947130630952013,
                    "pairwise_auc": {
                      "0-1": 0.7275270061728395,
                      "0-2": 0.7025462962962963,
                      "0-3": 0.6868730709876543,
                      "1-2": 0.7611400462962963,
                      "1-3": 0.7131558641975309,
                      "2-3": 0.8200713734567902
                    },
                    "recall_pct": {
                      "0": 20.833333333333332,
                      "1": 34.72222222222222,
                      "2": 61.111111111111114,
                      "3": 60.416666666666664
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Q": {
                    "brier": 0.681212629715389,
                    "confusion": [
                      [
                        30,
                        18,
                        55,
                        41
                      ],
                      [
                        9,
                        44,
                        39,
                        52
                      ],
                      [
                        7,
                        15,
                        87,
                        35
                      ],
                      [
                        8,
                        24,
                        15,
                        97
                      ]
                    ],
                    "correct": 258,
                    "counts": [
                      54,
                      101,
                      196,
                      225
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 23.09027777777778,
                      "feet_tongue_direct": 74.65277777777777,
                      "group_accuracy": 58.15972222222222,
                      "group_errors": 241,
                      "hand_pred_pct": 26.90972222222222,
                      "nll_group": 0.7201277890307455,
                      "nll_within": 0.5618125203292974,
                      "true_hand_direct": 68.05555555555556,
                      "within_blocked": 153,
                      "within_correct": 411
                    },
                    "macro_f1_pct": 42.49309849586545,
                    "minimum_count_errors": 133,
                    "nll": 1.281940309360043,
                    "pairwise_auc": {
                      "0-1": 0.7553530092592593,
                      "0-2": 0.7170138888888888,
                      "0-3": 0.7463348765432098,
                      "1-2": 0.7714120370370371,
                      "1-3": 0.7288773148148148,
                      "2-3": 0.828125
                    },
                    "recall_pct": {
                      "0": 20.833333333333332,
                      "1": 30.555555555555557,
                      "2": 60.416666666666664,
                      "3": 67.36111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "X": {
                    "brier": 0.6406281275913243,
                    "confusion": [
                      [
                        54,
                        27,
                        35,
                        28
                      ],
                      [
                        17,
                        64,
                        29,
                        34
                      ],
                      [
                        13,
                        24,
                        79,
                        28
                      ],
                      [
                        22,
                        26,
                        9,
                        87
                      ]
                    ],
                    "correct": 284,
                    "counts": [
                      106,
                      141,
                      152,
                      177
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 7.118055555555555,
                      "feet_tongue_direct": 78.125,
                      "group_accuracy": 63.36805555555556,
                      "group_errors": 211,
                      "hand_pred_pct": 42.88194444444444,
                      "nll_group": 0.6609303491563401,
                      "nll_within": 0.5341652982023807,
                      "true_hand_direct": 69.44444444444444,
                      "within_blocked": 141,
                      "within_correct": 425
                    },
                    "macro_f1_pct": 48.92406663919206,
                    "minimum_count_errors": 41,
                    "nll": 1.1950956473587206,
                    "pairwise_auc": {
                      "0-1": 0.7699170524691358,
                      "0-2": 0.7482156635802469,
                      "0-3": 0.7501446759259259,
                      "1-2": 0.7730034722222222,
                      "1-3": 0.7719907407407407,
                      "2-3": 0.8521412037037037
                    },
                    "recall_pct": {
                      "0": 37.5,
                      "1": 44.44444444444444,
                      "2": 54.861111111111114,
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
                "seed5-outer2": {
                  "M4": {
                    "brier": 0.32595754003741384,
                    "confusion": [
                      [
                        120,
                        6,
                        7,
                        11
                      ],
                      [
                        30,
                        95,
                        14,
                        5
                      ],
                      [
                        13,
                        6,
                        111,
                        14
                      ],
                      [
                        4,
                        4,
                        8,
                        128
                      ]
                    ],
                    "correct": 454,
                    "counts": [
                      167,
                      111,
                      140,
                      158
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.7361111111111112,
                      "feet_tongue_direct": 89.93055555555556,
                      "group_accuracy": 88.88888888888889,
                      "group_errors": 64,
                      "hand_pred_pct": 48.263888888888886,
                      "nll_group": 0.32576738789826076,
                      "nll_within": 0.29125070566213446,
                      "true_hand_direct": 83.68055555555556,
                      "within_blocked": 46,
                      "within_correct": 500
                    },
                    "macro_f1_pct": 78.65436198325908,
                    "minimum_count_errors": 37,
                    "nll": 0.6170180935603953,
                    "pairwise_auc": {
                      "0-1": 0.9371624228395061,
                      "0-2": 0.9730902777777778,
                      "0-3": 0.9718846450617284,
                      "1-2": 0.9701003086419753,
                      "1-3": 0.9795524691358025,
                      "2-3": 0.9695216049382716
                    },
                    "recall_pct": {
                      "0": 83.33333333333333,
                      "1": 65.97222222222223,
                      "2": 77.08333333333333,
                      "3": 88.88888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.3102247472221562,
                    "confusion": [
                      [
                        123,
                        5,
                        12,
                        4
                      ],
                      [
                        19,
                        103,
                        14,
                        8
                      ],
                      [
                        10,
                        3,
                        123,
                        8
                      ],
                      [
                        7,
                        0,
                        16,
                        121
                      ]
                    ],
                    "correct": 470,
                    "counts": [
                      159,
                      111,
                      165,
                      141
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.125,
                      "feet_tongue_direct": 90.27777777777777,
                      "group_accuracy": 89.93055555555556,
                      "group_errors": 58,
                      "hand_pred_pct": 46.875,
                      "nll_group": 0.3153701750352528,
                      "nll_within": 0.2777078938042594,
                      "true_hand_direct": 89.58333333333333,
                      "within_blocked": 48,
                      "within_correct": 518
                    },
                    "macro_f1_pct": 81.62409093114067,
                    "minimum_count_errors": 36,
                    "nll": 0.5930780688395122,
                    "pairwise_auc": {
                      "0-1": 0.9756462191358025,
                      "0-2": 0.9721739969135802,
                      "0-3": 0.9742959104938271,
                      "1-2": 0.9872685185185185,
                      "1-3": 0.9857735339506173,
                      "2-3": 0.9690393518518519
                    },
                    "recall_pct": {
                      "0": 85.41666666666667,
                      "1": 71.52777777777777,
                      "2": 85.41666666666667,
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
                    "brier": 0.31657472074424686,
                    "confusion": [
                      [
                        117,
                        5,
                        16,
                        6
                      ],
                      [
                        27,
                        95,
                        16,
                        6
                      ],
                      [
                        11,
                        2,
                        125,
                        6
                      ],
                      [
                        6,
                        4,
                        14,
                        120
                      ]
                    ],
                    "correct": 457,
                    "counts": [
                      161,
                      106,
                      171,
                      138
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.6458333333333335,
                      "feet_tongue_direct": 91.66666666666667,
                      "group_accuracy": 88.36805555555556,
                      "group_errors": 67,
                      "hand_pred_pct": 46.354166666666664,
                      "nll_group": 0.3091434127847741,
                      "nll_within": 0.2902945314207912,
                      "true_hand_direct": 85.06944444444444,
                      "within_blocked": 52,
                      "within_correct": 509
                    },
                    "macro_f1_pct": 79.29819345480314,
                    "minimum_count_errors": 44,
                    "nll": 0.5994379442055652,
                    "pairwise_auc": {
                      "0-1": 0.9505208333333334,
                      "0-2": 0.9651331018518519,
                      "0-3": 0.9761284722222222,
                      "1-2": 0.9899209104938271,
                      "1-3": 0.9839409722222222,
                      "2-3": 0.9719810956790124
                    },
                    "recall_pct": {
                      "0": 81.25,
                      "1": 65.97222222222223,
                      "2": 86.80555555555556,
                      "3": 83.33333333333333
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "X": {
                    "brier": 0.32662861557036116,
                    "confusion": [
                      [
                        98,
                        6,
                        27,
                        13
                      ],
                      [
                        19,
                        97,
                        21,
                        7
                      ],
                      [
                        5,
                        2,
                        131,
                        6
                      ],
                      [
                        6,
                        2,
                        15,
                        121
                      ]
                    ],
                    "correct": 447,
                    "counts": [
                      128,
                      107,
                      194,
                      147
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 9.20138888888889,
                      "feet_tongue_direct": 90.97222222222223,
                      "group_accuracy": 85.59027777777777,
                      "group_errors": 83,
                      "hand_pred_pct": 40.798611111111114,
                      "nll_group": 0.3362648434340364,
                      "nll_within": 0.27357848748322167,
                      "true_hand_direct": 86.80555555555556,
                      "within_blocked": 65,
                      "within_correct": 512
                    },
                    "macro_f1_pct": 77.50649127742447,
                    "minimum_count_errors": 53,
                    "nll": 0.6098433309172581,
                    "pairwise_auc": {
                      "0-1": 0.9595871913580247,
                      "0-2": 0.9720775462962963,
                      "0-3": 0.9786844135802469,
                      "1-2": 0.9874614197530864,
                      "1-3": 0.9845679012345679,
                      "2-3": 0.9748263888888888
                    },
                    "recall_pct": {
                      "0": 68.05555555555556,
                      "1": 67.36111111111111,
                      "2": 90.97222222222223,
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
                "seed5-outer3": {
                  "M4": {
                    "brier": 0.5979145180534332,
                    "confusion": [
                      [
                        55,
                        37,
                        49,
                        3
                      ],
                      [
                        14,
                        94,
                        33,
                        3
                      ],
                      [
                        11,
                        26,
                        97,
                        10
                      ],
                      [
                        8,
                        42,
                        39,
                        55
                      ]
                    ],
                    "correct": 301,
                    "counts": [
                      88,
                      199,
                      218,
                      71
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.1736111111111111,
                      "feet_tongue_direct": 73.26388888888889,
                      "group_accuracy": 69.61805555555556,
                      "group_errors": 175,
                      "hand_pred_pct": 49.826388888888886,
                      "nll_group": 0.5533981379806687,
                      "nll_within": 0.5305897545614339,
                      "true_hand_direct": 71.875,
                      "within_blocked": 117,
                      "within_correct": 418
                    },
                    "macro_f1_pct": 51.744559912234834,
                    "minimum_count_errors": 129,
                    "nll": 1.0839878925421023,
                    "pairwise_auc": {
                      "0-1": 0.8260513117283951,
                      "0-2": 0.8061342592592593,
                      "0-3": 0.9285300925925926,
                      "1-2": 0.8451967592592593,
                      "1-3": 0.8811728395061729,
                      "2-3": 0.8600983796296297
                    },
                    "recall_pct": {
                      "0": 38.19444444444444,
                      "1": 65.27777777777777,
                      "2": 67.36111111111111,
                      "3": 38.19444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.6108057238354987,
                    "confusion": [
                      [
                        29,
                        33,
                        68,
                        14
                      ],
                      [
                        4,
                        106,
                        31,
                        3
                      ],
                      [
                        9,
                        26,
                        95,
                        14
                      ],
                      [
                        2,
                        26,
                        39,
                        77
                      ]
                    ],
                    "correct": 307,
                    "counts": [
                      44,
                      191,
                      233,
                      108
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 9.20138888888889,
                      "feet_tongue_direct": 76.73611111111111,
                      "group_accuracy": 68.92361111111111,
                      "group_errors": 179,
                      "hand_pred_pct": 40.798611111111114,
                      "nll_group": 0.5856481926221546,
                      "nll_within": 0.5307200341568925,
                      "true_hand_direct": 69.79166666666667,
                      "within_blocked": 115,
                      "within_correct": 422
                    },
                    "macro_f1_pct": 51.41090875363387,
                    "minimum_count_errors": 136,
                    "nll": 1.1163682267790471,
                    "pairwise_auc": {
                      "0-1": 0.84765625,
                      "0-2": 0.7714120370370371,
                      "0-3": 0.9254918981481481,
                      "1-2": 0.8334780092592593,
                      "1-3": 0.9071180555555556,
                      "2-3": 0.8682002314814815
                    },
                    "recall_pct": {
                      "0": 20.13888888888889,
                      "1": 73.61111111111111,
                      "2": 65.97222222222223,
                      "3": 53.47222222222222
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Q": {
                    "brier": 0.5755637119506593,
                    "confusion": [
                      [
                        52,
                        40,
                        39,
                        13
                      ],
                      [
                        6,
                        101,
                        29,
                        8
                      ],
                      [
                        14,
                        35,
                        81,
                        14
                      ],
                      [
                        2,
                        31,
                        29,
                        82
                      ]
                    ],
                    "correct": 316,
                    "counts": [
                      74,
                      207,
                      178,
                      117
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.2152777777777777,
                      "feet_tongue_direct": 78.47222222222223,
                      "group_accuracy": 70.3125,
                      "group_errors": 171,
                      "hand_pred_pct": 48.78472222222222,
                      "nll_group": 0.5490891214813884,
                      "nll_within": 0.4969245496877369,
                      "true_hand_direct": 72.22222222222223,
                      "within_blocked": 118,
                      "within_correct": 434
                    },
                    "macro_f1_pct": 54.600521904140734,
                    "minimum_count_errors": 97,
                    "nll": 1.0460136711691252,
                    "pairwise_auc": {
                      "0-1": 0.8556134259259259,
                      "0-2": 0.7957658179012346,
                      "0-3": 0.9279996141975309,
                      "1-2": 0.8259066358024691,
                      "1-3": 0.9053819444444444,
                      "2-3": 0.8727816358024691
                    },
                    "recall_pct": {
                      "0": 36.111111111111114,
                      "1": 70.13888888888889,
                      "2": 56.25,
                      "3": 56.94444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "X": {
                    "brier": 0.6124867168289789,
                    "confusion": [
                      [
                        40,
                        58,
                        42,
                        4
                      ],
                      [
                        4,
                        118,
                        16,
                        6
                      ],
                      [
                        11,
                        51,
                        68,
                        14
                      ],
                      [
                        5,
                        62,
                        20,
                        57
                      ]
                    ],
                    "correct": 283,
                    "counts": [
                      60,
                      289,
                      146,
                      81
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 10.590277777777779,
                      "feet_tongue_direct": 74.65277777777777,
                      "group_accuracy": 65.79861111111111,
                      "group_errors": 197,
                      "hand_pred_pct": 60.59027777777778,
                      "nll_group": 0.5697938294370452,
                      "nll_within": 0.5459452971378366,
                      "true_hand_direct": 66.66666666666667,
                      "within_blocked": 124,
                      "within_correct": 407
                    },
                    "macro_f1_pct": 47.82059221713691,
                    "minimum_count_errors": 147,
                    "nll": 1.1157391265748817,
                    "pairwise_auc": {
                      "0-1": 0.8445216049382716,
                      "0-2": 0.7648533950617284,
                      "0-3": 0.9151234567901234,
                      "1-2": 0.8343942901234568,
                      "1-3": 0.8992091049382716,
                      "2-3": 0.8454861111111112
                    },
                    "recall_pct": {
                      "0": 27.77777777777778,
                      "1": 81.94444444444444,
                      "2": 47.22222222222222,
                      "3": 39.583333333333336
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed5-outer4": {
                  "M4": {
                    "brier": 0.6738301135231262,
                    "confusion": [
                      [
                        137,
                        6,
                        0,
                        1
                      ],
                      [
                        31,
                        112,
                        0,
                        1
                      ],
                      [
                        76,
                        50,
                        17,
                        1
                      ],
                      [
                        86,
                        52,
                        0,
                        6
                      ]
                    ],
                    "correct": 272,
                    "counts": [
                      330,
                      220,
                      17,
                      9
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 45.486111111111114,
                      "feet_tongue_direct": 78.81944444444444,
                      "group_accuracy": 53.81944444444444,
                      "group_errors": 266,
                      "hand_pred_pct": 95.48611111111111,
                      "nll_group": 0.9082777654112315,
                      "nll_within": 0.4088396954651856,
                      "true_hand_direct": 86.80555555555556,
                      "within_blocked": 205,
                      "within_correct": 477
                    },
                    "macro_f1_pct": 37.07637959717988,
                    "minimum_count_errors": 262,
                    "nll": 1.317117460876417,
                    "pairwise_auc": {
                      "0-1": 0.9455536265432098,
                      "0-2": 0.9395254629629629,
                      "0-3": 0.8256655092592593,
                      "1-2": 0.900366512345679,
                      "1-3": 0.7799479166666666,
                      "2-3": 0.8825713734567902
                    },
                    "recall_pct": {
                      "0": 95.13888888888889,
                      "1": 77.77777777777777,
                      "2": 11.805555555555555,
                      "3": 4.166666666666667
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.75170799827856,
                    "confusion": [
                      [
                        142,
                        2,
                        0,
                        0
                      ],
                      [
                        70,
                        71,
                        3,
                        0
                      ],
                      [
                        116,
                        16,
                        12,
                        0
                      ],
                      [
                        129,
                        15,
                        0,
                        0
                      ]
                    ],
                    "correct": 225,
                    "counts": [
                      457,
                      104,
                      15,
                      0
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 47.395833333333336,
                      "feet_tongue_direct": 74.65277777777777,
                      "group_accuracy": 51.5625,
                      "group_errors": 279,
                      "hand_pred_pct": 97.39583333333333,
                      "nll_group": 0.947513743154576,
                      "nll_within": 0.4987127561426983,
                      "true_hand_direct": 74.30555555555556,
                      "within_blocked": 204,
                      "within_correct": 429
                    },
                    "macro_f1_pct": 29.901744961481324,
                    "minimum_count_errors": 313,
                    "nll": 1.446226499297274,
                    "pairwise_auc": {
                      "0-1": 0.9457947530864198,
                      "0-2": 0.9308931327160493,
                      "0-3": 0.8127893518518519,
                      "1-2": 0.8733121141975309,
                      "1-3": 0.7931616512345679,
                      "2-3": 0.9090470679012346
                    },
                    "recall_pct": {
                      "0": 98.61111111111111,
                      "1": 49.30555555555556,
                      "2": 8.333333333333334,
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
                    "brier": 0.687034311840858,
                    "confusion": [
                      [
                        138,
                        6,
                        0,
                        0
                      ],
                      [
                        30,
                        114,
                        0,
                        0
                      ],
                      [
                        83,
                        46,
                        15,
                        0
                      ],
                      [
                        95,
                        48,
                        0,
                        1
                      ]
                    ],
                    "correct": 268,
                    "counts": [
                      346,
                      214,
                      15,
                      1
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 47.22222222222222,
                      "feet_tongue_direct": 79.51388888888889,
                      "group_accuracy": 52.77777777777778,
                      "group_errors": 272,
                      "hand_pred_pct": 97.22222222222223,
                      "nll_group": 0.9417201633839937,
                      "nll_within": 0.405618774777314,
                      "true_hand_direct": 87.5,
                      "within_blocked": 213,
                      "within_correct": 481
                    },
                    "macro_f1_pct": 35.0652290808408,
                    "minimum_count_errors": 272,
                    "nll": 1.347338938161308,
                    "pairwise_auc": {
                      "0-1": 0.9512442129629629,
                      "0-2": 0.9470003858024691,
                      "0-3": 0.8348765432098766,
                      "1-2": 0.9033082561728395,
                      "1-3": 0.8191068672839507,
                      "2-3": 0.9079861111111112
                    },
                    "recall_pct": {
                      "0": 95.83333333333333,
                      "1": 79.16666666666667,
                      "2": 10.416666666666666,
                      "3": 0.6944444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "X": {
                    "brier": 0.6768561193531765,
                    "confusion": [
                      [
                        138,
                        5,
                        0,
                        1
                      ],
                      [
                        34,
                        109,
                        0,
                        1
                      ],
                      [
                        91,
                        44,
                        8,
                        1
                      ],
                      [
                        100,
                        39,
                        0,
                        5
                      ]
                    ],
                    "correct": 260,
                    "counts": [
                      363,
                      197,
                      8,
                      8
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 47.22222222222222,
                      "feet_tongue_direct": 82.29166666666667,
                      "group_accuracy": 52.083333333333336,
                      "group_errors": 276,
                      "hand_pred_pct": 97.22222222222223,
                      "nll_group": 0.8937448806736659,
                      "nll_within": 0.4015313571233797,
                      "true_hand_direct": 85.76388888888889,
                      "within_blocked": 224,
                      "within_correct": 484
                    },
                    "macro_f1_pct": 33.8681879371771,
                    "minimum_count_errors": 272,
                    "nll": 1.2952762377970455,
                    "pairwise_auc": {
                      "0-1": 0.9524980709876543,
                      "0-2": 0.9348476080246914,
                      "0-3": 0.834008487654321,
                      "1-2": 0.8862847222222222,
                      "1-3": 0.8435570987654321,
                      "2-3": 0.9120370370370371
                    },
                    "recall_pct": {
                      "0": 95.83333333333333,
                      "1": 75.69444444444444,
                      "2": 5.555555555555555,
                      "3": 3.4722222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed5-outer5": {
                  "M4": {
                    "brier": 0.8322491086612889,
                    "confusion": [
                      [
                        47,
                        11,
                        26,
                        60
                      ],
                      [
                        8,
                        26,
                        44,
                        66
                      ],
                      [
                        4,
                        3,
                        80,
                        57
                      ],
                      [
                        9,
                        3,
                        20,
                        112
                      ]
                    ],
                    "correct": 265,
                    "counts": [
                      68,
                      43,
                      170,
                      295
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 30.729166666666668,
                      "feet_tongue_direct": 70.83333333333333,
                      "group_accuracy": 62.673611111111114,
                      "group_errors": 215,
                      "hand_pred_pct": 19.270833333333332,
                      "nll_group": 1.4930219818012729,
                      "nll_within": 0.7174491312462122,
                      "true_hand_direct": 79.86111111111111,
                      "within_blocked": 169,
                      "within_correct": 434
                    },
                    "macro_f1_pct": 43.531895058218126,
                    "minimum_count_errors": 177,
                    "nll": 2.2104711130474852,
                    "pairwise_auc": {
                      "0-1": 0.8636188271604939,
                      "0-2": 0.8678626543209876,
                      "0-3": 0.8400366512345679,
                      "1-2": 0.7959104938271605,
                      "1-3": 0.7803337191358025,
                      "2-3": 0.8001060956790124
                    },
                    "recall_pct": {
                      "0": 32.638888888888886,
                      "1": 18.055555555555557,
                      "2": 55.55555555555556,
                      "3": 77.77777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.8550899054746217,
                    "confusion": [
                      [
                        20,
                        8,
                        50,
                        66
                      ],
                      [
                        4,
                        23,
                        46,
                        71
                      ],
                      [
                        4,
                        1,
                        94,
                        45
                      ],
                      [
                        3,
                        4,
                        36,
                        101
                      ]
                    ],
                    "correct": 238,
                    "counts": [
                      31,
                      36,
                      226,
                      283
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 38.36805555555556,
                      "feet_tongue_direct": 69.79166666666667,
                      "group_accuracy": 57.46527777777778,
                      "group_errors": 245,
                      "hand_pred_pct": 11.631944444444445,
                      "nll_group": 1.5408560770382296,
                      "nll_within": 0.6215396149715231,
                      "true_hand_direct": 78.125,
                      "within_blocked": 188,
                      "within_correct": 426
                    },
                    "macro_f1_pct": 36.63257519814897,
                    "minimum_count_errors": 221,
                    "nll": 2.1623956920097527,
                    "pairwise_auc": {
                      "0-1": 0.8724922839506173,
                      "0-2": 0.8937114197530864,
                      "0-3": 0.8347318672839507,
                      "1-2": 0.8585551697530864,
                      "1-3": 0.7978877314814815,
                      "2-3": 0.7796103395061729
                    },
                    "recall_pct": {
                      "0": 13.88888888888889,
                      "1": 15.972222222222221,
                      "2": 65.27777777777777,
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
                    "brier": 0.7864257502029779,
                    "confusion": [
                      [
                        41,
                        9,
                        35,
                        59
                      ],
                      [
                        7,
                        29,
                        46,
                        62
                      ],
                      [
                        6,
                        2,
                        100,
                        36
                      ],
                      [
                        13,
                        2,
                        27,
                        102
                      ]
                    ],
                    "correct": 272,
                    "counts": [
                      67,
                      42,
                      208,
                      259
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 31.07638888888889,
                      "feet_tongue_direct": 74.65277777777777,
                      "group_accuracy": 60.9375,
                      "group_errors": 225,
                      "hand_pred_pct": 18.92361111111111,
                      "nll_group": 1.2720608095618138,
                      "nll_within": 0.604949962731615,
                      "true_hand_direct": 81.25,
                      "within_blocked": 177,
                      "within_correct": 449
                    },
                    "macro_f1_pct": 44.37097103833841,
                    "minimum_count_errors": 179,
                    "nll": 1.8770107722934286,
                    "pairwise_auc": {
                      "0-1": 0.8799672067901234,
                      "0-2": 0.8966531635802469,
                      "0-3": 0.835985725308642,
                      "1-2": 0.8452932098765432,
                      "1-3": 0.8172260802469136,
                      "2-3": 0.8071469907407407
                    },
                    "recall_pct": {
                      "0": 28.47222222222222,
                      "1": 20.13888888888889,
                      "2": 69.44444444444444,
                      "3": 70.83333333333333
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "X": {
                    "brier": 0.84383427097215,
                    "confusion": [
                      [
                        31,
                        7,
                        47,
                        59
                      ],
                      [
                        5,
                        19,
                        52,
                        68
                      ],
                      [
                        3,
                        4,
                        95,
                        42
                      ],
                      [
                        7,
                        2,
                        31,
                        104
                      ]
                    ],
                    "correct": 249,
                    "counts": [
                      46,
                      32,
                      225,
                      273
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 36.458333333333336,
                      "feet_tongue_direct": 72.22222222222223,
                      "group_accuracy": 57.986111111111114,
                      "group_errors": 242,
                      "hand_pred_pct": 13.541666666666666,
                      "nll_group": 1.5639309292662702,
                      "nll_within": 0.6092655057476123,
                      "true_hand_direct": 82.63888888888889,
                      "within_blocked": 197,
                      "within_correct": 446
                    },
                    "macro_f1_pct": 38.898274716671985,
                    "minimum_count_errors": 210,
                    "nll": 2.1731964350138826,
                    "pairwise_auc": {
                      "0-1": 0.867139274691358,
                      "0-2": 0.8848379629629629,
                      "0-3": 0.8440393518518519,
                      "1-2": 0.8094618055555556,
                      "1-3": 0.8003954475308642,
                      "2-3": 0.8040605709876543
                    },
                    "recall_pct": {
                      "0": 21.52777777777778,
                      "1": 13.194444444444445,
                      "2": 65.97222222222223,
                      "3": 72.22222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed5-outer6": {
                  "M4": {
                    "brier": 0.4447142510087605,
                    "confusion": [
                      [
                        116,
                        12,
                        12,
                        4
                      ],
                      [
                        11,
                        116,
                        6,
                        11
                      ],
                      [
                        30,
                        23,
                        88,
                        3
                      ],
                      [
                        23,
                        31,
                        10,
                        80
                      ]
                    ],
                    "correct": 400,
                    "counts": [
                      180,
                      182,
                      116,
                      98
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 12.847222222222221,
                      "feet_tongue_direct": 84.72222222222223,
                      "group_accuracy": 75.69444444444444,
                      "group_errors": 140,
                      "hand_pred_pct": 62.84722222222222,
                      "nll_group": 0.503099592942115,
                      "nll_within": 0.33184338483389275,
                      "true_hand_direct": 88.19444444444444,
                      "within_blocked": 98,
                      "within_correct": 498
                    },
                    "macro_f1_pct": 69.14464815375766,
                    "minimum_count_errors": 74,
                    "nll": 0.8349429777760078,
                    "pairwise_auc": {
                      "0-1": 0.9514853395061729,
                      "0-2": 0.9057677469135802,
                      "0-3": 0.923804012345679,
                      "1-2": 0.941454475308642,
                      "1-3": 0.8924093364197531,
                      "2-3": 0.9423225308641975
                    },
                    "recall_pct": {
                      "0": 80.55555555555556,
                      "1": 80.55555555555556,
                      "2": 61.111111111111114,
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
                    "brier": 0.5266034367433741,
                    "confusion": [
                      [
                        122,
                        12,
                        8,
                        2
                      ],
                      [
                        17,
                        119,
                        5,
                        3
                      ],
                      [
                        55,
                        29,
                        57,
                        3
                      ],
                      [
                        43,
                        38,
                        8,
                        55
                      ]
                    ],
                    "correct": 353,
                    "counts": [
                      237,
                      198,
                      78,
                      63
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 25.520833333333332,
                      "feet_tongue_direct": 85.06944444444444,
                      "group_accuracy": 68.22916666666667,
                      "group_errors": 183,
                      "hand_pred_pct": 75.52083333333333,
                      "nll_group": 0.6144669268544879,
                      "nll_within": 0.3622918721172398,
                      "true_hand_direct": 88.19444444444444,
                      "within_blocked": 146,
                      "within_correct": 499
                    },
                    "macro_f1_pct": 59.531021498804705,
                    "minimum_count_errors": 147,
                    "nll": 0.9767587989717276,
                    "pairwise_auc": {
                      "0-1": 0.9613715277777778,
                      "0-2": 0.8551311728395061,
                      "0-3": 0.8978105709876543,
                      "1-2": 0.8905285493827161,
                      "1-3": 0.9093846450617284,
                      "2-3": 0.9206211419753086
                    },
                    "recall_pct": {
                      "0": 84.72222222222223,
                      "1": 82.63888888888889,
                      "2": 39.583333333333336,
                      "3": 38.19444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Q": {
                    "brier": 0.4661712818262003,
                    "confusion": [
                      [
                        120,
                        11,
                        11,
                        2
                      ],
                      [
                        12,
                        120,
                        7,
                        5
                      ],
                      [
                        41,
                        23,
                        76,
                        4
                      ],
                      [
                        30,
                        34,
                        9,
                        71
                      ]
                    ],
                    "correct": 387,
                    "counts": [
                      203,
                      188,
                      103,
                      82
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 17.881944444444443,
                      "feet_tongue_direct": 84.72222222222223,
                      "group_accuracy": 73.4375,
                      "group_errors": 153,
                      "hand_pred_pct": 67.88194444444444,
                      "nll_group": 0.5427021209522429,
                      "nll_within": 0.33351287494793785,
                      "true_hand_direct": 88.54166666666667,
                      "within_blocked": 112,
                      "within_correct": 499
                    },
                    "macro_f1_pct": 66.45593542543256,
                    "minimum_count_errors": 103,
                    "nll": 0.8762149959001808,
                    "pairwise_auc": {
                      "0-1": 0.9525462962962963,
                      "0-2": 0.8868152006172839,
                      "0-3": 0.9214409722222222,
                      "1-2": 0.9215374228395061,
                      "1-3": 0.9025848765432098,
                      "2-3": 0.9422260802469136
                    },
                    "recall_pct": {
                      "0": 83.33333333333333,
                      "1": 83.33333333333333,
                      "2": 52.77777777777778,
                      "3": 49.30555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "X": {
                    "brier": 0.5223177676908553,
                    "confusion": [
                      [
                        122,
                        16,
                        5,
                        1
                      ],
                      [
                        16,
                        122,
                        3,
                        3
                      ],
                      [
                        55,
                        34,
                        54,
                        1
                      ],
                      [
                        42,
                        42,
                        10,
                        50
                      ]
                    ],
                    "correct": 348,
                    "counts": [
                      235,
                      214,
                      72,
                      55
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 27.95138888888889,
                      "feet_tongue_direct": 84.02777777777777,
                      "group_accuracy": 67.88194444444444,
                      "group_errors": 185,
                      "hand_pred_pct": 77.95138888888889,
                      "nll_group": 0.6139702248318117,
                      "nll_within": 0.36261927649984055,
                      "true_hand_direct": 87.5,
                      "within_blocked": 146,
                      "within_correct": 494
                    },
                    "macro_f1_pct": 58.19690702299102,
                    "minimum_count_errors": 161,
                    "nll": 0.9765895013316523,
                    "pairwise_auc": {
                      "0-1": 0.9489293981481481,
                      "0-2": 0.8874421296296297,
                      "0-3": 0.9208140432098766,
                      "1-2": 0.9100597993827161,
                      "1-3": 0.9117959104938271,
                      "2-3": 0.9256847993827161
                    },
                    "recall_pct": {
                      "0": 84.72222222222223,
                      "1": 84.72222222222223,
                      "2": 37.5,
                      "3": 34.72222222222222
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed5-outer7": {
                  "M4": {
                    "brier": 0.4141584722174968,
                    "confusion": [
                      [
                        86,
                        13,
                        19,
                        26
                      ],
                      [
                        2,
                        124,
                        6,
                        12
                      ],
                      [
                        5,
                        43,
                        72,
                        24
                      ],
                      [
                        0,
                        13,
                        11,
                        120
                      ]
                    ],
                    "correct": 402,
                    "counts": [
                      93,
                      193,
                      108,
                      182
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.3472222222222222,
                      "feet_tongue_direct": 84.375,
                      "group_accuracy": 78.47222222222223,
                      "group_errors": 124,
                      "hand_pred_pct": 49.65277777777778,
                      "nll_group": 0.45101959341982795,
                      "nll_within": 0.32989865716654926,
                      "true_hand_direct": 89.23611111111111,
                      "within_blocked": 98,
                      "within_correct": 500
                    },
                    "macro_f1_pct": 69.23170828954588,
                    "minimum_count_errors": 87,
                    "nll": 0.7809182505863771,
                    "pairwise_auc": {
                      "0-1": 0.9751639660493827,
                      "0-2": 0.9099151234567902,
                      "0-3": 0.9716435185185185,
                      "1-2": 0.9356674382716049,
                      "1-3": 0.9616608796296297,
                      "2-3": 0.9263599537037037
                    },
                    "recall_pct": {
                      "0": 59.72222222222222,
                      "1": 86.11111111111111,
                      "2": 50.0,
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
                    "brier": 0.3837083359308998,
                    "confusion": [
                      [
                        100,
                        12,
                        10,
                        22
                      ],
                      [
                        1,
                        122,
                        3,
                        18
                      ],
                      [
                        10,
                        47,
                        65,
                        22
                      ],
                      [
                        2,
                        11,
                        6,
                        125
                      ]
                    ],
                    "correct": 412,
                    "counts": [
                      113,
                      192,
                      84,
                      187
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.951388888888889,
                      "feet_tongue_direct": 84.02777777777777,
                      "group_accuracy": 78.64583333333333,
                      "group_errors": 123,
                      "hand_pred_pct": 52.951388888888886,
                      "nll_group": 0.4376543395356058,
                      "nll_within": 0.28293361126029065,
                      "true_hand_direct": 92.01388888888889,
                      "within_blocked": 95,
                      "within_correct": 507
                    },
                    "macro_f1_pct": 70.74657601454824,
                    "minimum_count_errors": 91,
                    "nll": 0.7205879507958964,
                    "pairwise_auc": {
                      "0-1": 0.9831211419753086,
                      "0-2": 0.9222125771604939,
                      "0-3": 0.9770929783950617,
                      "1-2": 0.9372106481481481,
                      "1-3": 0.9621913580246914,
                      "2-3": 0.955102237654321
                    },
                    "recall_pct": {
                      "0": 69.44444444444444,
                      "1": 84.72222222222223,
                      "2": 45.138888888888886,
                      "3": 86.80555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Q": {
                    "brier": 0.3984714693316257,
                    "confusion": [
                      [
                        75,
                        15,
                        20,
                        34
                      ],
                      [
                        1,
                        122,
                        5,
                        16
                      ],
                      [
                        4,
                        33,
                        77,
                        30
                      ],
                      [
                        0,
                        8,
                        9,
                        127
                      ]
                    ],
                    "correct": 401,
                    "counts": [
                      80,
                      178,
                      111,
                      207
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.208333333333333,
                      "feet_tongue_direct": 83.68055555555556,
                      "group_accuracy": 79.16666666666667,
                      "group_errors": 120,
                      "hand_pred_pct": 44.791666666666664,
                      "nll_group": 0.42669796639385466,
                      "nll_within": 0.31985609140044735,
                      "true_hand_direct": 88.88888888888889,
                      "within_blocked": 96,
                      "within_correct": 497
                    },
                    "macro_f1_pct": 68.87437811430779,
                    "minimum_count_errors": 97,
                    "nll": 0.746554057794302,
                    "pairwise_auc": {
                      "0-1": 0.9802758487654321,
                      "0-2": 0.9386574074074074,
                      "0-3": 0.9764178240740741,
                      "1-2": 0.945360725308642,
                      "1-3": 0.9626253858024691,
                      "2-3": 0.9467592592592593
                    },
                    "recall_pct": {
                      "0": 52.083333333333336,
                      "1": 84.72222222222223,
                      "2": 53.47222222222222,
                      "3": 88.19444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "X": {
                    "brier": 0.39235917275923576,
                    "confusion": [
                      [
                        85,
                        12,
                        22,
                        25
                      ],
                      [
                        1,
                        124,
                        4,
                        15
                      ],
                      [
                        4,
                        41,
                        72,
                        27
                      ],
                      [
                        0,
                        10,
                        7,
                        127
                      ]
                    ],
                    "correct": 408,
                    "counts": [
                      90,
                      187,
                      105,
                      194
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.9097222222222223,
                      "feet_tongue_direct": 85.06944444444444,
                      "group_accuracy": 78.99305555555556,
                      "group_errors": 121,
                      "hand_pred_pct": 48.09027777777778,
                      "nll_group": 0.43377167053074445,
                      "nll_within": 0.298016033492001,
                      "true_hand_direct": 89.58333333333333,
                      "within_blocked": 95,
                      "within_correct": 503
                    },
                    "macro_f1_pct": 70.1383245609885,
                    "minimum_count_errors": 93,
                    "nll": 0.7317877040227455,
                    "pairwise_auc": {
                      "0-1": 0.9813368055555556,
                      "0-2": 0.9162326388888888,
                      "0-3": 0.9725115740740741,
                      "1-2": 0.939477237654321,
                      "1-3": 0.9631076388888888,
                      "2-3": 0.9375964506172839
                    },
                    "recall_pct": {
                      "0": 59.02777777777778,
                      "1": 86.11111111111111,
                      "2": 50.0,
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
                "seed5-outer8": {
                  "M4": {
                    "brier": 0.5479406128014568,
                    "confusion": [
                      [
                        86,
                        48,
                        8,
                        2
                      ],
                      [
                        2,
                        86,
                        29,
                        27
                      ],
                      [
                        8,
                        24,
                        71,
                        41
                      ],
                      [
                        5,
                        3,
                        14,
                        122
                      ]
                    ],
                    "correct": 365,
                    "counts": [
                      101,
                      161,
                      122,
                      192
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.513888888888889,
                      "feet_tongue_direct": 77.77777777777777,
                      "group_accuracy": 81.59722222222223,
                      "group_errors": 106,
                      "hand_pred_pct": 45.486111111111114,
                      "nll_group": 0.6352040561196047,
                      "nll_within": 0.5980587171368904,
                      "true_hand_direct": 77.77777777777777,
                      "within_blocked": 83,
                      "within_correct": 448
                    },
                    "macro_f1_pct": 63.15000763031702,
                    "minimum_count_errors": 65,
                    "nll": 1.2332627732564951,
                    "pairwise_auc": {
                      "0-1": 0.9154610339506173,
                      "0-2": 0.9558738425925926,
                      "0-3": 0.9968171296296297,
                      "1-2": 0.8285108024691358,
                      "1-3": 0.9470968364197531,
                      "2-3": 0.8814139660493827
                    },
                    "recall_pct": {
                      "0": 59.72222222222222,
                      "1": 59.72222222222222,
                      "2": 49.30555555555556,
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
                    "brier": 0.45805647503122215,
                    "confusion": [
                      [
                        111,
                        28,
                        3,
                        2
                      ],
                      [
                        4,
                        82,
                        26,
                        32
                      ],
                      [
                        14,
                        17,
                        83,
                        30
                      ],
                      [
                        3,
                        1,
                        17,
                        123
                      ]
                    ],
                    "correct": 399,
                    "counts": [
                      132,
                      128,
                      129,
                      187
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.861111111111111,
                      "feet_tongue_direct": 82.29166666666667,
                      "group_accuracy": 82.98611111111111,
                      "group_errors": 98,
                      "hand_pred_pct": 45.138888888888886,
                      "nll_group": 0.5828453869011186,
                      "nll_within": 0.47448392468714207,
                      "true_hand_direct": 83.68055555555556,
                      "within_blocked": 79,
                      "within_correct": 478
                    },
                    "macro_f1_pct": 68.96375068836456,
                    "minimum_count_errors": 43,
                    "nll": 1.0573293115882607,
                    "pairwise_auc": {
                      "0-1": 0.9127121913580247,
                      "0-2": 0.970727237654321,
                      "0-3": 0.9956597222222222,
                      "1-2": 0.8599537037037037,
                      "1-3": 0.9538483796296297,
                      "2-3": 0.9103009259259259
                    },
                    "recall_pct": {
                      "0": 77.08333333333333,
                      "1": 56.94444444444444,
                      "2": 57.638888888888886,
                      "3": 85.41666666666667
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Q": {
                    "brier": 0.5383820191279111,
                    "confusion": [
                      [
                        80,
                        58,
                        5,
                        1
                      ],
                      [
                        2,
                        96,
                        31,
                        15
                      ],
                      [
                        9,
                        28,
                        81,
                        26
                      ],
                      [
                        3,
                        4,
                        26,
                        111
                      ]
                    ],
                    "correct": 368,
                    "counts": [
                      94,
                      186,
                      143,
                      153
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.3888888888888888,
                      "feet_tongue_direct": 79.16666666666667,
                      "group_accuracy": 83.33333333333333,
                      "group_errors": 96,
                      "hand_pred_pct": 48.611111111111114,
                      "nll_group": 0.5643760187640718,
                      "nll_within": 0.5642640713312921,
                      "true_hand_direct": 76.73611111111111,
                      "within_blocked": 81,
                      "within_correct": 449
                    },
                    "macro_f1_pct": 64.1505441792386,
                    "minimum_count_errors": 51,
                    "nll": 1.128640090095364,
                    "pairwise_auc": {
                      "0-1": 0.9380304783950617,
                      "0-2": 0.9608410493827161,
                      "0-3": 0.9970582561728395,
                      "1-2": 0.8385416666666666,
                      "1-3": 0.9510995370370371,
                      "2-3": 0.8833429783950617
                    },
                    "recall_pct": {
                      "0": 55.55555555555556,
                      "1": 66.66666666666667,
                      "2": 56.25,
                      "3": 77.08333333333333
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "X": {
                    "brier": 0.5102997547720226,
                    "confusion": [
                      [
                        85,
                        53,
                        5,
                        1
                      ],
                      [
                        2,
                        87,
                        34,
                        21
                      ],
                      [
                        9,
                        26,
                        82,
                        27
                      ],
                      [
                        4,
                        1,
                        11,
                        128
                      ]
                    ],
                    "correct": 382,
                    "counts": [
                      100,
                      167,
                      132,
                      177
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.6458333333333335,
                      "feet_tongue_direct": 85.76388888888889,
                      "group_accuracy": 82.46527777777777,
                      "group_errors": 101,
                      "hand_pred_pct": 46.354166666666664,
                      "nll_group": 0.6349981141509823,
                      "nll_within": 0.5300377859066924,
                      "true_hand_direct": 76.73611111111111,
                      "within_blocked": 86,
                      "within_correct": 468
                    },
                    "macro_f1_pct": 66.1979382183688,
                    "minimum_count_errors": 56,
                    "nll": 1.1650359000576747,
                    "pairwise_auc": {
                      "0-1": 0.9165219907407407,
                      "0-2": 0.9697627314814815,
                      "0-3": 0.9976369598765432,
                      "1-2": 0.8305362654320988,
                      "1-3": 0.9518229166666666,
                      "2-3": 0.9178722993827161
                    },
                    "recall_pct": {
                      "0": 59.02777777777778,
                      "1": 60.416666666666664,
                      "2": 56.94444444444444,
                      "3": 88.88888888888889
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
                "X-M4": false,
                "X-P": true,
                "X-Q": false
              },
              "interpretation": {
                "both_direction_predictions": false,
                "distinct_from_simple_offsets": false,
                "increment_vs_Q": false,
                "raw_conjunction": false,
                "replacement_vs_P": true,
                "specific_support": false,
                "whole_vs_M4": false
              },
              "outcome": "NO_SIGNAL",
              "peak_mib": {
                "M4": 1333,
                "P": 1593,
                "Q": 1593,
                "X": 1593
              },
              "secondary_differences": {
                "abs_hand_bias_pp_X-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.4340277777777778,
                    "1": -7.899305555555555,
                    "2": 3.90625,
                    "3": 5.034722222222222,
                    "4": 1.1284722222222223,
                    "5": 3.90625,
                    "6": 8.506944444444445,
                    "7": -0.08680555555555555,
                    "8": -2.0833333333333335
                  },
                  "by_seed": {
                    "3": -0.46296296296296297,
                    "5": 3.125
                  },
                  "mean": 1.3310185185185186
                },
                "abs_hand_bias_pp_X-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.2152777777777777,
                    "1": -11.024305555555555,
                    "2": 3.4722222222222223,
                    "3": -2.34375,
                    "4": -0.3472222222222222,
                    "5": -3.4722222222222223,
                    "6": -3.732638888888889,
                    "7": -2.951388888888889,
                    "8": -0.6076388888888888
                  },
                  "by_seed": {
                    "3": -4.128086419753086,
                    "5": -0.8101851851851852
                  },
                  "mean": -2.4691358024691357
                },
                "abs_hand_bias_pp_X-Q": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.0,
                    "1": -9.375,
                    "2": 3.5590277777777777,
                    "3": 3.8194444444444446,
                    "4": 0.4340277777777778,
                    "5": 4.079861111111111,
                    "6": 5.295138888888889,
                    "7": -2.6041666666666665,
                    "8": -0.08680555555555555
                  },
                  "by_seed": {
                    "3": -0.5208333333333334,
                    "5": 1.6589506172839505
                  },
                  "mean": 0.5690586419753086
                },
                "feet_tongue_direct_X-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -2.6041666666666665,
                    "1": 1.7361111111111112,
                    "2": 0.1736111111111111,
                    "3": 2.7777777777777777,
                    "4": 2.951388888888889,
                    "5": 0.0,
                    "6": -1.9097222222222223,
                    "7": -1.9097222222222223,
                    "8": 4.340277777777778
                  },
                  "by_seed": {
                    "3": -0.3472222222222222,
                    "5": 1.5817901234567902
                  },
                  "mean": 0.6172839506172839
                },
                "feet_tongue_direct_X-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -3.8194444444444446,
                    "1": 0.6944444444444444,
                    "2": 0.6944444444444444,
                    "3": -0.8680555555555556,
                    "4": 4.340277777777778,
                    "5": 1.7361111111111112,
                    "6": 0.0,
                    "7": -1.7361111111111112,
                    "8": -2.7777777777777777
                  },
                  "by_seed": {
                    "3": -1.7746913580246915,
                    "5": 1.3888888888888888
                  },
                  "mean": -0.19290123456790123
                },
                "feet_tongue_direct_X-Q": {
                  "both_positive": false,
                  "by_person": {
                    "0": -2.6041666666666665,
                    "1": 2.0833333333333335,
                    "2": -1.3888888888888888,
                    "3": -2.2569444444444446,
                    "4": 2.4305555555555554,
                    "5": -1.5625,
                    "6": -1.5625,
                    "7": -0.8680555555555556,
                    "8": 1.2152777777777777
                  },
                  "by_seed": {
                    "3": -1.4274691358024691,
                    "5": 0.4243827160493827
                  },
                  "mean": -0.5015432098765432
                },
                "group_accuracy_X-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.6076388888888888,
                    "1": 2.6909722222222223,
                    "2": -0.6076388888888888,
                    "3": -0.6944444444444444,
                    "4": -0.6076388888888888,
                    "5": -2.8645833333333335,
                    "6": -3.9930555555555554,
                    "7": -1.1284722222222223,
                    "8": 0.6944444444444444
                  },
                  "by_seed": {
                    "3": 0.4243827160493827,
                    "5": -1.7361111111111112
                  },
                  "mean": -0.6558641975308642
                },
                "group_accuracy_X-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.9097222222222223,
                    "1": 4.947916666666667,
                    "2": -1.7361111111111112,
                    "3": 0.6076388888888888,
                    "4": 1.0416666666666667,
                    "5": 1.0416666666666667,
                    "6": 3.3854166666666665,
                    "7": 0.3472222222222222,
                    "8": -1.6493055555555556
                  },
                  "by_seed": {
                    "3": 1.6975308641975309,
                    "5": -0.3472222222222222
                  },
                  "mean": 0.6751543209876543
                },
                "group_accuracy_X-Q": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.3472222222222222,
                    "1": 3.4722222222222223,
                    "2": -1.8229166666666667,
                    "3": -1.0416666666666667,
                    "4": -0.2604166666666667,
                    "5": -2.517361111111111,
                    "6": -2.6909722222222223,
                    "7": -0.1736111111111111,
                    "8": -0.9548611111111112
                  },
                  "by_seed": {
                    "3": -0.09645061728395062,
                    "5": -1.3117283950617284
                  },
                  "mean": -0.7040895061728395
                },
                "nll_group_X-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.013287174080837488,
                    "1": -0.029695335499220044,
                    "2": -0.0005901062229206611,
                    "3": 0.005567087818876437,
                    "4": -0.009083143022880158,
                    "5": -0.024177449059109235,
                    "6": 0.05953103727092757,
                    "7": 0.015640825412601506,
                    "8": -0.028515456788470228
                  },
                  "by_seed": {
                    "3": -0.020395083039238864,
                    "5": 0.014926257667898353
                  },
                  "mean": -0.002734412685670256
                },
                "nll_group_X-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.020242588040451898,
                    "1": -0.05968246050009385,
                    "2": 0.004620690740877148,
                    "3": -0.020632672827985254,
                    "4": -0.010949156230906698,
                    "5": -0.1153316165058963,
                    "6": -0.03338784523155491,
                    "7": 0.0105832566105164,
                    "8": 0.06698759343012378
                  },
                  "by_seed": {
                    "3": -0.03180417215049556,
                    "5": -0.0077591164173647885
                  },
                  "mean": -0.019781644283930176
                },
                "nll_group_X-Q": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.004810011309107354,
                    "1": -0.052278949993709134,
                    "2": 0.01705668719020098,
                    "3": 0.0014982918543158807,
                    "4": -0.0037059434596190544,
                    "5": 0.20628004760251217,
                    "6": 0.03809929121966893,
                    "7": 0.012089645327194337,
                    "8": 0.04128112238253717
                  },
                  "by_seed": {
                    "3": 0.016795816099527135,
                    "5": 0.0399842240813604
                  },
                  "mean": 0.028390020090443766
                },
                "nll_within_X-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.023253883364441785,
                    "1": 0.006544652213638424,
                    "2": -0.03579115277689218,
                    "3": -0.0016641328513287146,
                    "4": 0.008806638029141445,
                    "5": -0.13382849364143756,
                    "6": 0.03846045452393998,
                    "7": 0.0094273407610789,
                    "8": -0.0446849330392457
                  },
                  "by_seed": {
                    "3": -0.014676892516292462,
                    "5": -0.024430554182718025
                  },
                  "mean": -0.019553723349505243
                },
                "nll_within_X-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.05267791359905527,
                    "1": -0.015027677415096252,
                    "2": -0.001236536319630166,
                    "3": -0.011597556778355,
                    "4": -0.062015154406841105,
                    "5": -0.025226970557606976,
                    "6": -0.006948212052062641,
                    "7": 0.03853453832119924,
                    "8": 0.05780932011583961
                  },
                  "by_seed": {
                    "3": 0.007206368334497553,
                    "5": -0.00121310955527489
                  },
                  "mean": 0.0029966293896113317
                },
                "nll_within_X-Q": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.027851696716995056,
                    "1": -0.0002634167531184173,
                    "2": -0.00024502868148965073,
                    "3": 0.018029349498425218,
                    "4": 0.003968040993525684,
                    "5": -0.032845871200532506,
                    "6": 0.03431953014578987,
                    "7": 0.01278981303600496,
                    "8": -0.029702316621140867
                  },
                  "by_seed": {
                    "3": 0.004640762144452853,
                    "5": 0.002892970552093668
                  },
                  "mean": 0.0037668663482732603
                },
                "true_hand_direct_X-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 5.555555555555555,
                    "1": -1.2152777777777777,
                    "2": 6.25,
                    "3": -0.8680555555555556,
                    "4": -1.5625,
                    "5": 2.6041666666666665,
                    "6": -1.3888888888888888,
                    "7": -0.8680555555555556,
                    "8": 1.2152777777777777
                  },
                  "by_seed": {
                    "3": 1.8132716049382716,
                    "5": 0.3472222222222222
                  },
                  "mean": 1.0802469135802468
                },
                "true_hand_direct_X-P": {
                  "both_positive": true,
                  "by_person": {
                    "0": -1.5625,
                    "1": 1.2152777777777777,
                    "2": -0.6944444444444444,
                    "3": 3.9930555555555554,
                    "4": 7.118055555555555,
                    "5": 2.7777777777777777,
                    "6": -0.8680555555555556,
                    "7": -1.3888888888888888,
                    "8": -1.5625
                  },
                  "by_seed": {
                    "3": 1.9290123456790123,
                    "5": 0.07716049382716049
                  },
                  "mean": 1.0030864197530864
                },
                "true_hand_direct_X-Q": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.3472222222222222,
                    "1": 0.5208333333333334,
                    "2": 1.3888888888888888,
                    "3": 0.0,
                    "4": -1.3888888888888888,
                    "5": 2.4305555555555554,
                    "6": -2.4305555555555554,
                    "7": -0.8680555555555556,
                    "8": 1.9097222222222223
                  },
                  "by_seed": {
                    "3": 0.8487654320987654,
                    "5": -0.4243827160493827
                  },
                  "mean": 0.21219135802469136
                }
              },
              "selection_or_promotion": false,
              "source_offset_checks": {
                "P": {
                  "by_person": {
                    "0": -3.90625,
                    "1": 2.0833333333333335,
                    "2": -2.0833333333333335,
                    "3": 0.1736111111111111,
                    "4": 5.815972222222222,
                    "5": 0.9548611111111112,
                    "6": 6.857638888888889,
                    "7": -1.3888888888888888,
                    "8": -3.732638888888889
                  },
                  "by_seed": {
                    "3": 1.1381172839506173,
                    "5": -0.07716049382716049
                  },
                  "cleared": false,
                  "largest_gain_person": 6,
                  "mean": 0.5304783950617284,
                  "mean_excluding_largest_gain_person": -0.2604166666666667,
                  "minimum_pp": 0.6,
                  "new_correct": 726,
                  "new_wrong": 671,
                  "offset_accuracy_pct": 58.72878086419753,
                  "source_intercepts": {
                    "seed3-outer0": -0.1656526267515881,
                    "seed3-outer1": -0.40939244915953965,
                    "seed3-outer2": -0.013525797412528393,
                    "seed3-outer3": -0.09661387574109853,
                    "seed3-outer4": -0.38256076802499595,
                    "seed3-outer5": -0.5096913451045428,
                    "seed3-outer6": -0.3882418501241457,
                    "seed3-outer7": -0.19615482437960885,
                    "seed3-outer8": 0.014696905323628183,
                    "seed5-outer0": -0.20256912423216775,
                    "seed5-outer1": -0.12882478894949279,
                    "seed5-outer2": -0.21762495300993218,
                    "seed5-outer3": -0.15779710051947796,
                    "seed5-outer4": -0.35368370036797026,
                    "seed5-outer5": -0.32734138084190856,
                    "seed5-outer6": -0.22816584870148374,
                    "seed5-outer7": -0.006093667448073152,
                    "seed5-outer8": -0.3211777715381924
                  }
                },
                "Q": {
                  "by_person": {
                    "0": -1.3020833333333333,
                    "1": -0.08680555555555555,
                    "2": -2.0833333333333335,
                    "3": -1.0416666666666667,
                    "4": 0.3472222222222222,
                    "5": -3.125,
                    "6": -2.517361111111111,
                    "7": -0.78125,
                    "8": 0.8680555555555556
                  },
                  "by_seed": {
                    "3": -0.44367283950617287,
                    "5": -1.716820987654321
                  },
                  "cleared": false,
                  "largest_gain_person": 8,
                  "mean": -1.0802469135802468,
                  "mean_excluding_largest_gain_person": -1.3237847222222223,
                  "minimum_pp": 0.6,
                  "new_correct": 521,
                  "new_wrong": 633,
                  "offset_accuracy_pct": 60.339506172839506,
                  "source_intercepts": {
                    "seed3-outer0": 0.08547139056735549,
                    "seed3-outer1": -0.1605352174986721,
                    "seed3-outer2": -0.06081671891632773,
                    "seed3-outer3": -0.08543661235598846,
                    "seed3-outer4": -0.19881790735272936,
                    "seed3-outer5": -0.22363842814229426,
                    "seed3-outer6": -0.32647987711445786,
                    "seed3-outer7": 0.07794943444997726,
                    "seed3-outer8": -0.26741541850319855,
                    "seed5-outer0": -0.035436918356698814,
                    "seed5-outer1": -0.26375302361304187,
                    "seed5-outer2": -0.22944033843991546,
                    "seed5-outer3": -0.10194762615365503,
                    "seed5-outer4": -0.29646821839066795,
                    "seed5-outer5": -0.17698748610906165,
                    "seed5-outer6": -0.14409131920572527,
                    "seed5-outer7": -0.4073318360504978,
                    "seed5-outer8": -0.12866331593123378
                  }
                }
              }
            }
          },
          "fit_count": 72,
          "fit_seal_sha256": "1fae2fb81745b64b46d15529aa91622bf7b8ea945b55893652c04b8c4e71293e",
          "hosts_sha256": "6109428d4bebaf3435b8efc7832a2b9517312c3570801f80a4d4113adad9d14a",
          "intake_proof": {
            "analysis_receipt_sha256": "c227c1f456eeab64644f1cd1a134514b81ecccddb6623840e4c170377b44d472",
            "artifact_manifest_sha256": "61f8f50389bf6f44af5a3d94877b153fc2fd9abcda626b23da641d6f07a52214",
            "contract_sha256": "add4cdb4507a7bdb78543ed510dd1d002ac90d30a4589f9dd1bb8088f861deaa",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-20_mvcnet_decision_supervision_001_lab10-full-w1",
            "transaction_id": "2026-12-20_mvcnet_decision_supervision_001_lab10-tx",
            "transfer_bytes": 22947003,
            "verified": true
          },
          "next_training_authorized": false,
          "outcome": "NO_SIGNAL",
          "round_id": "mvcnet-decision-supervision-001-v1",
          "run_id": "2026-12-20_mvcnet_decision_supervision_001_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "X",
              "outer": 7,
              "primary_acc_ties": 5,
              "primary_ce_tiebreaks": 3,
              "primary_epoch": 91,
              "seed": 5,
              "source_only_shadow_epoch": 96,
              "task_id": "fit-X-BNCI2014001-seed5-outer7"
            }
          ],
          "transaction_id": "2026-12-20_mvcnet_decision_supervision_001_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "STOP_NO_WHOLE_UTILITY",
        "round_id": "mvcnet-decision-supervision-001-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-decision-supervision-001-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-decision-supervision-001-v1",
      "round_id": "mvcnet-decision-supervision-001-v1",
      "run": {
        "bundle_id": "2026-12-20_mvcnet_decision_supervision_001_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 18.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 148,
        "recorded_at": "2026-12-20T07:16:49.312925+00:00",
        "round_id": "mvcnet-decision-supervision-001-v1",
        "run_prefix": "2026-12-20_mvcnet_decision_supervision_001_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-20T07:18:26.278338+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-20_mvcnet_decision_supervision_001_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-20T07:18:39.952603+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-20_mvcnet_decision_supervision_001_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T07:19:10.437360+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-20_mvcnet_decision_supervision_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "add4cdb4507a7bdb78543ed510dd1d002ac90d30a4589f9dd1bb8088f861deaa",
                "execution_seconds": 28.08231282234192,
                "queue_seconds": 0.961904764175415,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_mvcnet_decision_supervision_001_lab10-full-w1",
                "transaction_id": "2026-12-20_mvcnet_decision_supervision_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 29.044217586517334
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T07:19:47.843400+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-20_mvcnet_decision_supervision_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "add4cdb4507a7bdb78543ed510dd1d002ac90d30a4589f9dd1bb8088f861deaa",
                "execution_seconds": 64.54618263244629,
                "queue_seconds": 1.8975825309753418,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_mvcnet_decision_supervision_001_lab10-full-w1",
                "transaction_id": "2026-12-20_mvcnet_decision_supervision_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 66.44376516342163
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-20T10:05:27.900893+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-20_mvcnet_decision_supervision_001_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "add4cdb4507a7bdb78543ed510dd1d002ac90d30a4589f9dd1bb8088f861deaa",
                "execution_seconds": 3650.682745218277,
                "queue_seconds": 2.8298051357269287,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-20_mvcnet_decision_supervision_001_lab10-full-w1",
                "transaction_id": "2026-12-20_mvcnet_decision_supervision_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 3653.512550354004
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-20T10:08:59.830377+00:00",
            "result": {
              "analysis_receipt_sha256": "c227c1f456eeab64644f1cd1a134514b81ecccddb6623840e4c170377b44d472",
              "artifact_manifest_sha256": "61f8f50389bf6f44af5a3d94877b153fc2fd9abcda626b23da641d6f07a52214",
              "contract_sha256": "add4cdb4507a7bdb78543ed510dd1d002ac90d30a4589f9dd1bb8088f861deaa",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-20_mvcnet_decision_supervision_001_lab10-full-w1",
              "transaction_id": "2026-12-20_mvcnet_decision_supervision_001_lab10-tx",
              "transfer_bytes": 22947003,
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
        "mvcnet_mixture_supervision_analysis": {
          "arm_pass": {
            "Q": false
          },
          "check_count": 72,
          "contract_sha256": "bb714d2add1d45e806a533439e6e06432404eccfd68912410a9528ac78ee0bca",
          "datasets": {
            "BNCI2014001": {
              "arm_accuracy_pct": {
                "M4": 59.84760802469136,
                "P": 59.69328703703704,
                "Q": 60.19483024691358,
                "W": 60.49382716049383
              },
              "arm_pass": {
                "Q": false
              },
              "contrasts_pp": {
                "Q-M4": {
                  "by_person": {
                    "0": 1.1284722222222223,
                    "1": 0.1736111111111111,
                    "2": 1.5625,
                    "3": 0.8680555555555556,
                    "4": -2.34375,
                    "5": -1.9097222222222223,
                    "6": 0.1736111111111111,
                    "7": 1.3020833333333333,
                    "8": 2.170138888888889
                  },
                  "by_seed": {
                    "6": 0.28935185185185186,
                    "7": 0.4050925925925926
                  },
                  "checks": {
                    "harm_guard": true,
                    "loo_positive": true,
                    "minimum": false,
                    "seed_positive": true,
                    "severe_guard": true
                  },
                  "largest_gain_person": 8,
                  "leave_one_out_pp": {
                    "0": 0.2495659722222222,
                    "1": 0.3689236111111111,
                    "2": 0.1953125,
                    "3": 0.2821180555555556,
                    "4": 0.68359375,
                    "5": 0.6293402777777778,
                    "6": 0.3689236111111111,
                    "7": 0.22786458333333334,
                    "8": 0.1193576388888889
                  },
                  "mean": 0.3472222222222222,
                  "mean_excluding_largest_gain_person": 0.1193576388888889,
                  "new_correct": 606,
                  "new_wrong": 570,
                  "people_harmed_10": [],
                  "people_harmed_5": [],
                  "person_bootstrap95": [
                    -0.6462191358024691,
                    1.2345679012345678
                  ],
                  "threshold_pp": 1.0
                },
                "Q-P": {
                  "by_person": {
                    "0": -1.9965277777777777,
                    "1": 0.8680555555555556,
                    "2": -1.8229166666666667,
                    "3": 1.7361111111111112,
                    "4": 2.951388888888889,
                    "5": 1.5625,
                    "6": 4.253472222222222,
                    "7": -1.4756944444444444,
                    "8": -1.5625
                  },
                  "by_seed": {
                    "6": 0.8873456790123457,
                    "7": 0.11574074074074074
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
                    "0": 0.8138020833333334,
                    "1": 0.4557291666666667,
                    "2": 0.7921006944444444,
                    "3": 0.3472222222222222,
                    "4": 0.1953125,
                    "5": 0.3689236111111111,
                    "6": 0.032552083333333336,
                    "7": 0.7486979166666666,
                    "8": 0.7595486111111112
                  },
                  "mean": 0.5015432098765432,
                  "mean_excluding_largest_gain_person": 0.032552083333333336,
                  "new_correct": 646,
                  "new_wrong": 594,
                  "people_harmed_10": [],
                  "people_harmed_5": [],
                  "person_bootstrap95": [
                    -0.8777006172839505,
                    1.9579475308641976
                  ],
                  "threshold_pp": 0.0
                },
                "Q-W": {
                  "by_person": {
                    "0": 0.2604166666666667,
                    "1": -1.7361111111111112,
                    "2": -0.4340277777777778,
                    "3": 1.3888888888888888,
                    "4": -2.4305555555555554,
                    "5": 0.0,
                    "6": -1.6493055555555556,
                    "7": -1.2152777777777777,
                    "8": 3.125
                  },
                  "by_seed": {
                    "6": 0.46296296296296297,
                    "7": -1.060956790123457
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
                    "0": -0.3689236111111111,
                    "1": -0.1193576388888889,
                    "2": -0.2821180555555556,
                    "3": -0.5099826388888888,
                    "4": -0.032552083333333336,
                    "5": -0.3363715277777778,
                    "6": -0.13020833333333334,
                    "7": -0.18446180555555555,
                    "8": -0.7269965277777778
                  },
                  "mean": -0.29899691358024694,
                  "mean_excluding_largest_gain_person": -0.7269965277777778,
                  "new_correct": 494,
                  "new_wrong": 525,
                  "people_harmed_10": [],
                  "people_harmed_5": [],
                  "person_bootstrap95": [
                    -1.282793209876543,
                    0.8487654320987654
                  ],
                  "threshold_pp": 0.6
                },
                "W-M4": {
                  "by_person": {
                    "0": 0.8680555555555556,
                    "1": 1.9097222222222223,
                    "2": 1.9965277777777777,
                    "3": -0.5208333333333334,
                    "4": 0.08680555555555555,
                    "5": -1.9097222222222223,
                    "6": 1.8229166666666667,
                    "7": 2.517361111111111,
                    "8": -0.9548611111111112
                  },
                  "by_seed": {
                    "6": -0.1736111111111111,
                    "7": 1.4660493827160495
                  },
                  "checks": {
                    "harm_guard": true,
                    "loo_positive": true,
                    "minimum": false,
                    "seed_positive": false,
                    "severe_guard": true
                  },
                  "largest_gain_person": 7,
                  "leave_one_out_pp": {
                    "0": 0.6184895833333334,
                    "1": 0.48828125,
                    "2": 0.4774305555555556,
                    "3": 0.7921006944444444,
                    "4": 0.7161458333333334,
                    "5": 0.9657118055555556,
                    "6": 0.4991319444444444,
                    "7": 0.4123263888888889,
                    "8": 0.8463541666666666
                  },
                  "mean": 0.6462191358024691,
                  "mean_excluding_largest_gain_person": 0.4123263888888889,
                  "new_correct": 636,
                  "new_wrong": 569,
                  "people_harmed_10": [],
                  "people_harmed_5": [],
                  "person_bootstrap95": [
                    -0.30864197530864207,
                    1.5528549382716053
                  ],
                  "threshold_pp": 1.0
                },
                "W-P": {
                  "by_person": {
                    "0": -2.2569444444444446,
                    "1": 2.6041666666666665,
                    "2": -1.3888888888888888,
                    "3": 0.3472222222222222,
                    "4": 5.381944444444445,
                    "5": 1.5625,
                    "6": 5.902777777777778,
                    "7": -0.2604166666666667,
                    "8": -4.6875
                  },
                  "by_seed": {
                    "6": 0.4243827160493827,
                    "7": 1.1766975308641976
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
                    "0": 1.1827256944444444,
                    "1": 0.5750868055555556,
                    "2": 1.07421875,
                    "3": 0.8572048611111112,
                    "4": 0.22786458333333334,
                    "5": 0.7052951388888888,
                    "6": 0.16276041666666666,
                    "7": 0.9331597222222222,
                    "8": 1.4865451388888888
                  },
                  "mean": 0.8005401234567902,
                  "mean_excluding_largest_gain_person": 0.16276041666666666,
                  "new_correct": 685,
                  "new_wrong": 602,
                  "people_harmed_10": [],
                  "people_harmed_5": [],
                  "person_bootstrap95": [
                    -1.3310185185185186,
                    2.951388888888889
                  ],
                  "threshold_pp": 0.0
                }
              },
              "dataset": "BNCI2014001",
              "descriptive_timing": {
                "M4": {
                  "median_seconds": 978.9169999999999,
                  "observed_without_contention": 0
                },
                "P": {
                  "median_seconds": 4553.8775000000005,
                  "observed_without_contention": 0
                },
                "Q": {
                  "median_seconds": 4862.8245,
                  "observed_without_contention": 0
                },
                "W": {
                  "median_seconds": 4777.5015,
                  "observed_without_contention": 0
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "source_probes": {
                  "fit-M4-BNCI2014001-seed6-outer0": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.439854143876962,
                        2.2118261544494326,
                        11.119992446104156,
                        2.534585438438539
                      ],
                      "head_grad_cos": [
                        0.3758513151524791,
                        0.3921710572575494,
                        0.3992767512192722
                      ],
                      "loss_by_route": [
                        1.3930108547210693,
                        1.4069819450378418,
                        1.3738181591033936,
                        1.4167325496673584
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009791720425710082,
                        0.009865670697763562,
                        0.010106237838044763,
                        0.011155071668326855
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
                        6.46284637948414,
                        2.616754300388725,
                        6.753612142022368,
                        2.7348132709001693
                      ],
                      "head_grad_cos": [
                        0.4229643945979594,
                        0.4260617594056134,
                        0.4241468803013605
                      ],
                      "loss_by_route": [
                        1.0451492071151733,
                        1.0684720277786255,
                        1.0845568180084229,
                        1.05539870262146
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01239746855571866,
                        0.01305770972976461,
                        0.012922656896989793,
                        0.011384216602891684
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
                        11.646578360520767,
                        2.0188928065957326,
                        9.493935051831029,
                        1.8427752617729745
                      ],
                      "head_grad_cos": [
                        0.4020620723294408,
                        0.3382889581107778,
                        0.35409890650588466
                      ],
                      "loss_by_route": [
                        0.9362442493438721,
                        0.7952711582183838,
                        0.8840032815933228,
                        0.801646888256073
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014625549782067537,
                        0.013825298267875041,
                        0.014816898712055604,
                        0.012088859919458628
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
                        8.938113103717628,
                        1.2417643689248192,
                        7.544273283604535,
                        1.1930636461985193
                      ],
                      "head_grad_cos": [
                        0.44320202984611706,
                        0.19603455063450242,
                        0.24393909408121872
                      ],
                      "loss_by_route": [
                        0.6674180626869202,
                        0.6468150615692139,
                        0.6184115409851074,
                        0.8419115543365479
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014267734251916409,
                        0.012590110069140792,
                        0.012605097668711096,
                        0.015595823933836073
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed6-outer1": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.680443155471071,
                        2.024454672077864,
                        12.369065062836887,
                        3.331215862768586
                      ],
                      "head_grad_cos": [
                        0.41693391637575383,
                        0.4227264250846458,
                        0.4130211300550983
                      ],
                      "loss_by_route": [
                        1.3769147396087646,
                        1.4258050918579102,
                        1.3739240169525146,
                        1.4329640865325928
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009680805029347539,
                        0.009770090691745281,
                        0.0099783381447196,
                        0.01102137635461986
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
                        7.286396063868154,
                        2.3750129672128377,
                        11.015272999139308,
                        3.122538615860067
                      ],
                      "head_grad_cos": [
                        0.2972272149781813,
                        0.36696295213000846,
                        0.35982266662082435
                      ],
                      "loss_by_route": [
                        1.0843747854232788,
                        1.0870864391326904,
                        1.074055552482605,
                        1.044154405593872
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013956481561763212,
                        0.013326390588190407,
                        0.012824015226215124,
                        0.012576356064528227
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
                        10.99020240133807,
                        1.9269022525780002,
                        10.943785678595463,
                        2.2848127933409543
                      ],
                      "head_grad_cos": [
                        0.4350440251052456,
                        0.5097744996696952,
                        0.4550496301754241
                      ],
                      "loss_by_route": [
                        0.8807010054588318,
                        0.9115726351737976,
                        0.8567544221878052,
                        0.8650778532028198
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013772544451057911,
                        0.014905481635651086,
                        0.01386115629975393,
                        0.013967702994705178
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
                        9.403239912444912,
                        1.1147940004329433,
                        5.947120168718729,
                        0.8682179864764797
                      ],
                      "head_grad_cos": [
                        0.3003213662362522,
                        0.3549952444788578,
                        0.28978682495046865
                      ],
                      "loss_by_route": [
                        0.5708101987838745,
                        0.597815752029419,
                        0.4664831757545471,
                        0.6173034906387329
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.014479629346169531,
                        0.013789325254037976,
                        0.013143943273462355,
                        0.014783972525037825
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed6-outer2": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.860955106242564,
                        2.026104877129421,
                        12.972801264570181,
                        3.1974144938958577
                      ],
                      "head_grad_cos": [
                        0.39665251419834335,
                        0.40561253598243224,
                        0.39506960903226995
                      ],
                      "loss_by_route": [
                        1.3786455392837524,
                        1.4313795566558838,
                        1.383140206336975,
                        1.4438526630401611
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010719532612711191,
                        0.009800523519515991,
                        0.009968695230782032,
                        0.011067930608987808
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
                        7.7274362882664835,
                        2.6911459205503827,
                        7.357944665241371,
                        3.285412742182422
                      ],
                      "head_grad_cos": [
                        0.4532554775175229,
                        0.44939854848422534,
                        0.45561206685344846
                      ],
                      "loss_by_route": [
                        1.093360185623169,
                        1.102590560913086,
                        1.0913357734680176,
                        1.083817481994629
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.012686492991633713,
                        0.012731727270875126,
                        0.012675082427449524,
                        0.012544255994725972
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
                        10.546900829171578,
                        2.1722734056720037,
                        10.60124228898646,
                        1.816175133920091
                      ],
                      "head_grad_cos": [
                        0.43022210739543765,
                        0.43465273654926584,
                        0.40958813842164554
                      ],
                      "loss_by_route": [
                        0.8878755569458008,
                        0.8688466548919678,
                        0.8806161880493164,
                        0.9349077939987183
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.0137516800314188,
                        0.013099046889692545,
                        0.012690441682934761,
                        0.013663546182215214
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
                        9.314956812723086,
                        1.2400990081264829,
                        12.729266029422773,
                        1.470458776436376
                      ],
                      "head_grad_cos": [
                        0.4244606321778849,
                        0.33300186098480455,
                        0.24970661405258288
                      ],
                      "loss_by_route": [
                        0.7811943888664246,
                        0.7394934892654419,
                        0.6198958158493042,
                        0.8083531856536865
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014520471740979701,
                        0.014251626678742468,
                        0.01302503771148622,
                        0.015174719912465662
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed6-outer3": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        4.891713892029643,
                        2.2235696161816847,
                        12.011876388460536,
                        3.3403059539958466
                      ],
                      "head_grad_cos": [
                        0.45063266607335667,
                        0.4484715713279844,
                        0.43194043634128665
                      ],
                      "loss_by_route": [
                        1.3890279531478882,
                        1.4359209537506104,
                        1.3816401958465576,
                        1.4707074165344238
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010669054929167032,
                        0.009749684715643525,
                        0.009968498488888144,
                        0.011073018191382289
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
                        5.83013947635904,
                        2.1312776839967054,
                        7.975449295542615,
                        3.294303306552149
                      ],
                      "head_grad_cos": [
                        0.4437687226871895,
                        0.43632363216929393,
                        0.41477552746849367
                      ],
                      "loss_by_route": [
                        1.0899080038070679,
                        1.1018702983856201,
                        1.060357928276062,
                        1.0582321882247925
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012692790944129229,
                        0.013203962240368128,
                        0.012610711855813861,
                        0.01181923842523247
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
                        12.168117011695163,
                        1.651970608782148,
                        7.769760022259962,
                        1.491438329579311
                      ],
                      "head_grad_cos": [
                        0.32562811568393724,
                        0.32909382760292594,
                        0.4024507823403122
                      ],
                      "loss_by_route": [
                        0.67103111743927,
                        0.7534549236297607,
                        0.7890223860740662,
                        0.7431890964508057
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012966661481186748,
                        0.01326045993482694,
                        0.013864566339179873,
                        0.014293583575636148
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
                        7.763770382553391,
                        1.027343334855269,
                        9.548654244026205,
                        1.1395104104004772
                      ],
                      "head_grad_cos": [
                        0.1735990712275306,
                        0.13481223042651932,
                        0.19890030034941114
                      ],
                      "loss_by_route": [
                        0.6044216156005859,
                        0.609408974647522,
                        0.4781372547149658,
                        0.6211616396903992
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014197385013403618,
                        0.011898851371370256,
                        0.01355775201227516,
                        0.01462621258724539
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed6-outer4": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.039232828761861,
                        2.1976614856251544,
                        11.561368312746097,
                        3.3313854343006093
                      ],
                      "head_grad_cos": [
                        0.4585298861667358,
                        0.44771196152632764,
                        0.4322136774573881
                      ],
                      "loss_by_route": [
                        1.3904385566711426,
                        1.431001901626587,
                        1.3748679161071777,
                        1.4726264476776123
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010671199299395084,
                        0.009743124712258577,
                        0.009969164850190282,
                        0.011063514743000269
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
                        5.856915248379455,
                        2.4585536870429183,
                        7.272328260632592,
                        2.766537540332587
                      ],
                      "head_grad_cos": [
                        0.4274683440268462,
                        0.4787830329727103,
                        0.42131286758476005
                      ],
                      "loss_by_route": [
                        1.085707426071167,
                        1.0881870985031128,
                        1.0723601579666138,
                        1.0723307132720947
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012550553772598505,
                        0.013168824254535139,
                        0.012919555039843544,
                        0.0121909249573946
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
                        10.490762119383284,
                        1.5509556857570457,
                        7.789515791936642,
                        1.6035312964918642
                      ],
                      "head_grad_cos": [
                        0.33982612819126296,
                        0.4422153048437167,
                        0.41361311959097913
                      ],
                      "loss_by_route": [
                        0.8382025957107544,
                        0.7769796848297119,
                        0.7341125011444092,
                        0.7454149723052979
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014715997313032858,
                        0.01446611808205489,
                        0.012500056764110923,
                        0.01370801730081439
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
                        6.82663728157911,
                        1.1205933927850928,
                        11.39254216714143,
                        1.3315042419253966
                      ],
                      "head_grad_cos": [
                        0.4877559652847764,
                        0.4188218441295086,
                        0.418022928141976
                      ],
                      "loss_by_route": [
                        0.6918691396713257,
                        0.5727139115333557,
                        0.4940861463546753,
                        0.7961757779121399
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01524232653900981,
                        0.010912684025242925,
                        0.011176289059221745,
                        0.015555798352338002
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed6-outer5": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.029146382599686,
                        2.043562180337746,
                        11.161883119392105,
                        3.176172777779488
                      ],
                      "head_grad_cos": [
                        0.42939466868831655,
                        0.42300598490202734,
                        0.386424397284021
                      ],
                      "loss_by_route": [
                        1.3845994472503662,
                        1.4305109977722168,
                        1.3761160373687744,
                        1.4649444818496704
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010755515191704035,
                        0.009809549897909164,
                        0.009323797188699245,
                        0.011195934377610683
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
                        7.800704181105167,
                        2.5381256618508012,
                        7.394258953683595,
                        2.7066244849714436
                      ],
                      "head_grad_cos": [
                        0.34247008797961526,
                        0.43348368800387665,
                        0.48949080580209503
                      ],
                      "loss_by_route": [
                        1.0734877586364746,
                        1.1142610311508179,
                        1.118390440940857,
                        1.0877134799957275
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.012805408448912203,
                        0.013036119053140283,
                        0.012969134957529604,
                        0.012597116525284946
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
                        11.187367817570927,
                        1.951601672822239,
                        8.233039892594146,
                        1.5744666015998932
                      ],
                      "head_grad_cos": [
                        0.41811349382071267,
                        0.41303668414118844,
                        0.24465502811524978
                      ],
                      "loss_by_route": [
                        0.736869215965271,
                        0.776905357837677,
                        0.7150343656539917,
                        0.7634804248809814
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013593584961199667,
                        0.01486725127324462,
                        0.011075616086600348,
                        0.013064342085272074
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
                        10.329568660573479,
                        1.3387542847554206,
                        11.43449918800925,
                        1.0724897585920978
                      ],
                      "head_grad_cos": [
                        0.3923878115241256,
                        0.2640176124057887,
                        0.24628095539525297
                      ],
                      "loss_by_route": [
                        0.6151692867279053,
                        0.5844470262527466,
                        0.6476205587387085,
                        0.6392050981521606
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014360213710460812,
                        0.011863287189044058,
                        0.015215620443832734,
                        0.015559613047723464
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed6-outer6": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.07182586793707,
                        2.3275895163792013,
                        11.189174385711516,
                        3.202036706669188
                      ],
                      "head_grad_cos": [
                        0.4632555687598277,
                        0.45167849625012024,
                        0.42203442889742104
                      ],
                      "loss_by_route": [
                        1.3846588134765625,
                        1.4299628734588623,
                        1.372795581817627,
                        1.4705381393432617
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011119993519969285,
                        0.011187682393938303,
                        0.009789918549358845,
                        0.011107292026281357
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
                        5.985624002986195,
                        2.5168181833998595,
                        6.579271817372873,
                        3.2655550653876624
                      ],
                      "head_grad_cos": [
                        0.42431918634213556,
                        0.3955310257222766,
                        0.4701913399005454
                      ],
                      "loss_by_route": [
                        1.0964999198913574,
                        1.1515876054763794,
                        1.1615958213806152,
                        1.1685471534729004
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011985290329903364,
                        0.011125077377073467,
                        0.011512176133692265,
                        0.011506026377901435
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
                        9.790645063718083,
                        1.9158792912992124,
                        7.120384129772027,
                        1.445567263280283
                      ],
                      "head_grad_cos": [
                        0.25950465671840983,
                        0.5099115240262386,
                        0.3667579133575517
                      ],
                      "loss_by_route": [
                        0.7362821102142334,
                        0.734920859336853,
                        0.7115057706832886,
                        0.7948912382125854
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015368603635579348,
                        0.015370404347777367,
                        0.015441388823091984,
                        0.01553658745251596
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
                        8.425358269881993,
                        1.3184156615587244,
                        11.995102189081027,
                        1.3864957576343107
                      ],
                      "head_grad_cos": [
                        0.32547803048053464,
                        0.28698989644782913,
                        0.34172163740653283
                      ],
                      "loss_by_route": [
                        0.7297288179397583,
                        0.6711199283599854,
                        0.6447069048881531,
                        0.7248135805130005
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014998244645539671,
                        0.01525056327227503,
                        0.014813564324867912,
                        0.014935724204406142
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed6-outer7": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.321537707005759,
                        2.5804140033705587,
                        11.131248070508875,
                        3.368304311069301
                      ],
                      "head_grad_cos": [
                        0.4889643636172893,
                        0.4705769553511352,
                        0.45012308552366936
                      ],
                      "loss_by_route": [
                        1.3851118087768555,
                        1.4294047355651855,
                        1.3711271286010742,
                        1.4782311916351318
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011190649005584419,
                        0.011298478697426617,
                        0.00983627955429256,
                        0.011187848402187228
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
                        6.58210965347016,
                        2.3463485059360383,
                        7.333121146438226,
                        3.558537349196314
                      ],
                      "head_grad_cos": [
                        0.3656177700291582,
                        0.41587698329308176,
                        0.5098532987347797
                      ],
                      "loss_by_route": [
                        1.1128652095794678,
                        1.1358356475830078,
                        1.1686958074569702,
                        1.1703330278396606
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011782618006691337,
                        0.01129874773323536,
                        0.012716689729131758,
                        0.012789026601240039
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
                        8.960417563351417,
                        1.9151076736647699,
                        8.203688360998555,
                        1.3870962335401233
                      ],
                      "head_grad_cos": [
                        0.26656661419052086,
                        0.45364257301987543,
                        0.38372064446823206
                      ],
                      "loss_by_route": [
                        0.7694459557533264,
                        0.8227719664573669,
                        0.7806835174560547,
                        0.8004511594772339
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014897787128575146,
                        0.01550999004393816,
                        0.01546730389941331,
                        0.015518373344093561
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
                        8.595615017014406,
                        1.0155843422644477,
                        15.121062221060308,
                        1.5130707756966402
                      ],
                      "head_grad_cos": [
                        0.3184589583798343,
                        0.3504448114711969,
                        0.3408283424206147
                      ],
                      "loss_by_route": [
                        0.7596048712730408,
                        0.6957340836524963,
                        0.6364010572433472,
                        0.7751402258872986
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014737757854163647,
                        0.014337589675051277,
                        0.012456932323402725,
                        0.013492351165041327
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed6-outer8": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.528149785774047,
                        2.4524053195394973,
                        10.480857891812382,
                        3.270981011444068
                      ],
                      "head_grad_cos": [
                        0.46057173049077926,
                        0.44878342924616715,
                        0.40661588990276887
                      ],
                      "loss_by_route": [
                        1.3709685802459717,
                        1.4353680610656738,
                        1.3736340999603271,
                        1.4752249717712402
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011354095302522182,
                        0.01152188261039555,
                        0.010005015879869461,
                        0.011718404479324818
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
                        5.639319532722016,
                        2.2861515329612545,
                        7.473421079259897,
                        2.860280798375237
                      ],
                      "head_grad_cos": [
                        0.3371827423564653,
                        0.3324092608295388,
                        0.3836735699447631
                      ],
                      "loss_by_route": [
                        1.147061824798584,
                        1.2467701435089111,
                        1.2092992067337036,
                        1.2125177383422852
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011152259539812803,
                        0.011167414719238877,
                        0.01211223448626697,
                        0.010946289403364062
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
                        8.461578245743034,
                        2.2011001507075205,
                        7.057284533525235,
                        1.542249832778732
                      ],
                      "head_grad_cos": [
                        0.5314445350147938,
                        0.537792288708038,
                        0.5556689215196857
                      ],
                      "loss_by_route": [
                        0.7672709226608276,
                        0.7934322357177734,
                        0.7617850303649902,
                        0.7872539758682251
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.014926164411008358,
                        0.01538957073353231,
                        0.01548619195818901,
                        0.015493991144467145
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
                        8.795954784147295,
                        1.1790908458529157,
                        12.366521141557907,
                        1.20659715411717
                      ],
                      "head_grad_cos": [
                        0.4023109358973214,
                        0.32447913239653675,
                        0.3165274578727363
                      ],
                      "loss_by_route": [
                        0.6003894805908203,
                        0.6873090267181396,
                        0.6780366897583008,
                        0.644188404083252
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01448147196060745,
                        0.015258042054938414,
                        0.013920567434979603,
                        0.012820941046584267
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed7-outer0": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.917243827817165,
                        2.920521671219951,
                        6.647394556733077,
                        2.577722153410394
                      ],
                      "head_grad_cos": [
                        0.44940524782791846,
                        0.4733213433089512,
                        0.48184208477476576
                      ],
                      "loss_by_route": [
                        1.4219756126403809,
                        1.4216127395629883,
                        1.4641203880310059,
                        1.4022927284240723
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011235540499910712,
                        0.01074264058843255,
                        0.011101205833256245,
                        0.010094867087900639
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
                        6.186996874701517,
                        2.7895336982924293,
                        9.438872924637694,
                        2.904159918342077
                      ],
                      "head_grad_cos": [
                        0.4090461604549469,
                        0.372359616679932,
                        0.37138035063694885
                      ],
                      "loss_by_route": [
                        1.025659441947937,
                        1.0463910102844238,
                        1.0222392082214355,
                        0.9938878417015076
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011024859035387635,
                        0.010322176618501544,
                        0.010522116906940937,
                        0.01325601409189403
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
                        7.316581608275847,
                        1.7124574415522313,
                        7.041575223788622,
                        1.5494198255552913
                      ],
                      "head_grad_cos": [
                        0.5007596978457179,
                        0.41952773074741134,
                        0.4650934461606205
                      ],
                      "loss_by_route": [
                        0.5193938612937927,
                        0.57779860496521,
                        0.6190428733825684,
                        0.6528092622756958
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.011828135547261809,
                        0.011535200930666178,
                        0.012148926849476993,
                        0.01469036970965476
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
                        7.232625942679459,
                        1.4128399703220846,
                        9.252435527389043,
                        1.184844204028917
                      ],
                      "head_grad_cos": [
                        0.22329100186926215,
                        0.34283738194378355,
                        0.32983723320461633
                      ],
                      "loss_by_route": [
                        0.6152639985084534,
                        0.6822888851165771,
                        0.6972835659980774,
                        0.7143157124519348
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014898319554049522,
                        0.015333183342590928,
                        0.014993942972068908,
                        0.014838275571491977
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed7-outer1": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.899640742542437,
                        3.048730215656671,
                        6.8213546521775195,
                        2.7044585560853465
                      ],
                      "head_grad_cos": [
                        0.47456949682792005,
                        0.5065430829518792,
                        0.5097125707419026
                      ],
                      "loss_by_route": [
                        1.434046983718872,
                        1.4156196117401123,
                        1.470055341720581,
                        1.406074047088623
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011152968276292086,
                        0.010706072906032205,
                        0.011068849358707666,
                        0.010052390862256289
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
                        6.282298717925809,
                        2.581613444404993,
                        12.357971972065794,
                        2.777294440785707
                      ],
                      "head_grad_cos": [
                        0.40657922798835283,
                        0.3779751384610963,
                        0.39798514300713794
                      ],
                      "loss_by_route": [
                        0.9765775203704834,
                        1.0164976119995117,
                        1.0230157375335693,
                        1.0011186599731445
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011256089725065976,
                        0.011520743602886796,
                        0.012109991628676653,
                        0.0122814797796309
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
                        7.239237260937856,
                        1.656711303780816,
                        8.196853122146571,
                        2.153925059133192
                      ],
                      "head_grad_cos": [
                        0.48265409996093406,
                        0.5051776214563347,
                        0.4047332214446934
                      ],
                      "loss_by_route": [
                        0.5979506969451904,
                        0.5756927728652954,
                        0.728361189365387,
                        0.6394054889678955
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013273139018565416,
                        0.011477694381028414,
                        0.014727354981005192,
                        0.015454500291525619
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
                        7.208259878105387,
                        1.2504357648394733,
                        7.310752903787004,
                        1.0901024632298353
                      ],
                      "head_grad_cos": [
                        0.3437735707849312,
                        0.39206466733093254,
                        0.32583231467332385
                      ],
                      "loss_by_route": [
                        0.5692502856254578,
                        0.639198899269104,
                        0.558355450630188,
                        0.6040478944778442
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01545421907940181,
                        0.015566607953587663,
                        0.012927573348861188,
                        0.013851702884494443
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed7-outer2": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.374409591987799,
                        2.891392217293982,
                        7.071702969640204,
                        2.7698324580510856
                      ],
                      "head_grad_cos": [
                        0.4531984931525743,
                        0.49301252291705266,
                        0.4911074424798987
                      ],
                      "loss_by_route": [
                        1.440030813217163,
                        1.4104892015457153,
                        1.4725873470306396,
                        1.4075231552124023
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011196563951671124,
                        0.010753296315670013,
                        0.011135581880807877,
                        0.010097111808136106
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
                        6.50906143681166,
                        2.4064274491384756,
                        9.629162052151653,
                        2.6062973898792907
                      ],
                      "head_grad_cos": [
                        0.36653535269030857,
                        0.3534099694725795,
                        0.29335673563611697
                      ],
                      "loss_by_route": [
                        1.0269783735275269,
                        1.0716166496276855,
                        1.087611436843872,
                        1.0516276359558105
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.009821643587201834,
                        0.011304631945677102,
                        0.011770345096010715,
                        0.013550007250159979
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
                        8.033080785724179,
                        1.8729822120584751,
                        8.191759246514291,
                        1.7455530299429125
                      ],
                      "head_grad_cos": [
                        0.3762160376046698,
                        0.3725022811892582,
                        0.3887889047419042
                      ],
                      "loss_by_route": [
                        0.6840688586235046,
                        0.6881065368652344,
                        0.7987892627716064,
                        0.8732166290283203
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012737243960145861,
                        0.012724798114504665,
                        0.013450586004182696,
                        0.015563163193291984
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
                        6.723723647670357,
                        1.2279237892803876,
                        9.13251122875221,
                        0.9864947204659008
                      ],
                      "head_grad_cos": [
                        0.1613805872015676,
                        0.30273930488774725,
                        0.2935709456493521
                      ],
                      "loss_by_route": [
                        0.718962550163269,
                        0.7192404270172119,
                        0.7972816228866577,
                        0.6110520362854004
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014095006277784705,
                        0.015017522528069094,
                        0.014040252746781334,
                        0.013997711008414626
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed7-outer3": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.686789900454956,
                        3.1146932213442424,
                        7.066286866540006,
                        2.889568592355819
                      ],
                      "head_grad_cos": [
                        0.49078384616505977,
                        0.5232250983321174,
                        0.5276609755990391
                      ],
                      "loss_by_route": [
                        1.4375441074371338,
                        1.4098643064498901,
                        1.4719548225402832,
                        1.4141576290130615
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011158811626955867,
                        0.010690592462196946,
                        0.011061730328947306,
                        0.010043683461844921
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
                        6.365577861464254,
                        2.3574982257296906,
                        9.802030251152653,
                        2.821138249483547
                      ],
                      "head_grad_cos": [
                        0.40350887526862994,
                        0.40732130899261887,
                        0.35071503270955146
                      ],
                      "loss_by_route": [
                        0.9967426061630249,
                        1.0454977750778198,
                        1.062504768371582,
                        1.073652982711792
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010430059395730495,
                        0.012358065461739898,
                        0.012267684563994408,
                        0.01322237472049892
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
                        6.730311699937877,
                        1.3387923547204317,
                        8.982878639868755,
                        2.2556575553237397
                      ],
                      "head_grad_cos": [
                        0.39463483387945075,
                        0.5328721321576931,
                        0.38704410601835404
                      ],
                      "loss_by_route": [
                        0.6877166032791138,
                        0.6848907470703125,
                        0.8674150705337524,
                        0.7584814429283142
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012241967837326229,
                        0.013581649458501488,
                        0.013600136328022927,
                        0.01505877380259335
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
                        8.965814050539553,
                        1.4296318293631936,
                        9.12912933085969,
                        1.0843641549112342
                      ],
                      "head_grad_cos": [
                        0.3029803154685675,
                        0.3460673664009749,
                        0.3177865129698141
                      ],
                      "loss_by_route": [
                        0.7424643039703369,
                        0.7322680354118347,
                        0.7365963459014893,
                        0.7404792308807373
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013611539267003536,
                        0.01551157864741981,
                        0.015316544314515568,
                        0.013032165821641684
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed7-outer4": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.082116955350663,
                        2.9616119104759298,
                        7.599088410433817,
                        2.831437571566295
                      ],
                      "head_grad_cos": [
                        0.49123223895639684,
                        0.4954504028743747,
                        0.5134922948166452
                      ],
                      "loss_by_route": [
                        1.4237549304962158,
                        1.4002373218536377,
                        1.4497264623641968,
                        1.413407564163208
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.011007037246599793,
                        0.010605128481984138,
                        0.011010540882125497,
                        0.009961972944438457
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
                        4.6516732001229535,
                        2.0473278305296994,
                        6.637426709590499,
                        2.5385496170208004
                      ],
                      "head_grad_cos": [
                        0.38956693614543986,
                        0.3492970992724213,
                        0.3672056206833527
                      ],
                      "loss_by_route": [
                        1.0341265201568604,
                        1.0194791555404663,
                        1.038356900215149,
                        1.058684229850769
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.01257563685066998,
                        0.012078482657670975,
                        0.012084857793524861,
                        0.012177573516964912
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
                        6.707208709442843,
                        1.5881533798153977,
                        12.041636893889143,
                        2.688159261655637
                      ],
                      "head_grad_cos": [
                        0.46099244097377207,
                        0.47665559012622105,
                        0.5701658943243508
                      ],
                      "loss_by_route": [
                        0.6844198703765869,
                        0.6534505486488342,
                        0.7661479711532593,
                        0.7698279023170471
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012623153743334115,
                        0.014187525492161512,
                        0.01391622211667709,
                        0.014389099320396781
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
                        8.749204063524385,
                        1.1448802153648434,
                        7.833045985132141,
                        1.0230331648262874
                      ],
                      "head_grad_cos": [
                        0.2645978236494735,
                        0.429973358667702,
                        0.3662302611668009
                      ],
                      "loss_by_route": [
                        0.6021815538406372,
                        0.7502396106719971,
                        0.627648651599884,
                        0.607153594493866
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01345692272298038,
                        0.01548316296248231,
                        0.014159390702843666,
                        0.013734067740346134
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed7-outer5": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        6.143352372503449,
                        2.9720005220625034,
                        7.625934040189204,
                        2.852982165955526
                      ],
                      "head_grad_cos": [
                        0.488187413388118,
                        0.4910911047606738,
                        0.5116070120944384
                      ],
                      "loss_by_route": [
                        1.4272446632385254,
                        1.4078326225280762,
                        1.4589965343475342,
                        1.4201464653015137
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011171301594004035,
                        0.010662763379514217,
                        0.011143174022436142,
                        0.010034982115030289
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
                        5.571420195764553,
                        2.260588289543139,
                        8.701036848067439,
                        2.726020318160372
                      ],
                      "head_grad_cos": [
                        0.3947523579128973,
                        0.3876718300336067,
                        0.387773678790898
                      ],
                      "loss_by_route": [
                        1.0917060375213623,
                        1.0840054750442505,
                        1.0952732563018799,
                        1.0486314296722412
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012745868181809783,
                        0.011652086861431599,
                        0.012016774853691459,
                        0.012801739387214184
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
                        6.612302085253107,
                        1.2842965646167646,
                        8.319878139803906,
                        2.0376984894801025
                      ],
                      "head_grad_cos": [
                        0.5082115147511044,
                        0.45343823419265716,
                        0.40831487019346385
                      ],
                      "loss_by_route": [
                        0.6839419007301331,
                        0.6206376552581787,
                        0.6824048757553101,
                        0.6557396650314331
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01305261068046093,
                        0.013138384092599154,
                        0.014038018329301849,
                        0.012776923831552267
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
                        8.699085495154822,
                        1.3814406328536888,
                        8.083114551875301,
                        1.2511738596997775
                      ],
                      "head_grad_cos": [
                        0.24340620798373833,
                        0.40801798931105804,
                        0.4640199562693099
                      ],
                      "loss_by_route": [
                        0.5647711157798767,
                        0.6126216650009155,
                        0.6718804836273193,
                        0.6188061237335205
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014604975382098928,
                        0.014613168954383582,
                        0.013438197143841535,
                        0.014776713331229985
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed7-outer6": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.84967571959077,
                        2.9125786742132536,
                        7.777484767274926,
                        2.7450838206407853
                      ],
                      "head_grad_cos": [
                        0.47914176820409987,
                        0.4773273511908685,
                        0.5061485161749458
                      ],
                      "loss_by_route": [
                        1.4318742752075195,
                        1.4052636623382568,
                        1.461571455001831,
                        1.424141526222229
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011127894278615713,
                        0.010670400457456708,
                        0.011115281376987696,
                        0.01001222850754857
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
                        4.233314394864777,
                        2.07216788486607,
                        7.039052835804684,
                        2.8942445196352535
                      ],
                      "head_grad_cos": [
                        0.43525536094240325,
                        0.3678884270573891,
                        0.43453270526835164
                      ],
                      "loss_by_route": [
                        1.108880877494812,
                        1.0874302387237549,
                        1.0866224765777588,
                        1.1289485692977905
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012028609402477741,
                        0.011323403101414442,
                        0.01215855943155475,
                        0.013006298337131739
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
                        9.224665870823925,
                        1.6083104567736017,
                        10.07919068112883,
                        2.5280338162229503
                      ],
                      "head_grad_cos": [
                        0.477225111967548,
                        0.45542876671456783,
                        0.45913135772711205
                      ],
                      "loss_by_route": [
                        0.8191182613372803,
                        0.8062697649002075,
                        0.8792480826377869,
                        0.8043227195739746
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014131463598459959,
                        0.015481171942155925,
                        0.014897886314429343,
                        0.014584856573492289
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
                        6.950489493793458,
                        1.3520278351263861,
                        6.796114874027195,
                        0.9949510478983062
                      ],
                      "head_grad_cos": [
                        0.3494097958685162,
                        0.36679018950605036,
                        0.4270716730786393
                      ],
                      "loss_by_route": [
                        0.6464858055114746,
                        0.7053370475769043,
                        0.6544525623321533,
                        0.6847617030143738
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013734794057882027,
                        0.01554065803065896,
                        0.01294235186651349,
                        0.015098372953190164
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed7-outer7": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.532293935876433,
                        3.101436359904154,
                        8.447431341384105,
                        2.6056360238968366
                      ],
                      "head_grad_cos": [
                        0.4889554121003846,
                        0.4860697295042917,
                        0.5166130472084358
                      ],
                      "loss_by_route": [
                        1.4290821552276611,
                        1.386966586112976,
                        1.4574627876281738,
                        1.429027795791626
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011249396484345198,
                        0.010802754666656256,
                        0.01135546830482781,
                        0.0101060108281672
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
                        5.260378857576009,
                        2.2189043131413753,
                        8.972535463411777,
                        2.683375802258742
                      ],
                      "head_grad_cos": [
                        0.33033664489078907,
                        0.3123619347968549,
                        0.39282365150996584
                      ],
                      "loss_by_route": [
                        1.1195898056030273,
                        1.1429563760757446,
                        1.126673936843872,
                        1.0742460489273071
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011856458149850368,
                        0.011696008499711752,
                        0.011960981413722038,
                        0.011571811977773905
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
                        10.105827850603022,
                        1.5563733346390591,
                        10.59061305404556,
                        2.5757256657466803
                      ],
                      "head_grad_cos": [
                        0.5476763445617889,
                        0.4893001599581238,
                        0.526120735609616
                      ],
                      "loss_by_route": [
                        0.7665562629699707,
                        0.9392929077148438,
                        1.1488128900527954,
                        0.9044086933135986
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014373539248481393,
                        0.015600750155499554,
                        0.01549522697678185,
                        0.015103613113751635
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
                        5.7789348597938694,
                        0.9494112695593545,
                        6.520972673043624,
                        0.6600846885944883
                      ],
                      "head_grad_cos": [
                        0.31454293339757194,
                        0.2555269756989871,
                        0.24451220063180562
                      ],
                      "loss_by_route": [
                        0.5469156503677368,
                        0.6000915765762329,
                        0.6230001449584961,
                        0.5153996348381042
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014964771398808807,
                        0.014119668921921402,
                        0.013274576311232522,
                        0.015437743160873652
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed7-outer8": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.720202846413587,
                        3.0382500393374094,
                        7.97996378819509,
                        2.6050586588115885
                      ],
                      "head_grad_cos": [
                        0.49593225096113897,
                        0.5024325124904374,
                        0.5498059274248304
                      ],
                      "loss_by_route": [
                        1.4219794273376465,
                        1.3852897882461548,
                        1.4457051753997803,
                        1.4340386390686035
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01016076747328043,
                        0.01009432366117835,
                        0.009899210650473833,
                        0.0098302629776299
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
                        5.875328917290727,
                        2.1275285137246076,
                        9.992474125911865,
                        2.4470351023200876
                      ],
                      "head_grad_cos": [
                        0.3149415053972942,
                        0.3060470159851187,
                        0.3014856357741853
                      ],
                      "loss_by_route": [
                        1.088612675666809,
                        1.0968921184539795,
                        1.124273657798767,
                        1.05416738986969
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012361310422420502,
                        0.012245052261278033,
                        0.012079809792339802,
                        0.011545011540874839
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
                        9.303040389172114,
                        1.6849512710013421,
                        10.207861872641553,
                        2.7144372240108314
                      ],
                      "head_grad_cos": [
                        0.6306360444615668,
                        0.4854412452954624,
                        0.6025513813897585
                      ],
                      "loss_by_route": [
                        0.850002110004425,
                        0.8154349327087402,
                        0.9267764091491699,
                        0.7675972580909729
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.015589017275488004,
                        0.015549612595350482,
                        0.015494441304326756,
                        0.015016311808722094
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
                        5.798103640777347,
                        1.0162055833986277,
                        8.101357985149097,
                        0.9164355155718078
                      ],
                      "head_grad_cos": [
                        0.36579814789724474,
                        0.3495104810472315,
                        0.3973886542775036
                      ],
                      "loss_by_route": [
                        0.5818774104118347,
                        0.5646024346351624,
                        0.5624014139175415,
                        0.4858158826828003
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014474468189291656,
                        0.015161114321358582,
                        0.011226827977225184,
                        0.014655261649750173
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed6-outer0": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.823297917842865,
                        0.4438791573047638,
                        0.33963730931282043
                      ],
                      "group_within_grad_l2": [
                        4.139287930239703,
                        1.9088621448893133,
                        6.63698590395185,
                        1.8564474128193433
                      ],
                      "head_grad_cos": [
                        0.11019357936100642,
                        0.2963346208331474,
                        2.3019159529227493e-05
                      ],
                      "loss_by_route": [
                        1.3930108547210693,
                        1.3999844789505005,
                        1.3675134181976318,
                        1.4783742427825928
                      ],
                      "reconstructed_loss_error": 1.430511474609375e-06,
                      "route_common_abs": [
                        0.009791720425710082,
                        0.010498135117813945,
                        0.009692901279777288,
                        0.010088607436046004
                      ]
                    },
                    {
                      "affine_l2": [
                        0.5389468669891357,
                        0.5334217548370361,
                        0.36412855982780457
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.0164772272109985,
                        0.5767430067062378,
                        0.39309412240982056
                      ],
                      "group_within_grad_l2": [
                        3.008427674451498,
                        1.7368661399243097,
                        5.398577820730379,
                        2.4335268874847373
                      ],
                      "head_grad_cos": [
                        0.15884983715971102,
                        0.2762477779164431,
                        0.10208343078195153
                      ],
                      "loss_by_route": [
                        1.2283334732055664,
                        1.2997775077819824,
                        1.1909687519073486,
                        1.2408970594406128
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01267950568581,
                        0.01391876398702152,
                        0.013356587733142078,
                        0.011693299282342196
                      ]
                    },
                    {
                      "affine_l2": [
                        5.077537536621094,
                        4.303515434265137,
                        2.544013738632202
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.9171392917633057,
                        0.7395469546318054,
                        0.6601698994636536
                      ],
                      "group_within_grad_l2": [
                        7.496257097503102,
                        1.4051651002411887,
                        7.674370641606632,
                        1.6109205918777572
                      ],
                      "head_grad_cos": [
                        0.1936964240644279,
                        0.10775662536974598,
                        0.2629771227207139
                      ],
                      "loss_by_route": [
                        1.0161116123199463,
                        0.9855238199234009,
                        1.0008293390274048,
                        1.0462652444839478
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013970129773952067,
                        0.014176719320062148,
                        0.013870868571387973,
                        0.013757933105807751
                      ]
                    },
                    {
                      "affine_l2": [
                        6.570680618286133,
                        5.848618507385254,
                        4.14188289642334
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.8476618528366089,
                        0.6895152926445007,
                        0.7341066002845764
                      ],
                      "group_within_grad_l2": [
                        5.2293440611670565,
                        0.8420929519782197,
                        4.521569942660169,
                        1.354195116663317
                      ],
                      "head_grad_cos": [
                        0.42278962203377346,
                        0.04211239454571595,
                        0.059812845837558616
                      ],
                      "loss_by_route": [
                        0.6387844681739807,
                        0.7073311805725098,
                        0.7160161137580872,
                        0.7620666027069092
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013607705943286419,
                        0.014594947278965265,
                        0.014346680894959718,
                        0.015375135815702379
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed6-outer1": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.935835599899292,
                        0.49735525250434875,
                        0.3688472807407379
                      ],
                      "group_within_grad_l2": [
                        4.825991493691524,
                        1.7584821075505073,
                        6.276486752943314,
                        1.8202544777796776
                      ],
                      "head_grad_cos": [
                        0.13836371865780397,
                        0.34471197001065806,
                        -0.1365008978612155
                      ],
                      "loss_by_route": [
                        1.3769147396087646,
                        1.4066169261932373,
                        1.3683464527130127,
                        1.4629765748977661
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009680805029347539,
                        0.011378574650734663,
                        0.009568952023983002,
                        0.009994407650083303
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6149222254753113,
                        0.5646214485168457,
                        0.3192792236804962
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.0283128023147583,
                        0.5510604381561279,
                        0.4400460720062256
                      ],
                      "group_within_grad_l2": [
                        4.279017174049264,
                        1.7567904641150822,
                        4.505248461120643,
                        2.285621107051121
                      ],
                      "head_grad_cos": [
                        0.15419467825671945,
                        0.27982239547353893,
                        0.09291605606030034
                      ],
                      "loss_by_route": [
                        1.1985282897949219,
                        1.2552862167358398,
                        1.1504247188568115,
                        1.1811227798461914
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014321937749627978,
                        0.014111468568444252,
                        0.013475084910169244,
                        0.013493901351466775
                      ]
                    },
                    {
                      "affine_l2": [
                        5.474154949188232,
                        4.730493068695068,
                        2.3781630992889404
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.9827215075492859,
                        0.7509976625442505,
                        0.6918200850486755
                      ],
                      "group_within_grad_l2": [
                        7.386349676517713,
                        1.279675009978874,
                        7.151992209888791,
                        1.3950020641916059
                      ],
                      "head_grad_cos": [
                        0.19997591371887796,
                        0.1183353786130158,
                        0.07828229860711547
                      ],
                      "loss_by_route": [
                        0.9328018426895142,
                        1.029606819152832,
                        0.8692935705184937,
                        0.9929552674293518
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014559466326318216,
                        0.014217238142236965,
                        0.013822614215314388,
                        0.014904469018802047
                      ]
                    },
                    {
                      "affine_l2": [
                        6.794948577880859,
                        6.072186470031738,
                        3.7219324111938477
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.9098613858222961,
                        0.7149638533592224,
                        0.7557297945022583
                      ],
                      "group_within_grad_l2": [
                        6.411580226450899,
                        1.0179017898758393,
                        4.989649594579451,
                        0.7897388604318664
                      ],
                      "head_grad_cos": [
                        0.06183800445944118,
                        0.11029995696578604,
                        0.015977705647561364
                      ],
                      "loss_by_route": [
                        0.564029335975647,
                        0.7514289617538452,
                        0.679690420627594,
                        0.837963342666626
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01521596828388283,
                        0.0155478126835078,
                        0.01515635028044926,
                        0.015618100063875318
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed6-outer2": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9240154027938843,
                        0.4952661991119385,
                        0.369554728269577
                      ],
                      "group_within_grad_l2": [
                        4.787584307341493,
                        1.7348680556696128,
                        6.2587503624664045,
                        1.8741026326026284
                      ],
                      "head_grad_cos": [
                        0.0760360743957292,
                        0.3315653820849722,
                        -0.04731440650102209
                      ],
                      "loss_by_route": [
                        1.3786455392837524,
                        1.4025936126708984,
                        1.3791909217834473,
                        1.4596129655838013
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.010719532612711191,
                        0.011387012898921967,
                        0.00955915474332869,
                        0.009969390230253339
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6294631361961365,
                        0.5438206195831299,
                        0.3094779849052429
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.0909335613250732,
                        0.5766301155090332,
                        0.45027461647987366
                      ],
                      "group_within_grad_l2": [
                        3.931335757678527,
                        1.727265875683135,
                        4.426378681623594,
                        2.542647430355182
                      ],
                      "head_grad_cos": [
                        0.10316554453783473,
                        0.30101802334958905,
                        0.023333785025177897
                      ],
                      "loss_by_route": [
                        1.2309844493865967,
                        1.293910026550293,
                        1.1637697219848633,
                        1.2010443210601807
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.012292530853301287,
                        0.014267839025706053,
                        0.013570377079304308,
                        0.012532548047602177
                      ]
                    },
                    {
                      "affine_l2": [
                        4.861110687255859,
                        4.641465663909912,
                        2.414527654647827
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.9132686853408813,
                        0.8321687579154968,
                        0.6702616214752197
                      ],
                      "group_within_grad_l2": [
                        7.636283208539071,
                        1.3770160080798195,
                        6.901755570268341,
                        1.4908684887365784
                      ],
                      "head_grad_cos": [
                        0.13176247234232608,
                        0.27752606637478117,
                        0.19773791446139274
                      ],
                      "loss_by_route": [
                        0.840640664100647,
                        0.9968280792236328,
                        0.8640518188476562,
                        1.070094108581543
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012562317308038473,
                        0.014997868674981873,
                        0.012839843984693289,
                        0.012915692059323192
                      ]
                    },
                    {
                      "affine_l2": [
                        6.273986339569092,
                        6.242912769317627,
                        3.762855291366577
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.8677156567573547,
                        0.8009006977081299,
                        0.7310078144073486
                      ],
                      "group_within_grad_l2": [
                        5.589815917304523,
                        1.0423050896347594,
                        9.544678809832101,
                        1.2002204401130865
                      ],
                      "head_grad_cos": [
                        0.3438324600366708,
                        0.3549679442212634,
                        0.13252254408172076
                      ],
                      "loss_by_route": [
                        0.6836205720901489,
                        0.7738155126571655,
                        0.7836931943893433,
                        0.8034842014312744
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014416528400033712,
                        0.014179431484080851,
                        0.014993368778959848,
                        0.013306953012943268
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed6-outer3": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9225925207138062,
                        0.4973829686641693,
                        0.37567201256752014
                      ],
                      "group_within_grad_l2": [
                        3.9048271651759006,
                        1.9224195964710278,
                        5.5725920591841644,
                        1.8803942836881566
                      ],
                      "head_grad_cos": [
                        0.15312750739464848,
                        0.371426720525151,
                        -0.058134276408039864
                      ],
                      "loss_by_route": [
                        1.3890279531478882,
                        1.3953008651733398,
                        1.378015160560608,
                        1.4840734004974365
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010669054929167032,
                        0.011238651582971215,
                        0.009574993513524532,
                        0.009943944634869695
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6229453086853027,
                        0.5066606998443604,
                        0.3490460216999054
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.0888680219650269,
                        0.5839700698852539,
                        0.47309136390686035
                      ],
                      "group_within_grad_l2": [
                        3.9601620855362523,
                        1.7577745820700845,
                        5.285970112082028,
                        2.32530952424687
                      ],
                      "head_grad_cos": [
                        0.12799008834192946,
                        0.28893618546853683,
                        -0.024918029666087423
                      ],
                      "loss_by_route": [
                        1.1815389394760132,
                        1.2334473133087158,
                        1.1763821840286255,
                        1.215682029724121
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.014041871472727507,
                        0.012820671778172255,
                        0.012400565203279257,
                        0.012199955177493393
                      ]
                    },
                    {
                      "affine_l2": [
                        5.132133483886719,
                        4.125549793243408,
                        2.767730236053467
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.824681282043457,
                        0.7346789240837097,
                        0.6573784351348877
                      ],
                      "group_within_grad_l2": [
                        13.633154281190818,
                        1.3609860136889866,
                        6.758963894927084,
                        1.221475530121937
                      ],
                      "head_grad_cos": [
                        0.23112303744461382,
                        0.2903981915734079,
                        0.11272928664525886
                      ],
                      "loss_by_route": [
                        0.8137825727462769,
                        0.8532000184059143,
                        0.7756539583206177,
                        0.9312908053398132
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011907103005796671,
                        0.014084128837566823,
                        0.012615355313755572,
                        0.015514587556026527
                      ]
                    },
                    {
                      "affine_l2": [
                        6.583677768707275,
                        5.248386859893799,
                        4.3099470138549805
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.8447547554969788,
                        0.744500458240509,
                        0.7674878239631653
                      ],
                      "group_within_grad_l2": [
                        5.394526858840684,
                        0.9962546939652582,
                        10.434916355272549,
                        1.1599859596209174
                      ],
                      "head_grad_cos": [
                        0.20311426418926487,
                        0.2362779152597655,
                        0.06736786693269434
                      ],
                      "loss_by_route": [
                        0.6119770407676697,
                        0.7889053821563721,
                        0.6214709281921387,
                        0.7785515189170837
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01559648955026205,
                        0.01479752795813738,
                        0.01523508431364462,
                        0.015620776975993067
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed6-outer4": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9269362092018127,
                        0.4969273507595062,
                        0.37242791056632996
                      ],
                      "group_within_grad_l2": [
                        4.1087593772559465,
                        1.865685817741136,
                        5.717793805245486,
                        1.8573439523592743
                      ],
                      "head_grad_cos": [
                        0.13713548212059365,
                        0.36133573935543195,
                        -0.0850563442437608
                      ],
                      "loss_by_route": [
                        1.3904385566711426,
                        1.398219108581543,
                        1.3795299530029297,
                        1.4813456535339355
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010671199299395084,
                        0.011245339177548885,
                        0.009582814760506153,
                        0.009952581720426679
                      ]
                    },
                    {
                      "affine_l2": [
                        0.620823323726654,
                        0.5578044652938843,
                        0.32918837666511536
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.053154468536377,
                        0.5614675283432007,
                        0.4171748459339142
                      ],
                      "group_within_grad_l2": [
                        4.305172744741364,
                        1.73591363966948,
                        4.58989938871745,
                        2.6383652651549263
                      ],
                      "head_grad_cos": [
                        0.24722324460830147,
                        0.3734877574384697,
                        0.051387750522578636
                      ],
                      "loss_by_route": [
                        1.1496152877807617,
                        1.2356953620910645,
                        1.1334487199783325,
                        1.1899268627166748
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.0134199935127981,
                        0.014303126721642911,
                        0.012469194829463959,
                        0.013338836841285229
                      ]
                    },
                    {
                      "affine_l2": [
                        4.940457820892334,
                        4.242744445800781,
                        2.6090924739837646
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.854732871055603,
                        0.7533029317855835,
                        0.6415149569511414
                      ],
                      "group_within_grad_l2": [
                        9.70780588969687,
                        1.3407244531411668,
                        6.102472846810656,
                        1.1976773660002746
                      ],
                      "head_grad_cos": [
                        0.19702905979439064,
                        0.23378086154279493,
                        0.06703566197562501
                      ],
                      "loss_by_route": [
                        0.8415799736976624,
                        0.8204735517501831,
                        0.8920333385467529,
                        0.9770867824554443
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014473908879153896,
                        0.014783044309297111,
                        0.013442320821923204,
                        0.014505538041703403
                      ]
                    },
                    {
                      "affine_l2": [
                        6.351468563079834,
                        5.6144232749938965,
                        4.123575210571289
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.8415259122848511,
                        0.7038065791130066,
                        0.754120945930481
                      ],
                      "group_within_grad_l2": [
                        4.714600750157637,
                        1.0093194216504384,
                        11.024260444529569,
                        0.8630025648540168
                      ],
                      "head_grad_cos": [
                        0.12319331111368481,
                        0.2061777201569705,
                        -0.02725567155753446
                      ],
                      "loss_by_route": [
                        0.6497096419334412,
                        0.715415358543396,
                        0.6665347814559937,
                        0.7319914698600769
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015110770182218403,
                        0.015410840151048433,
                        0.014775939635001123,
                        0.01557806134223938
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed6-outer5": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9304338097572327,
                        0.4872407913208008,
                        0.37575533986091614
                      ],
                      "group_within_grad_l2": [
                        4.241973684767644,
                        1.7516648476882675,
                        5.439442832884662,
                        1.7672624751938204
                      ],
                      "head_grad_cos": [
                        0.12309332919428916,
                        0.3503070711235209,
                        -0.11779059534566524
                      ],
                      "loss_by_route": [
                        1.3845994472503662,
                        1.4063775539398193,
                        1.3796941041946411,
                        1.4703367948532104
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.010755515191704035,
                        0.011305723339319229,
                        0.009077863534912467,
                        0.009901558747515082
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7025176882743835,
                        0.5665341019630432,
                        0.29837051033973694
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.0739792585372925,
                        0.5690957903862,
                        0.5014872550964355
                      ],
                      "group_within_grad_l2": [
                        4.652421920700864,
                        1.9009426125253723,
                        4.910924121570452,
                        3.055561902787232
                      ],
                      "head_grad_cos": [
                        0.26055077432254253,
                        0.4116261508013096,
                        0.2697539546534164
                      ],
                      "loss_by_route": [
                        1.1588363647460938,
                        1.210587978363037,
                        1.1915994882583618,
                        1.1787346601486206
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011809638934209943,
                        0.013055405870545655,
                        0.012958843261003494,
                        0.013927932639489882
                      ]
                    },
                    {
                      "affine_l2": [
                        6.072389602661133,
                        4.8897624015808105,
                        2.65517258644104
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.8612377047538757,
                        0.7685557007789612,
                        0.701910138130188
                      ],
                      "group_within_grad_l2": [
                        12.014198005866588,
                        1.247320908051839,
                        4.941388157652852,
                        1.2375971788936801
                      ],
                      "head_grad_cos": [
                        0.20204898227878665,
                        0.11151702712882729,
                        0.17400201460991738
                      ],
                      "loss_by_route": [
                        0.7309093475341797,
                        0.8237711191177368,
                        0.8021625280380249,
                        0.9237245321273804
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014430223440285772,
                        0.012776501243934035,
                        0.013189197808969766,
                        0.015508811018662527
                      ]
                    },
                    {
                      "affine_l2": [
                        7.68604040145874,
                        6.625758647918701,
                        3.9847230911254883
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.8220736384391785,
                        0.7197551131248474,
                        0.7681551575660706
                      ],
                      "group_within_grad_l2": [
                        6.644874663273613,
                        1.0715115886417375,
                        8.35570689572854,
                        0.9546739837745406
                      ],
                      "head_grad_cos": [
                        0.2322213163169617,
                        0.15397939590164833,
                        0.011244213046317605
                      ],
                      "loss_by_route": [
                        0.5575329661369324,
                        0.6609059572219849,
                        0.6288956999778748,
                        0.7266634702682495
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015326546064898139,
                        0.01509813277516514,
                        0.013592945761047304,
                        0.01562245306558907
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed6-outer6": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9207320809364319,
                        0.4997577667236328,
                        0.3753167986869812
                      ],
                      "group_within_grad_l2": [
                        4.211989755475676,
                        1.9970958429068113,
                        5.908313110263468,
                        1.7536083298055414
                      ],
                      "head_grad_cos": [
                        0.14200792987302077,
                        0.3809008144509659,
                        -0.07688129911779992
                      ],
                      "loss_by_route": [
                        1.3846588134765625,
                        1.4085233211517334,
                        1.3782191276550293,
                        1.4712786674499512
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011119993519969285,
                        0.01127140992321074,
                        0.009310349356383085,
                        0.009976642671972513
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6829080581665039,
                        0.5243982076644897,
                        0.32079052925109863
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.0693038702011108,
                        0.5753995180130005,
                        0.40979278087615967
                      ],
                      "group_within_grad_l2": [
                        3.9133537472171565,
                        1.8852372632066652,
                        4.306519255336277,
                        2.579273734568229
                      ],
                      "head_grad_cos": [
                        0.25954924560636855,
                        0.36918272247596245,
                        0.2557289919440146
                      ],
                      "loss_by_route": [
                        1.115155577659607,
                        1.1648564338684082,
                        1.1670175790786743,
                        1.164982557296753
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01249298790935427,
                        0.013660235388670117,
                        0.01226912485435605,
                        0.012820441101212054
                      ]
                    },
                    {
                      "affine_l2": [
                        4.837520122528076,
                        3.9705209732055664,
                        2.4204037189483643
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.7948229312896729,
                        0.7167128324508667,
                        0.695652186870575
                      ],
                      "group_within_grad_l2": [
                        9.566494807969715,
                        1.4308102423579947,
                        5.042727062915068,
                        1.1314118693038484
                      ],
                      "head_grad_cos": [
                        0.18139428567673788,
                        0.21975189506756762,
                        0.05908715094308614
                      ],
                      "loss_by_route": [
                        0.8730190992355347,
                        0.9582753777503967,
                        0.870816171169281,
                        0.9519423246383667
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.015353282913565636,
                        0.015485423187783454,
                        0.015556507285509724,
                        0.015435892157256603
                      ]
                    },
                    {
                      "affine_l2": [
                        5.643862247467041,
                        5.419772624969482,
                        3.6674444675445557
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.7318112850189209,
                        0.7306528687477112,
                        0.7528918385505676
                      ],
                      "group_within_grad_l2": [
                        5.894325886338673,
                        1.0214277686631281,
                        8.047525321930314,
                        1.2826821285394325
                      ],
                      "head_grad_cos": [
                        0.2725940241120637,
                        0.2262974174380294,
                        0.07759011788430914
                      ],
                      "loss_by_route": [
                        0.7418062686920166,
                        0.8883031606674194,
                        0.8295960426330566,
                        0.9663337469100952
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015076307579874992,
                        0.015140651958063245,
                        0.015308680420275778,
                        0.015450902108568698
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed6-outer7": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9325749278068542,
                        0.507468581199646,
                        0.37765297293663025
                      ],
                      "group_within_grad_l2": [
                        4.526329928945471,
                        2.221895154609868,
                        6.23032273965148,
                        1.7942003749145987
                      ],
                      "head_grad_cos": [
                        0.19510196093038934,
                        0.4068938644039109,
                        -0.050719980525570016
                      ],
                      "loss_by_route": [
                        1.3851118087768555,
                        1.405846357345581,
                        1.3836288452148438,
                        1.4742860794067383
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011190649005584419,
                        0.011343587189912796,
                        0.009340967983007431,
                        0.010017573367804289
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7134015560150146,
                        0.536810040473938,
                        0.33159101009368896
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.1231666803359985,
                        0.5946852564811707,
                        0.4043830633163452
                      ],
                      "group_within_grad_l2": [
                        3.6079798395871383,
                        1.624379174156724,
                        3.6879294427918485,
                        2.6516710904238696
                      ],
                      "head_grad_cos": [
                        0.14517604954872182,
                        0.29889588013407753,
                        0.29721512670446154
                      ],
                      "loss_by_route": [
                        1.120982050895691,
                        1.2512285709381104,
                        1.215660810470581,
                        1.1978367567062378
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.012636675033718348,
                        0.012388686824124306,
                        0.011279346887022257,
                        0.0133055429905653
                      ]
                    },
                    {
                      "affine_l2": [
                        5.945944309234619,
                        4.4895806312561035,
                        2.629666328430176
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.9743521213531494,
                        0.7675113081932068,
                        0.6819193363189697
                      ],
                      "group_within_grad_l2": [
                        7.659986681886359,
                        1.3090819027507543,
                        5.320881915551065,
                        1.2076460642122704
                      ],
                      "head_grad_cos": [
                        0.17689670800048757,
                        0.2194360005233914,
                        0.2249905874572901
                      ],
                      "loss_by_route": [
                        0.8142856359481812,
                        0.8917831182479858,
                        0.8269738554954529,
                        0.9977295994758606
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015530616976320744,
                        0.015518360374699114,
                        0.015432027168571949,
                        0.015029533999040723
                      ]
                    },
                    {
                      "affine_l2": [
                        7.665991306304932,
                        5.877959728240967,
                        3.853149652481079
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.9378629326820374,
                        0.7866715788841248,
                        0.7553504705429077
                      ],
                      "group_within_grad_l2": [
                        7.0295135719795265,
                        1.0157464782499768,
                        16.053713892169878,
                        1.0789356613811512
                      ],
                      "head_grad_cos": [
                        0.14768555523929938,
                        0.3013297591399181,
                        0.12380644762545145
                      ],
                      "loss_by_route": [
                        0.7742341756820679,
                        0.8150941133499146,
                        0.838943362236023,
                        1.080836534500122
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.015603684345819602,
                        0.014882643474265933,
                        0.015479691515793093,
                        0.01561888528522104
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed6-outer8": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.96478670835495,
                        0.510773777961731,
                        0.3935331106185913
                      ],
                      "group_within_grad_l2": [
                        4.657111895508018,
                        2.062091232381803,
                        7.312399220310964,
                        1.7215757701730394
                      ],
                      "head_grad_cos": [
                        0.15251171990713772,
                        0.3505055351528729,
                        -0.02479159024383218
                      ],
                      "loss_by_route": [
                        1.3709685802459717,
                        1.3963603973388672,
                        1.3900222778320312,
                        1.4695782661437988
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.011354095302522182,
                        0.011693238280713558,
                        0.009572845883667469,
                        0.011233057826757431
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8397685885429382,
                        0.6871161460876465,
                        0.2931486964225769
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.1712596416473389,
                        0.6485438346862793,
                        0.4441830515861511
                      ],
                      "group_within_grad_l2": [
                        3.047952457705014,
                        1.3935009453614227,
                        4.170968576557142,
                        2.350528039855049
                      ],
                      "head_grad_cos": [
                        0.09403117135759388,
                        0.2825812464747759,
                        0.24663306698906962
                      ],
                      "loss_by_route": [
                        1.1915466785430908,
                        1.302154541015625,
                        1.2749650478363037,
                        1.1895318031311035
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.012140556471422315,
                        0.012131668743677437,
                        0.011510228272527456,
                        0.013340936042368412
                      ]
                    },
                    {
                      "affine_l2": [
                        5.9394683837890625,
                        4.666872978210449,
                        2.334418773651123
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        1.004385232925415,
                        0.8604648113250732,
                        0.7067224979400635
                      ],
                      "group_within_grad_l2": [
                        4.447660989507411,
                        1.2146098944702517,
                        5.99404897397183,
                        1.1713202266449976
                      ],
                      "head_grad_cos": [
                        0.14623165413809378,
                        0.19783325388341141,
                        0.2670121830276495
                      ],
                      "loss_by_route": [
                        0.8141754865646362,
                        0.9084129333496094,
                        0.7617237567901611,
                        0.816453754901886
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.014498660108074546,
                        0.015454457010491751,
                        0.012810397893190384,
                        0.014982821376179345
                      ]
                    },
                    {
                      "affine_l2": [
                        6.954075336456299,
                        6.065448760986328,
                        3.714919328689575
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.9357380270957947,
                        0.8627786636352539,
                        0.741678774356842
                      ],
                      "group_within_grad_l2": [
                        4.9495263177103075,
                        0.8024766456643637,
                        14.286470289268728,
                        1.2600012585709206
                      ],
                      "head_grad_cos": [
                        0.17449753817514813,
                        0.20214809144028634,
                        0.12283950823474968
                      ],
                      "loss_by_route": [
                        0.7178847789764404,
                        0.9159882664680481,
                        0.8892126083374023,
                        0.7920669317245483
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.011962363434577128,
                        0.014304355601780117,
                        0.013859509956091642,
                        0.012777760624885559
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed7-outer0": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.8974981904029846,
                        0.44727832078933716,
                        0.35494956374168396
                      ],
                      "group_within_grad_l2": [
                        4.390186219342648,
                        2.803738064525483,
                        5.540088124926137,
                        2.3662787947455226
                      ],
                      "head_grad_cos": [
                        0.2963580324099321,
                        0.44895056470082473,
                        0.370136478723001
                      ],
                      "loss_by_route": [
                        1.4219756126403809,
                        1.4214303493499756,
                        1.4637694358825684,
                        1.4178659915924072
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.011235540499910712,
                        0.01033557578921318,
                        0.011033151997253299,
                        0.009847291745245457
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7820228338241577,
                        0.5756537318229675,
                        0.3367047905921936
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.0096104145050049,
                        0.6035345792770386,
                        0.46278882026672363
                      ],
                      "group_within_grad_l2": [
                        2.914542746425645,
                        1.5761151310162371,
                        3.8689111035201846,
                        1.9227548861704356
                      ],
                      "head_grad_cos": [
                        -0.021968657211135088,
                        0.26289351909532127,
                        0.12935449592995968
                      ],
                      "loss_by_route": [
                        1.1475101709365845,
                        1.2115001678466797,
                        1.1436436176300049,
                        1.2191646099090576
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010622747708112001,
                        0.010838236659765244,
                        0.011216333834454417,
                        0.0122340148082003
                      ]
                    },
                    {
                      "affine_l2": [
                        6.539787769317627,
                        4.79180908203125,
                        2.955331802368164
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.9537518620491028,
                        0.8017252087593079,
                        0.6500726938247681
                      ],
                      "group_within_grad_l2": [
                        5.007291187028858,
                        1.408551511282442,
                        5.7422246696136,
                        1.313153036781251
                      ],
                      "head_grad_cos": [
                        0.13531499308866815,
                        0.20310022908376463,
                        0.3729966178135642
                      ],
                      "loss_by_route": [
                        0.6928480863571167,
                        0.6887256503105164,
                        0.7649731040000916,
                        0.8236371278762817
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013566338806413114,
                        0.01102078310213983,
                        0.014403857040633739,
                        0.012896666768938303
                      ]
                    },
                    {
                      "affine_l2": [
                        8.167869567871094,
                        6.66565465927124,
                        4.716464996337891
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.9536975622177124,
                        0.7333766222000122,
                        0.7316267490386963
                      ],
                      "group_within_grad_l2": [
                        5.061834871654931,
                        1.0424681002119622,
                        8.563373852219472,
                        1.0907710216511595
                      ],
                      "head_grad_cos": [
                        0.19942999072727974,
                        0.24044639290660158,
                        0.2927867194187692
                      ],
                      "loss_by_route": [
                        0.7140063047409058,
                        0.8345999717712402,
                        0.8631417751312256,
                        0.8688470125198364
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.014596078442991711,
                        0.014293967497906124,
                        0.013516722479835153,
                        0.015211842954158783
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed7-outer1": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.8961988687515259,
                        0.44710639119148254,
                        0.35531356930732727
                      ],
                      "group_within_grad_l2": [
                        4.605675618826096,
                        2.9767071973326154,
                        5.393053338887618,
                        2.572132849935352
                      ],
                      "head_grad_cos": [
                        0.34586139585876685,
                        0.4889819268531122,
                        0.4222368559625169
                      ],
                      "loss_by_route": [
                        1.434046983718872,
                        1.4251062870025635,
                        1.4683843851089478,
                        1.4230155944824219
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011152968276292086,
                        0.0102642010897398,
                        0.010985134402289987,
                        0.009805012959986925
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6385403871536255,
                        0.4938751459121704,
                        0.3028230667114258
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.9699091911315918,
                        0.5856463313102722,
                        0.5035801529884338
                      ],
                      "group_within_grad_l2": [
                        3.394100697941206,
                        1.5872028050821558,
                        3.423712192959849,
                        1.7759966608439592
                      ],
                      "head_grad_cos": [
                        -0.052646173924423896,
                        0.2341181714626545,
                        0.1679361923160702
                      ],
                      "loss_by_route": [
                        1.0838909149169922,
                        1.136683464050293,
                        1.0823698043823242,
                        1.1600261926651
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010922319255769253,
                        0.012783365091308951,
                        0.012324522715061903,
                        0.012323135160841048
                      ]
                    },
                    {
                      "affine_l2": [
                        5.758394718170166,
                        4.779062271118164,
                        2.4707891941070557
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.8486391305923462,
                        0.7465181946754456,
                        0.6814903616905212
                      ],
                      "group_within_grad_l2": [
                        5.455784526709095,
                        0.993003201731878,
                        7.763160890570464,
                        1.6950746711261495
                      ],
                      "head_grad_cos": [
                        0.2829767559998875,
                        0.33538826918698245,
                        0.4042641575881495
                      ],
                      "loss_by_route": [
                        0.6433827877044678,
                        0.6896231770515442,
                        0.5900522470474243,
                        0.775949239730835
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.010325862211175263,
                        0.01471125521764896,
                        0.011788820149376988,
                        0.011233312252443284
                      ]
                    },
                    {
                      "affine_l2": [
                        7.226275444030762,
                        6.431701183319092,
                        4.105830669403076
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.8779401779174805,
                        0.6843002438545227,
                        0.7370131015777588
                      ],
                      "group_within_grad_l2": [
                        6.184705178119938,
                        1.0242763675627793,
                        6.722590132800081,
                        0.9517909830081418
                      ],
                      "head_grad_cos": [
                        0.25858683750926353,
                        0.1988142509868291,
                        0.2254786670679243
                      ],
                      "loss_by_route": [
                        0.7499165534973145,
                        0.6704350709915161,
                        0.724185585975647,
                        0.81636643409729
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015537507235421799,
                        0.012429673697624821,
                        0.01388414780376479,
                        0.015068800188601017
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed7-outer2": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.8858272433280945,
                        0.4490108788013458,
                        0.3578788638114929
                      ],
                      "group_within_grad_l2": [
                        4.601683008342626,
                        2.817307805180101,
                        5.405022213568965,
                        2.616634854805034
                      ],
                      "head_grad_cos": [
                        0.3376320313842973,
                        0.4724770863365911,
                        0.39691691541236995
                      ],
                      "loss_by_route": [
                        1.440030813217163,
                        1.420017957687378,
                        1.4744946956634521,
                        1.4295600652694702
                      ],
                      "reconstructed_loss_error": 9.5367431640625e-07,
                      "route_common_abs": [
                        0.011196563951671124,
                        0.01026909938082099,
                        0.011040597455576062,
                        0.009834262542426586
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7278029322624207,
                        0.5291618704795837,
                        0.3279629051685333
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.0326029062271118,
                        0.6170101761817932,
                        0.5096749067306519
                      ],
                      "group_within_grad_l2": [
                        3.7438908962310857,
                        1.4559570465441523,
                        3.521678157216839,
                        1.7612806352704404
                      ],
                      "head_grad_cos": [
                        -0.04909250181526169,
                        0.20262633899945653,
                        0.16299169098397337
                      ],
                      "loss_by_route": [
                        1.1088042259216309,
                        1.192131519317627,
                        1.123655080795288,
                        1.1520355939865112
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.009898490039631724,
                        0.011825464316643775,
                        0.011321570724248886,
                        0.01129567390307784
                      ]
                    },
                    {
                      "affine_l2": [
                        6.183165073394775,
                        5.201992511749268,
                        2.9237172603607178
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.9554398655891418,
                        0.842854380607605,
                        0.7046092748641968
                      ],
                      "group_within_grad_l2": [
                        6.110760914059227,
                        1.103461646822423,
                        6.36630283902753,
                        1.4063085029083024
                      ],
                      "head_grad_cos": [
                        0.11910737778947399,
                        0.21246579411489874,
                        0.22784490692970882
                      ],
                      "loss_by_route": [
                        0.7377209663391113,
                        0.8814895749092102,
                        0.8464837074279785,
                        0.8828359246253967
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01273014023900032,
                        0.014594949374441057,
                        0.014758439268916845,
                        0.01237503660377115
                      ]
                    },
                    {
                      "affine_l2": [
                        7.589379787445068,
                        6.606637477874756,
                        4.0627875328063965
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.9702249765396118,
                        0.7642994523048401,
                        0.7467832565307617
             
```
