# State 阅读分段 9

完整脱敏文件：`ai4s/programs/mvcnet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`093ed5a398310d9e5becd942186041c51e388fb87d426b0459019f9b9c783d1f`。UTF-8 字节范围：[4000000, 4500000) / 32954666。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
: 0.001,
                      "train_acc": 0.7051630434782609,
                      "train_loss": 3.272270391727316,
                      "val_acc": 0.7122844827586207,
                      "val_ce_original": 0.7606762707233429,
                      "val_ce_sample_weighted": 0.7707168470168936
                    },
                    "selected_epoch": 97,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed7-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.376930522918702,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5132336956521739,
                        "train_loss": 4.604836352940263,
                        "val_acc": 0.5695043103448276,
                        "val_ce_original": 1.0897213558355967,
                        "val_ce_sample_weighted": 1.0957326981528053
                      },
                      "11-20": {
                        "gradient_l2": 14.11424970626831,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6271467391304348,
                        "train_loss": 3.9081085250295446,
                        "val_acc": 0.6617456896551723,
                        "val_ce_original": 0.907338902950287,
                        "val_ce_sample_weighted": 0.9170987384072667
                      },
                      "21-30": {
                        "gradient_l2": 15.320033931732178,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6579347826086956,
                        "train_loss": 3.6561010738898974,
                        "val_acc": 0.6928879310344828,
                        "val_ce_original": 0.833729389111201,
                        "val_ce_sample_weighted": 0.8449709573696399
                      },
                      "81-90": {
                        "gradient_l2": 15.492419147491455,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7291576086956523,
                        "train_loss": 3.1006489186451356,
                        "val_acc": 0.7442887931034482,
                        "val_ce_original": 0.7162608991066615,
                        "val_ce_sample_weighted": 0.7267476021215834
                      },
                      "91-100": {
                        "gradient_l2": 15.537198925018311,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.729266304347826,
                        "train_loss": 3.0650905814664116,
                        "val_acc": 0.7461206896551724,
                        "val_ce_original": 0.7107417958974838,
                        "val_ce_sample_weighted": 0.7211709287659874
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.790865898132324,
                      "learning_rate": 0.001,
                      "train_acc": 0.7317934782608696,
                      "train_loss": 3.056170130598134,
                      "val_acc": 0.7586206896551724,
                      "val_ce_original": 0.6967814445495606,
                      "val_ce_sample_weighted": 0.7084349280801313
                    },
                    "selected_epoch": 87,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed7-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.541718435287475,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.46847826086956523,
                        "train_loss": 4.827355026787724,
                        "val_acc": 0.5266163793103449,
                        "val_ce_original": 1.1420882093906402,
                        "val_ce_sample_weighted": 1.1482883864435656
                      },
                      "11-20": {
                        "gradient_l2": 14.13817319869995,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.572445652173913,
                        "train_loss": 4.219421240790137,
                        "val_acc": 0.6196120689655171,
                        "val_ce_original": 0.9762897380193074,
                        "val_ce_sample_weighted": 0.9881764494139572
                      },
                      "21-30": {
                        "gradient_l2": 14.270369052886963,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6110597826086956,
                        "train_loss": 3.9574797050706274,
                        "val_acc": 0.6439655172413793,
                        "val_ce_original": 0.9097272904713949,
                        "val_ce_sample_weighted": 0.9230626126815533
                      },
                      "81-90": {
                        "gradient_l2": 16.087662792205812,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6838586956521739,
                        "train_loss": 3.4056649610914027,
                        "val_acc": 0.6891163793103448,
                        "val_ce_original": 0.7900966989994049,
                        "val_ce_sample_weighted": 0.803114955589689
                      },
                      "91-100": {
                        "gradient_l2": 16.11263017654419,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6902445652173912,
                        "train_loss": 3.361465521516471,
                        "val_acc": 0.6924568965517242,
                        "val_ce_original": 0.7884204043944677,
                        "val_ce_sample_weighted": 0.8010939100693012
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.703713417053223,
                      "learning_rate": 0.001,
                      "train_acc": 0.6918478260869565,
                      "train_loss": 3.356511555869004,
                      "val_acc": 0.7068965517241379,
                      "val_ce_original": 0.7890249768892924,
                      "val_ce_sample_weighted": 0.8036951042454819
                    },
                    "selected_epoch": 97,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed7-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.003322744369507,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5078260869565218,
                        "train_loss": 4.635639643258062,
                        "val_acc": 0.5607758620689656,
                        "val_ce_original": 1.1000297470887501,
                        "val_ce_sample_weighted": 1.1056963499250083
                      },
                      "11-20": {
                        "gradient_l2": 15.806361103057862,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.621304347826087,
                        "train_loss": 3.9312428975927416,
                        "val_acc": 0.6492456896551724,
                        "val_ce_original": 0.9102868433793386,
                        "val_ce_sample_weighted": 0.9206166974429426
                      },
                      "21-30": {
                        "gradient_l2": 14.677871227264404,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6546739130434783,
                        "train_loss": 3.689752875936442,
                        "val_acc": 0.6723060344827587,
                        "val_ce_original": 0.8489969710508982,
                        "val_ce_sample_weighted": 0.8595251125508341
                      },
                      "81-90": {
                        "gradient_l2": 15.746399879455566,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7150271739130434,
                        "train_loss": 3.2076725445944687,
                        "val_acc": 0.7192887931034482,
                        "val_ce_original": 0.7428131794929504,
                        "val_ce_sample_weighted": 0.7530367719716039
                      },
                      "91-100": {
                        "gradient_l2": 16.185740184783935,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7194565217391304,
                        "train_loss": 3.1593951952868493,
                        "val_acc": 0.7228448275862068,
                        "val_ce_original": 0.7380773536364237,
                        "val_ce_sample_weighted": 0.7480532201199697
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.113382339477539,
                      "learning_rate": 0.001,
                      "train_acc": 0.7157608695652173,
                      "train_loss": 3.183004120300556,
                      "val_acc": 0.7316810344827587,
                      "val_ce_original": 0.7185525496800741,
                      "val_ce_sample_weighted": 0.729176494581946
                    },
                    "selected_epoch": 91,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed7-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.4411141872406,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5037228260869566,
                        "train_loss": 4.604845287882048,
                        "val_acc": 0.5619612068965518,
                        "val_ce_original": 1.0908738565444946,
                        "val_ce_sample_weighted": 1.097527384963529
                      },
                      "11-20": {
                        "gradient_l2": 15.051344394683838,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.61,
                        "train_loss": 3.9406128229766053,
                        "val_acc": 0.6526939655172413,
                        "val_ce_original": 0.912263335585594,
                        "val_ce_sample_weighted": 0.9237579632422019
                      },
                      "21-30": {
                        "gradient_l2": 14.133187007904052,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6437771739130435,
                        "train_loss": 3.7036759693047094,
                        "val_acc": 0.678771551724138,
                        "val_ce_original": 0.8544691906372707,
                        "val_ce_sample_weighted": 0.8651991948999207
                      },
                      "81-90": {
                        "gradient_l2": 15.83534288406372,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.711820652173913,
                        "train_loss": 3.175471053452328,
                        "val_acc": 0.7122844827586208,
                        "val_ce_original": 0.7486380799611408,
                        "val_ce_sample_weighted": 0.7591558907566399
                      },
                      "91-100": {
                        "gradient_l2": 16.87383403778076,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7174456521739131,
                        "train_loss": 3.1497734974170557,
                        "val_acc": 0.7162715517241379,
                        "val_ce_original": 0.7441167253255844,
                        "val_ce_sample_weighted": 0.7533749116905805
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.330196380615234,
                      "learning_rate": 0.001,
                      "train_acc": 0.7228260869565217,
                      "train_loss": 3.1608607933439057,
                      "val_acc": 0.7262931034482759,
                      "val_ce_original": 0.7323768178621928,
                      "val_ce_sample_weighted": 0.7443104612416235
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed7-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.688241767883301,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.511820652173913,
                        "train_loss": 4.595142624295991,
                        "val_acc": 0.5582974137931035,
                        "val_ce_original": 1.0830561407407127,
                        "val_ce_sample_weighted": 1.090137058290942
                      },
                      "11-20": {
                        "gradient_l2": 14.949593544006348,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.622961956521739,
                        "train_loss": 3.875883428392739,
                        "val_acc": 0.6563577586206895,
                        "val_ce_original": 0.8870345475276311,
                        "val_ce_sample_weighted": 0.8981891286784205
                      },
                      "21-30": {
                        "gradient_l2": 15.231304550170899,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6580434782608695,
                        "train_loss": 3.6151859719177772,
                        "val_acc": 0.6814655172413793,
                        "val_ce_original": 0.8184017652273177,
                        "val_ce_sample_weighted": 0.8290982981180323
                      },
                      "81-90": {
                        "gradient_l2": 17.251883125305177,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.728179347826087,
                        "train_loss": 3.055642710883042,
                        "val_acc": 0.7311422413793103,
                        "val_ce_original": 0.7015801072120667,
                        "val_ce_sample_weighted": 0.7122173855016971
                      },
                      "91-100": {
                        "gradient_l2": 17.882823848724364,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7333152173913043,
                        "train_loss": 3.000838240672802,
                        "val_acc": 0.7300646551724138,
                        "val_ce_original": 0.7014323672652244,
                        "val_ce_sample_weighted": 0.7118189251628416
                      }
                    },
                    "selected": {
                      "gradient_l2": 24.120655059814453,
                      "learning_rate": 0.001,
                      "train_acc": 0.7301630434782609,
                      "train_loss": 2.9889821266305856,
                      "val_acc": 0.7413793103448276,
                      "val_ce_original": 0.68629070520401,
                      "val_ce_sample_weighted": 0.6955908238887787
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed7-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.407523202896119,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.49654891304347826,
                        "train_loss": 4.655603997871794,
                        "val_acc": 0.538469827586207,
                        "val_ce_original": 1.1115432389577231,
                        "val_ce_sample_weighted": 1.1181695603091142
                      },
                      "11-20": {
                        "gradient_l2": 13.371572589874267,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6000271739130435,
                        "train_loss": 4.0396484165356075,
                        "val_acc": 0.6273706896551724,
                        "val_ce_original": 0.9548117637634277,
                        "val_ce_sample_weighted": 0.965651335798461
                      },
                      "21-30": {
                        "gradient_l2": 12.770951175689698,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6272826086956522,
                        "train_loss": 3.809866969338779,
                        "val_acc": 0.6573275862068966,
                        "val_ce_original": 0.8897520361344021,
                        "val_ce_sample_weighted": 0.9015794172369201
                      },
                      "81-90": {
                        "gradient_l2": 14.776490402221679,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6936956521739132,
                        "train_loss": 3.308308224431399,
                        "val_acc": 0.7011853448275861,
                        "val_ce_original": 0.7808681299289068,
                        "val_ce_sample_weighted": 0.7927492666861106
                      },
                      "91-100": {
                        "gradient_l2": 15.431391525268555,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6999184782608696,
                        "train_loss": 3.267018866127935,
                        "val_acc": 0.7023706896551725,
                        "val_ce_original": 0.7812046293417613,
                        "val_ce_sample_weighted": 0.7922753658787957
                      }
                    },
                    "selected": {
                      "gradient_l2": 10.361149787902832,
                      "learning_rate": 0.001,
                      "train_acc": 0.6921195652173913,
                      "train_loss": 3.3263294820127816,
                      "val_acc": 0.7101293103448276,
                      "val_ce_original": 0.7754218677679697,
                      "val_ce_sample_weighted": 0.7873284498165394
                    },
                    "selected_epoch": 79,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed7-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.161370277404785,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.47769021739130435,
                        "train_loss": 4.784909062961051,
                        "val_acc": 0.5276939655172415,
                        "val_ce_original": 1.1414329163233439,
                        "val_ce_sample_weighted": 1.1469627479027056
                      },
                      "11-20": {
                        "gradient_l2": 15.40991039276123,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5872010869565217,
                        "train_loss": 4.167113924848623,
                        "val_acc": 0.6232758620689655,
                        "val_ce_original": 0.9732436339060465,
                        "val_ce_sample_weighted": 0.9843711328917536
                      },
                      "21-30": {
                        "gradient_l2": 12.573433113098144,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6270380434782609,
                        "train_loss": 3.9232189116806824,
                        "val_acc": 0.6490301724137931,
                        "val_ce_original": 0.900645052989324,
                        "val_ce_sample_weighted": 0.9126991857742441
                      },
                      "81-90": {
                        "gradient_l2": 14.680568218231201,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6962228260869565,
                        "train_loss": 3.362063403787284,
                        "val_acc": 0.6878232758620689,
                        "val_ce_original": 0.7919223362207413,
                        "val_ce_sample_weighted": 0.8032898676806483
                      },
                      "91-100": {
                        "gradient_l2": 17.52857551574707,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6986413043478261,
                        "train_loss": 3.332181754194457,
                        "val_acc": 0.6915948275862068,
                        "val_ce_original": 0.7882403077681859,
                        "val_ce_sample_weighted": 0.799771804542377
                      }
                    },
                    "selected": {
                      "gradient_l2": 10.29886531829834,
                      "learning_rate": 0.001,
                      "train_acc": 0.6883152173913043,
                      "train_loss": 3.3855467130397927,
                      "val_acc": 0.7058189655172413,
                      "val_ce_original": 0.7874472002188365,
                      "val_ce_sample_weighted": 0.7980609793087532
                    },
                    "selected_epoch": 79,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed7-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.895290517807007,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4892663043478261,
                        "train_loss": 4.741994595116582,
                        "val_acc": 0.5329741379310345,
                        "val_ce_original": 1.1324675265947977,
                        "val_ce_sample_weighted": 1.1362507291908923
                      },
                      "11-20": {
                        "gradient_l2": 14.79050054550171,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5971467391304348,
                        "train_loss": 4.098089851593149,
                        "val_acc": 0.6145474137931035,
                        "val_ce_original": 0.9739495897293091,
                        "val_ce_sample_weighted": 0.981523848402089
                      },
                      "21-30": {
                        "gradient_l2": 14.244129753112793,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6275271739130434,
                        "train_loss": 3.870455928917589,
                        "val_acc": 0.638469827586207,
                        "val_ce_original": 0.92216411113739,
                        "val_ce_sample_weighted": 0.9310062739355811
                      },
                      "81-90": {
                        "gradient_l2": 14.061155891418457,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7002989130434782,
                        "train_loss": 3.302040566658152,
                        "val_acc": 0.6845905172413793,
                        "val_ce_original": 0.8075318729877472,
                        "val_ce_sample_weighted": 0.8201626251483786
                      },
                      "91-100": {
                        "gradient_l2": 15.038524341583251,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7032608695652174,
                        "train_loss": 3.2698441262902884,
                        "val_acc": 0.6869612068965518,
                        "val_ce_original": 0.7998091793060303,
                        "val_ce_sample_weighted": 0.8134084042803995
                      }
                    },
                    "selected": {
                      "gradient_l2": 23.95252227783203,
                      "learning_rate": 0.001,
                      "train_acc": 0.7065217391304348,
                      "train_loss": 3.294664872103724,
                      "val_acc": 0.6993534482758621,
                      "val_ce_original": 0.7925242940584819,
                      "val_ce_sample_weighted": 0.805737501588361
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed6-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 12.571070766448974,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.53,
                        "train_loss": 4.60742926268742,
                        "val_acc": 0.5923491379310345,
                        "val_ce_original": 1.0579733069737753,
                        "val_ce_sample_weighted": 1.0622395626429855
                      },
                      "11-20": {
                        "gradient_l2": 13.051318073272705,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6316032608695653,
                        "train_loss": 3.9286481454454623,
                        "val_acc": 0.6798491379310344,
                        "val_ce_original": 0.8663027866681418,
                        "val_ce_sample_weighted": 0.8727974009924921
                      },
                      "21-30": {
                        "gradient_l2": 16.728162479400634,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6604076086956521,
                        "train_loss": 3.678166559235803,
                        "val_acc": 0.7203663793103449,
                        "val_ce_original": 0.7942540979385375,
                        "val_ce_sample_weighted": 0.8024924959602027
                      },
                      "81-90": {
                        "gradient_l2": 16.681752586364745,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7257608695652175,
                        "train_loss": 3.1695219487979496,
                        "val_acc": 0.7592672413793103,
                        "val_ce_original": 0.6839775794744491,
                        "val_ce_sample_weighted": 0.6921049388318227
                      },
                      "91-100": {
                        "gradient_l2": 15.078531074523926,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7282880434782609,
                        "train_loss": 3.1198420717798427,
                        "val_acc": 0.7573275862068967,
                        "val_ce_original": 0.6834122854471207,
                        "val_ce_sample_weighted": 0.6919520929969589
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.150634765625,
                      "learning_rate": 0.001,
                      "train_acc": 0.7247282608695652,
                      "train_loss": 3.1263516442529085,
                      "val_acc": 0.7758620689655172,
                      "val_ce_original": 0.6666509648164113,
                      "val_ce_sample_weighted": 0.6743409068420015
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed6-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 12.411150455474854,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5539130434782609,
                        "train_loss": 4.460669890765486,
                        "val_acc": 0.6071120689655174,
                        "val_ce_original": 1.0231904451052347,
                        "val_ce_sample_weighted": 1.0255411978425653
                      },
                      "11-20": {
                        "gradient_l2": 14.128175354003906,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6622826086956521,
                        "train_loss": 3.6976266873293917,
                        "val_acc": 0.700323275862069,
                        "val_ce_original": 0.8201623284816743,
                        "val_ce_sample_weighted": 0.8246763136880151
                      },
                      "21-30": {
                        "gradient_l2": 15.950779819488526,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.691304347826087,
                        "train_loss": 3.4412341031534917,
                        "val_acc": 0.7284482758620691,
                        "val_ce_original": 0.7595229379336039,
                        "val_ce_sample_weighted": 0.7656373229520075
                      },
                      "81-90": {
                        "gradient_l2": 17.320349502563477,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7523369565217392,
                        "train_loss": 2.922359484639661,
                        "val_acc": 0.7657327586206898,
                        "val_ce_original": 0.6527485293149947,
                        "val_ce_sample_weighted": 0.6613368033335126
                      },
                      "91-100": {
                        "gradient_l2": 15.19582633972168,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7592119565217391,
                        "train_loss": 2.8654907240949825,
                        "val_acc": 0.7662715517241379,
                        "val_ce_original": 0.6490558987855911,
                        "val_ce_sample_weighted": 0.6576647646468261
                      }
                    },
                    "selected": {
                      "gradient_l2": 21.747594833374023,
                      "learning_rate": 0.001,
                      "train_acc": 0.7644021739130434,
                      "train_loss": 2.9077757596969604,
                      "val_acc": 0.7834051724137931,
                      "val_ce_original": 0.6432311614354451,
                      "val_ce_sample_weighted": 0.6506895361275509
                    },
                    "selected_epoch": 88,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed6-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.776896858215332,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5167934782608696,
                        "train_loss": 4.661624644542562,
                        "val_acc": 0.5775862068965518,
                        "val_ce_original": 1.0715030852953593,
                        "val_ce_sample_weighted": 1.0749528280619918
                      },
                      "11-20": {
                        "gradient_l2": 13.726680374145507,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6129347826086956,
                        "train_loss": 4.031074922249234,
                        "val_acc": 0.6662715517241378,
                        "val_ce_original": 0.8920437832673389,
                        "val_ce_sample_weighted": 0.8965812265872956
                      },
                      "21-30": {
                        "gradient_l2": 15.178467655181885,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6399184782608696,
                        "train_loss": 3.81024969569568,
                        "val_acc": 0.6976293103448277,
                        "val_ce_original": 0.8341284525394439,
                        "val_ce_sample_weighted": 0.8396287293269717
                      },
                      "81-90": {
                        "gradient_l2": 15.688904953002929,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7111141304347826,
                        "train_loss": 3.2659722595379264,
                        "val_acc": 0.747198275862069,
                        "val_ce_original": 0.7137874281406402,
                        "val_ce_sample_weighted": 0.7235829739735045
                      },
                      "91-100": {
                        "gradient_l2": 15.892889785766602,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7152173913043478,
                        "train_loss": 3.22019846151615,
                        "val_acc": 0.7512931034482758,
                        "val_ce_original": 0.7064512644211451,
                        "val_ce_sample_weighted": 0.7155688570491199
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.985553741455078,
                      "learning_rate": 0.001,
                      "train_acc": 0.7222826086956522,
                      "train_loss": 3.235817892798062,
                      "val_acc": 0.7640086206896551,
                      "val_ce_original": 0.6945654193560282,
                      "val_ce_sample_weighted": 0.7039759703751268
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed6-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 12.76634578704834,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5451358695652173,
                        "train_loss": 4.521511186813486,
                        "val_acc": 0.6044181034482758,
                        "val_ce_original": 1.0252357447147369,
                        "val_ce_sample_weighted": 1.0277459021272333
                      },
                      "11-20": {
                        "gradient_l2": 13.968117141723633,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6535326086956521,
                        "train_loss": 3.7851639069359875,
                        "val_acc": 0.7135775862068965,
                        "val_ce_original": 0.8154364327589672,
                        "val_ce_sample_weighted": 0.8201471803517177
                      },
                      "21-30": {
                        "gradient_l2": 17.215793323516845,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6765217391304347,
                        "train_loss": 3.538234725080687,
                        "val_acc": 0.7264008620689656,
                        "val_ce_original": 0.7627059990167617,
                        "val_ce_sample_weighted": 0.7679082609456162
                      },
                      "81-90": {
                        "gradient_l2": 18.837176418304445,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.733858695652174,
                        "train_loss": 3.0582473446582923,
                        "val_acc": 0.7614224137931034,
                        "val_ce_original": 0.6739506763219832,
                        "val_ce_sample_weighted": 0.6815336633345177
                      },
                      "91-100": {
                        "gradient_l2": 16.43016347885132,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7375815217391304,
                        "train_loss": 3.0197981711091666,
                        "val_acc": 0.758728448275862,
                        "val_ce_original": 0.6757730857531229,
                        "val_ce_sample_weighted": 0.6839983911349855
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.03343391418457,
                      "learning_rate": 0.001,
                      "train_acc": 0.7320652173913044,
                      "train_loss": 3.050303237191562,
                      "val_acc": 0.7737068965517241,
                      "val_ce_original": 0.6677210807800293,
                      "val_ce_sample_weighted": 0.6753846098636759
                    },
                    "selected_epoch": 85,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed6-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 12.594011163711547,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5408695652173912,
                        "train_loss": 4.49902282747729,
                        "val_acc": 0.6010775862068967,
                        "val_ce_original": 1.037464515765508,
                        "val_ce_sample_weighted": 1.0395911555865713
                      },
                      "11-20": {
                        "gradient_l2": 13.208037376403809,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6446739130434783,
                        "train_loss": 3.779121753676184,
                        "val_acc": 0.6965517241379311,
                        "val_ce_original": 0.8438127674659093,
                        "val_ce_sample_weighted": 0.8480612292371947
                      },
                      "21-30": {
                        "gradient_l2": 15.864303016662598,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6767391304347827,
                        "train_loss": 3.526607868589204,
                        "val_acc": 0.7209051724137931,
                        "val_ce_original": 0.7827327233552933,
                        "val_ce_sample_weighted": 0.7875368940419164
                      },
                      "81-90": {
                        "gradient_l2": 19.31672782897949,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7373641304347827,
                        "train_loss": 3.000124337755401,
                        "val_acc": 0.7540948275862068,
                        "val_ce_original": 0.6857188427448273,
                        "val_ce_sample_weighted": 0.6933250629696354
                      },
                      "91-100": {
                        "gradient_l2": 17.378078651428222,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7439130434782609,
                        "train_loss": 2.957556548200805,
                        "val_acc": 0.7540948275862069,
                        "val_ce_original": 0.6778568071126939,
                        "val_ce_sample_weighted": 0.685901421719584
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.19747543334961,
                      "learning_rate": 0.001,
                      "train_acc": 0.7497282608695652,
                      "train_loss": 2.948690891265869,
                      "val_acc": 0.7693965517241379,
                      "val_ce_original": 0.6603055000305176,
                      "val_ce_sample_weighted": 0.6690601768164799
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed6-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 12.259406471252442,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.541875,
                        "train_loss": 4.499612775342218,
                        "val_acc": 0.6129310344827588,
                        "val_ce_original": 1.0217767035961152,
                        "val_ce_sample_weighted": 1.026021856891698
                      },
                      "11-20": {
                        "gradient_l2": 14.77898588180542,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6533695652173913,
                        "train_loss": 3.730152054901781,
                        "val_acc": 0.7051724137931034,
                        "val_ce_original": 0.8073525647322338,
                        "val_ce_sample_weighted": 0.8136282160364349
                      },
                      "21-30": {
                        "gradient_l2": 19.1089807510376,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.687391304347826,
                        "train_loss": 3.4480448768056675,
                        "val_acc": 0.7321120689655173,
                        "val_ce_original": 0.7371297947565714,
                        "val_ce_sample_weighted": 0.7444983769079736
                      },
                      "81-90": {
                        "gradient_l2": 18.493125247955323,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7447010869565217,
                        "train_loss": 2.930947657289176,
                        "val_acc": 0.7741379310344828,
                        "val_ce_original": 0.6307394729057948,
                        "val_ce_sample_weighted": 0.6370565030081518
                      },
                      "91-100": {
                        "gradient_l2": 19.510408306121825,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7489130434782609,
                        "train_loss": 2.917957469512676,
                        "val_acc": 0.7739224137931034,
                        "val_ce_original": 0.6258425412575404,
                        "val_ce_sample_weighted": 0.6324826194294567
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.1599178314209,
                      "learning_rate": 0.001,
                      "train_acc": 0.7494565217391305,
                      "train_loss": 2.987462824788587,
                      "val_acc": 0.7887931034482759,
                      "val_ce_original": 0.6255716502666473,
                      "val_ce_sample_weighted": 0.6298726879317185
                    },
                    "selected_epoch": 77,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed6-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.597002601623535,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5326630434782608,
                        "train_loss": 4.557333180000042,
                        "val_acc": 0.5903017241379309,
                        "val_ce_original": 1.0557110464572905,
                        "val_ce_sample_weighted": 1.059819278018228
                      },
                      "11-20": {
                        "gradient_l2": 12.285238552093507,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6297826086956522,
                        "train_loss": 3.8974468412070435,
                        "val_acc": 0.684375,
                        "val_ce_original": 0.8740446213881174,
                        "val_ce_sample_weighted": 0.880162182347528
                      },
                      "21-30": {
                        "gradient_l2": 16.08066415786743,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6607608695652174,
                        "train_loss": 3.6684851445000746,
                        "val_acc": 0.7063577586206897,
                        "val_ce_original": 0.814766896367073,
                        "val_ce_sample_weighted": 0.8215108857072634
                      },
                      "81-90": {
                        "gradient_l2": 16.171733951568605,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7194565217391304,
                        "train_loss": 3.1560893075219516,
                        "val_acc": 0.7497844827586206,
                        "val_ce_original": 0.7108536817630131,
                        "val_ce_sample_weighted": 0.7193485245622437
                      },
                      "91-100": {
                        "gradient_l2": 16.516700649261473,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7255978260869566,
                        "train_loss": 3.1222371660429857,
                        "val_acc": 0.7473060344827586,
                        "val_ce_original": 0.7054922761519751,
                        "val_ce_sample_weighted": 0.714161846144446
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.158121109008789,
                      "learning_rate": 0.001,
                      "train_acc": 0.710054347826087,
                      "train_loss": 3.217910651502938,
                      "val_acc": 0.7650862068965517,
                      "val_ce_original": 0.7179312030474345,
                      "val_ce_sample_weighted": 0.724362498727338
                    },
                    "selected_epoch": 78,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed6-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.131544208526611,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5204347826086957,
                        "train_loss": 4.656557188773977,
                        "val_acc": 0.5737068965517242,
                        "val_ce_original": 1.0770776776472726,
                        "val_ce_sample_weighted": 1.0808301913327185
                      },
                      "11-20": {
                        "gradient_l2": 13.81871738433838,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6254347826086957,
                        "train_loss": 4.007063139718154,
                        "val_acc": 0.6698275862068964,
                        "val_ce_original": 0.893332001765569,
                        "val_ce_sample_weighted": 0.8974937502680154
                      },
                      "21-30": {
                        "gradient_l2": 17.509913539886476,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6550543478260871,
                        "train_loss": 3.7646389562508156,
                        "val_acc": 0.6942887931034483,
                        "val_ce_original": 0.8321422215302785,
                        "val_ce_sample_weighted": 0.8371200915040641
                      },
                      "81-90": {
                        "gradient_l2": 16.593114566802978,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.72,
                        "train_loss": 3.2338072102645348,
                        "val_acc": 0.7364224137931035,
                        "val_ce_original": 0.7274092251062394,
                        "val_ce_sample_weighted": 0.7346037756780098
                      },
                      "91-100": {
                        "gradient_l2": 17.018069362640382,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7222010869565217,
                        "train_loss": 3.197880508159769,
                        "val_acc": 0.7426724137931034,
                        "val_ce_original": 0.7156009564797083,
                        "val_ce_sample_weighted": 0.7232860665896844
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.3444881439209,
                      "learning_rate": 0.001,
                      "train_acc": 0.7171195652173913,
                      "train_loss": 3.2677091401198815,
                      "val_acc": 0.7521551724137931,
                      "val_ce_original": 0.7309428175290426,
                      "val_ce_sample_weighted": 0.7363628930058973
                    },
                    "selected_epoch": 79,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed6-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 12.135565662384034,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5185869565217391,
                        "train_loss": 4.674129143665576,
                        "val_acc": 0.584375,
                        "val_ce_original": 1.0644708450635274,
                        "val_ce_sample_weighted": 1.0677722043004527
                      },
                      "11-20": {
                        "gradient_l2": 13.61064863204956,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6257336956521738,
                        "train_loss": 3.98921499293426,
                        "val_acc": 0.6810344827586207,
                        "val_ce_original": 0.8694504487514495,
                        "val_ce_sample_weighted": 0.874799927966348
                      },
                      "21-30": {
                        "gradient_l2": 16.471344089508058,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6511956521739131,
                        "train_loss": 3.75163243885698,
                        "val_acc": 0.7039870689655172,
                        "val_ce_original": 0.8114139334360757,
                        "val_ce_sample_weighted": 0.815988544554546
                      },
                      "81-90": {
                        "gradient_l2": 17.98751916885376,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7187228260869565,
                        "train_loss": 3.1774338644126368,
                        "val_acc": 0.7529094827586207,
                        "val_ce_original": 0.6957378383477529,
                        "val_ce_sample_weighted": 0.7018505577383369
                      },
                      "91-100": {
                        "gradient_l2": 18.206842517852785,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7266304347826086,
                        "train_loss": 3.1361889099252633,
                        "val_acc": 0.7546336206896551,
                        "val_ce_original": 0.6864867097139359,
                        "val_ce_sample_weighted": 0.6925273925065994
                      }
                    },
                    "selected": {
                      "gradient_l2": 21.351179122924805,
                      "learning_rate": 0.001,
                      "train_acc": 0.7244565217391304,
                      "train_loss": 3.1498116789192987,
                      "val_acc": 0.7693965517241379,
                      "val_ce_original": 0.6694713989893596,
                      "val_ce_sample_weighted": 0.6754050624781641
                    },
                    "selected_epoch": 94,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed7-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 13.345025634765625,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5295652173913044,
                        "train_loss": 4.6204876052922215,
                        "val_acc": 0.562823275862069,
                        "val_ce_original": 1.0856544268131256,
                        "val_ce_sample_weighted": 1.0900026570106374
                      },
                      "11-20": {
                        "gradient_l2": 16.11362533569336,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6426086956521739,
                        "train_loss": 3.8970838670072885,
                        "val_acc": 0.6464439655172414,
                        "val_ce_original": 0.9036163526773452,
                        "val_ce_sample_weighted": 0.9143688890440711
                      },
                      "21-30": {
                        "gradient_l2": 17.6966233253479,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6686413043478262,
                        "train_loss": 3.6353841489758985,
                        "val_acc": 0.6689655172413793,
                        "val_ce_original": 0.8446613637606303,
                        "val_ce_sample_weighted": 0.8580234173043021
                      },
                      "81-90": {
                        "gradient_l2": 16.6255202293396,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7310597826086956,
                        "train_loss": 3.1285658429408896,
                        "val_acc": 0.7025862068965517,
                        "val_ce_original": 0.7615520097812017,
                        "val_ce_sample_weighted": 0.7751717189262652
                      },
                      "91-100": {
                        "gradient_l2": 16.641535472869872,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7327717391304348,
                        "train_loss": 3.0878554446943873,
                        "val_acc": 0.7082974137931034,
                        "val_ce_original": 0.7502452250321706,
                        "val_ce_sample_weighted": 0.76306058877501
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.398853302001953,
                      "learning_rate": 0.001,
                      "train_acc": 0.7198369565217392,
                      "train_loss": 3.1903829697904915,
                      "val_acc": 0.7230603448275862,
                      "val_ce_original": 0.7494013547897339,
                      "val_ce_sample_weighted": 0.7629221328373613
                    },
                    "selected_epoch": 69,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed7-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 13.121700811386109,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5470380434782609,
                        "train_loss": 4.493264468373924,
                        "val_acc": 0.5844827586206897,
                        "val_ce_original": 1.0534238505363465,
                        "val_ce_sample_weighted": 1.0565264455203351
                      },
                      "11-20": {
                        "gradient_l2": 16.45831356048584,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6590217391304348,
                        "train_loss": 3.720737322034507,
                        "val_acc": 0.6733836206896553,
                        "val_ce_original": 0.8582617431879044,
                        "val_ce_sample_weighted": 0.8662462689753235
                      },
                      "21-30": {
                        "gradient_l2": 18.057810688018797,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6933152173913043,
                        "train_loss": 3.419457050849651,
                        "val_acc": 0.7040948275862069,
                        "val_ce_original": 0.7886650345722834,
                        "val_ce_sample_weighted": 0.7985814311381044
                      },
                      "81-90": {
                        "gradient_l2": 17.770111560821533,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7574184782608696,
                        "train_loss": 2.874077996919895,
                        "val_acc": 0.747198275862069,
                        "val_ce_original": 0.6888294883569082,
                        "val_ce_sample_weighted": 0.698593043458873
                      },
                      "91-100": {
                        "gradient_l2": 16.66215877532959,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7626902173913044,
                        "train_loss": 2.848271712558023,
                        "val_acc": 0.7544181034482759,
                        "val_ce_original": 0.6752014730374019,
                        "val_ce_sample_weighted": 0.6841155461196242
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.03727912902832,
                      "learning_rate": 0.001,
                      "train_acc": 0.7641304347826087,
                      "train_loss": 2.8363883043157645,
                      "val_acc": 0.7650862068965517,
                      "val_ce_original": 0.6588032186031342,
                      "val_ce_sample_weighted": 0.6677429038902809
                    },
                    "selected_epoch": 96,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed7-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 12.546655750274658,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5150271739130435,
                        "train_loss": 4.680771013786052,
                        "val_acc": 0.5547413793103448,
                        "val_ce_original": 1.0964662516117096,
                        "val_ce_sample_weighted": 1.1006311597495244
                      },
                      "11-20": {
                        "gradient_l2": 16.652590656280516,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6222282608695651,
                        "train_loss": 4.008774537875735,
                        "val_acc": 0.6344827586206896,
                        "val_ce_original": 0.9220666797955831,
                        "val_ce_sample_weighted": 0.9313392752203447
                      },
                      "21-30": {
                        "gradient_l2": 16.5865309715271,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6544293478260871,
                        "train_loss": 3.747496314706474,
                        "val_acc": 0.6573275862068965,
                        "val_ce_original": 0.8630032211542129,
                        "val_ce_sample_weighted": 0.8755623085745448
                      },
                      "81-90": {
                        "gradient_l2": 16.864276695251466,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7210597826086957,
                        "train_loss": 3.2158447952106086,
                        "val_acc": 0.6920258620689657,
                        "val_ce_original": 0.7725977617502212,
                        "val_ce_sample_weighted": 0.7863263895799373
                      },
                      "91-100": {
                        "gradient_l2": 15.938736248016358,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7247010869565218,
                        "train_loss": 3.168393810453086,
                        "val_acc": 0.702478448275862,
                        "val_ce_original": 0.7604896529515583,
                        "val_ce_sample_weighted": 0.7736175166121845
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.667404174804688,
                      "learning_rate": 0.001,
                      "train_acc": 0.7271739130434782,
                      "train_loss": 3.15697678615307,
                      "val_acc": 0.7144396551724138,
                      "val_ce_original": 0.746108470360438,
                      "val_ce_sample_weighted": 0.7593927763659378
                    },
                    "selected_epoch": 96,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed7-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 14.349714469909667,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5489945652173913,
                        "train_loss": 4.474500632286071,
                        "val_acc": 0.5829741379310345,
                        "val_ce_original": 1.0540429476896922,
                        "val_ce_sample_weighted": 1.0574845178373928
                      },
                      "11-20": {
                        "gradient_l2": 21.764345264434816,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6603260869565217,
                        "train_loss": 3.747012328279429,
                        "val_acc": 0.6693965517241379,
                        "val_ce_original": 0.8636784489949545,
                        "val_ce_sample_weighted": 0.8723077862427152
                      },
                      "21-30": {
                        "gradient_l2": 19.116637134552,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6865489130434781,
                        "train_loss": 3.497591330265177,
                        "val_acc": 0.6864224137931034,
                        "val_ce_original": 0.8111917553345362,
                        "val_ce_sample_weighted": 0.8215841271753968
                      },
                      "81-90": {
                        "gradient_l2": 17.932246112823485,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7407065217391304,
                        "train_loss": 3.0185099511310973,
                        "val_acc": 0.7237068965517242,
                        "val_ce_original": 0.7227140293518703,
                        "val_ce_sample_weighted": 0.732703164322623
                      },
                      "91-100": {
                        "gradient_l2": 17.37841739654541,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7445380434782609,
                        "train_loss": 2.9760287284851072,
                        "val_acc": 0.7239224137931035,
                        "val_ce_original": 0.7233706426620483,
                        "val_ce_sample_weighted": 0.7326543858339047
                      }
                    },
                    "selected": {
                      "gradient_l2": 11.661097526550293,
                      "learning_rate": 0.001,
                      "train_acc": 0.7388586956521739,
                      "train_loss": 2.9929643951613327,
                      "val_acc": 0.740301724137931,
                      "val_ce_original": 0.712824547290802,
                      "val_ce_sample_weighted": 0.7222720343491127
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed7-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 13.09266185760498,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5373641304347826,
                        "train_loss": 4.499395414056449,
                        "val_acc": 0.580280172413793,
                        "val_ce_original": 1.0575404703617097,
                        "val_ce_sample_weighted": 1.0614315232326244
                      },
                      "11-20": {
                        "gradient_l2": 19.003825855255126,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6480978260869565,
                        "train_loss": 3.7834545969963083,
                        "val_acc": 0.6675646551724138,
                        "val_ce_original": 0.8774292798837026,
                        "val_ce_sample_weighted": 0.8860042695341439
                      },
                      "21-30": {
                        "gradient_l2": 16.235030555725096,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6758967391304347,
                        "train_loss": 3.536747136198241,
                        "val_acc": 0.6985991379310345,
                        "val_ce_original": 0.8205984006325405,
                        "val_ce_sample_weighted": 0.8304521730233884
                      },
                      "81-90": {
                        "gradient_l2": 18.10067195892334,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7408423913043478,
                        "train_loss": 2.9870764814574144,
                        "val_acc": 0.7295258620689655,
                        "val_ce_original": 0.7315869800249735,
                        "val_ce_sample_weighted": 0.7424145160050228
                      },
                      "91-100": {
                        "gradient_l2": 16.7530460357666,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.746929347826087,
                        "train_loss": 2.942947887963262,
                        "val_acc": 0.7304956896551724,
                        "val_ce_original": 0.7247486450274786,
                        "val_ce_sample_weighted": 0.7348836441492212
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.546546936035156,
                      "learning_rate": 0.001,
                      "train_acc": 0.7320652173913044,
                      "train_loss": 3.0166135204249414,
                      "val_acc": 0.7446120689655172,
                      "val_ce_original": 0.7156437536080679,
                      "val_ce_sample_weighted": 0.725723719802396
                    },
                    "selected_epoch": 81,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed7-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 14.493436145782471,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5503532608695653,
                        "train_loss": 4.454099602534854,
                        "val_acc": 0.586853448275862,
                        "val_ce_original": 1.041662553946177,
                        "val_ce_sample_weighted": 1.0470690603913932
                      },
                      "11-20": {
                        "gradient_l2": 19.305145454406738,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6600543478260869,
                        "train_loss": 3.679616944543246,
                        "val_acc": 0.6765086206896551,
                        "val_ce_original": 0.8525033690532048,
                        "val_ce_sample_weighted": 0.8612173551115496
                      },
                      "21-30": {
                        "gradient_l2": 17.178242111206053,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6896467391304347,
                        "train_loss": 3.418791798887581,
                        "val_acc": 0.7016163793103448,
                        "val_ce_original": 0.7860692991813024,
                        "val_ce_sample_weighted": 0.7949638663694777
                      },
                      "81-90": {
                        "gradient_l2": 17.144763946533203,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7528804347826086,
                        "train_loss": 2.8922090115218326,
                        "val_acc": 0.7394396551724137,
                        "val_ce_original": 0.6917555343111357,
                        "val_ce_sample_weighted": 0.6994611024856567
                      },
                      "91-100": {
                        "gradient_l2": 17.09372329711914,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.760108695652174,
                        "train_loss": 2.840676611661911,
                        "val_acc": 0.737176724137931,
                        "val_ce_original": 0.6916157540678978,
                        "val_ce_sample_weighted": 0.6992246485989668
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.6481876373291,
                      "learning_rate": 0.001,
                      "train_acc": 0.7516304347826087,
                      "train_loss": 2.8516068622983735,
                      "val_acc": 0.75,
                      "val_ce_original": 0.6777226666609446,
                      "val_ce_sample_weighted": 0.6852860121891416
                    },
                    "selected_epoch": 96,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed7-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 13.9544828414917,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5305978260869566,
                        "train_loss": 4.533985609432747,
                        "val_acc": 0.5728448275862069,
                        "val_ce_original": 1.0715647184848784,
                        "val_ce_sample_weighted": 1.0759495572797182
                      },
                      "11-20": {
                        "gradient_l2": 20.066014289855957,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6334782608695652,
                        "train_loss": 3.8682790715118935,
                        "val_acc": 0.659375,
                        "val_ce_original": 0.9040990525484085,
                        "val_ce_sample_weighted": 0.913354154290824
                      },
                      "21-30": {
                        "gradient_l2": 16.250293159484862,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6696739130434783,
                        "train_loss": 3.6190442052380787,
                        "val_acc": 0.6795258620689655,
                        "val_ce_original": 0.8444574842850366,
                        "val_ce_sample_weighted": 0.8558410692831565
                      },
                      "81-90": {
                        "gradient_l2": 14.905821704864502,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7294565217391304,
                        "train_loss": 3.110106655235948,
                        "val_acc": 0.715948275862069,
                        "val_ce_original": 0.7566879451274872,
                        "val_ce_sample_weighted": 0.7682640582323075
                      },
                      "91-100": {
                        "gradient_l2": 16.35694408416748,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7320108695652173,
                        "train_loss": 3.066535830086675,
                        "val_acc": 0.7182112068965517,
                        "val_ce_original": 0.7515369149049123,
                        "val_ce_sample_weighted": 0.7625540789859048
                      }
                    },
                    "selected": {
                      "gradient_l2": 21.741657257080078,
                      "learning_rate": 0.001,
                      "train_acc": 0.7361413043478261,
                      "train_loss": 3.0175175831235688,
                      "val_acc": 0.7316810344827587,
                      "val_ce_original": 0.7450997253259023,
                      "val_ce_sample_weighted": 0.754867665726563
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed7-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 13.081386852264405,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5192119565217392,
                        "train_loss": 4.6648557403991955,
                        "val_acc": 0.5585129310344827,
                        "val_ce_original": 1.095580639441808,
                        "val_ce_sample_weighted": 1.0984025792828924
                      },
                      "11-20": {
                        "gradient_l2": 18.820116996765137,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6252989130434783,
                        "train_loss": 3.989095206507321,
                        "val_acc": 0.6435344827586208,
                        "val_ce_original": 0.9240085518360137,
                        "val_ce_sample_weighted": 0.9308745593860233
                      },
                      "21-30": {
                        "gradient_l2": 16.411494159698485,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6607880434782609,
                        "train_loss": 3.7342486985798535,
                        "val_acc": 0.6780172413793104,
                        "val_ce_original": 0.8536437551180522,
                        "val_ce_sample_weighted": 0.8637572937998279
                      },
                      "81-90": {
                        "gradient_l2": 16.80949287414551,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7255163043478261,
                        "train_loss": 3.1771109305579084,
                        "val_acc": 0.7129310344827587,
                        "val_ce_original": 0.7568231707811355,
                        "val_ce_sample_weighted": 0.7690630877840108
                      },
                      "91-100": {
                        "gradient_l2": 17.86618490219116,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7307065217391304,
                        "train_loss": 3.13401522471987,
                        "val_acc": 0.7087284482758621,
                        "val_ce_original": 0.7565828688939413,
                        "val_ce_sample_weighted": 0.7685284156223823
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.13569450378418,
                      "learning_rate": 0.001,
                      "train_acc": 0.7296195652173914,
                      "train_loss": 3.0969518423080444,
                      "val_acc": 0.7262931034482759,
                      "val_ce_original": 0.7419906735420227,
                      "val_ce_sample_weighted": 0.7534324280146895
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Q-BNCI2014001-seed7-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.056695985794068,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5291847826086957,
                        "train_loss": 4.627829373704976,
                        "val_acc": 0.5506465517241379,
                        "val_ce_original": 1.094505679607391,
                        "val_ce_sample_weighted": 1.0965217664324003
                      },
                      "11-20": {
                        "gradient_l2": 20.310133743286134,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6339945652173913,
                        "train_loss": 3.9130081238417787,
                        "val_acc": 0.628771551724138,
                        "val_ce_original": 0.9327198827266694,
                        "val_ce_sample_weighted": 0.9380297005176544
                      },
                      "21-30": {
                        "gradient_l2": 17.532911109924317,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6633967391304347,
                        "train_loss": 3.68676180551792,
                        "val_acc": 0.6596982758620691,
                        "val_ce_original": 0.8832131087779999,
                        "val_ce_sample_weighted": 0.8904844316942938
                      },
                      "81-90": {
                        "gradient_l2": 14.62833833694458,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7291304347826086,
                        "train_loss": 3.1238026721724146,
                        "val_acc": 0.6984913793103449,
                        "val_ce_original": 0.7889241305987039,
                        "val_ce_sample_weighted": 0.8001528713209876
                      },
                      "91-100": {
                        "gradient_l2": 17.043056869506835,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7319565217391305,
                        "train_loss": 3.083146031560569,
                        "val_acc": 0.6905172413793104,
                        "val_ce_original": 0.7885426445802054,
                        "val_ce_sample_weighted": 0.8009494380704287
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.277436256408691,
                      "learning_rate": 0.001,
                      "train_acc": 0.7236413043478261,
                      "train_loss": 3.1599455743000426,
                      "val_acc": 0.7165948275862069,
                      "val_ce_original": 0.7958666185537974,
                      "val_ce_sample_weighted": 0.8061625125079319
                    },
                    "selected_epoch": 76,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed6-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 12.759070920944215,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5095108695652174,
                        "train_loss": 4.72847266032778,
                        "val_acc": 0.5635775862068966,
                        "val_ce_original": 1.0996625876426698,
                        "val_ce_sample_weighted": 1.1036639032692743
                      },
                      "11-20": {
                        "gradient_l2": 13.6559326171875,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6194021739130434,
                        "train_loss": 4.038850430784555,
                        "val_acc": 0.6712284482758621,
                        "val_ce_original": 0.8904710761706035,
                        "val_ce_sample_weighted": 0.8972101240322508
                      },
                      "21-30": {
                        "gradient_l2": 15.639880752563476,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6480434782608696,
                        "train_loss": 3.78433546485572,
                        "val_acc": 0.7056034482758621,
                        "val_ce_original": 0.8190206257502238,
                        "val_ce_sample_weighted": 0.8277181900780777
                      },
                      "81-90": {
                        "gradient_l2": 16.67060136795044,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7111956521739131,
                        "train_loss": 3.2487292219852577,
                        "val_acc": 0.7462284482758621,
                        "val_ce_original": 0.7143356009324392,
                        "val_ce_sample_weighted": 0.7238201326337355
                      },
                      "91-100": {
                        "gradient_l2": 14.855615329742431,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7177445652173914,
                        "train_loss": 3.19786691007943,
                        "val_acc": 0.7467672413793103,
                        "val_ce_original": 0.7074062442779542,
                        "val_ce_sample_weighted": 0.7168299969928018
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.4629545211792,
                      "learning_rate": 0.001,
                      "train_acc": 0.7171195652173913,
                      "train_loss": 3.2078165473609137,
                      "val_acc": 0.759698275862069,
                      "val_ce_original": 0.7102244893709818,
                      "val_ce_sample_weighted": 0.7184853245472086
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed6-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 14.084752082824707,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5372554347826087,
                        "train_loss": 4.548742742374025,
                        "val_acc": 0.5973060344827587,
                        "val_ce_original": 1.047638107140859,
                        "val_ce_sample_weighted": 1.0498982521994358
                      },
                      "11-20": {
                        "gradient_l2": 16.0105637550354,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6398097826086958,
                        "train_loss": 3.8520622368516593,
                        "val_acc": 0.6866379310344828,
                        "val_ce_original": 0.8584682714939118,
                        "val_ce_sample_weighted": 0.8624229823720867
                      },
                      "21-30": {
                        "gradient_l2": 16.955843257904053,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6729619565217392,
                        "train_loss": 3.5937140349684094,
                        "val_acc": 0.7092672413793103,
                        "val_ce_original": 0.7953448979059855,
                        "val_ce_sample_weighted": 0.8007654506584693
                      },
                      "81-90": {
                        "gradient_l2": 17.744934558868408,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7383695652173913,
                        "train_loss": 3.046534790869417,
                        "val_acc": 0.7551724137931035,
                        "val_ce_original": 0.6729766229788462,
                        "val_ce_sample_weighted": 0.6822365822463201
                      },
                      "91-100": {
                        "gradient_l2": 15.91430377960205,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7419293478260869,
                        "train_loss": 2.9957936147163653,
                        "val_acc": 0.757866379310345,
                        "val_ce_original": 0.6667573700348537,
                        "val_ce_sample_weighted": 0.6764015569769104
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.301145553588867,
                      "learning_rate": 0.001,
                      "train_acc": 0.747554347826087,
                      "train_loss": 3.0004000088264204,
                      "val_acc": 0.7661637931034483,
                      "val_ce_original": 0.6530694901943207,
                      "val_ce_sample_weighted": 0.661891154174147
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed6-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 12.616904640197754,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4970108695652174,
                        "train_loss": 4.7690064471343465,
                        "val_acc": 0.5536637931034483,
                        "val_ce_original": 1.1087505014737444,
                        "val_ce_sample_weighted": 1.1115785730296168
                      },
                      "11-20": {
                        "gradient_l2": 14.886105060577393,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5967391304347827,
                        "train_loss": 4.174495370634671,
                        "val_acc": 0.6450431034482758,
                        "val_ce_original": 0.9348768202463786,
                        "val_ce_sample_weighted": 0.93816481602603
                      },
                      "21-30": {
                        "gradient_l2": 15.55288143157959,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6266847826086956,
                        "train_loss": 3.9271844839227605,
                        "val_acc": 0.6803879310344827,
                        "val_ce_original": 0.8655586969852449,
                        "val_ce_sample_weighted": 0.8699177168566605
                      },
                      "81-90": {
                        "gradient_l2": 16.550572395324707,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6976630434782609,
                        "train_loss": 3.3619478583335876,
                        "val_acc": 0.725969827586207,
                        "val_ce_original": 0.7451765922705332,
                        "val_ce_sample_weighted": 0.7531585720078698
                      },
                      "91-100": {
                        "gradient_l2": 15.583131408691406,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7055434782608696,
                        "train_loss": 3.310404733953805,
                        "val_acc": 0.7314655172413793,
                        "val_ce_original": 0.7353512765963872,
                        "val_ce_sample_weighted": 0.7441201404250901
                      }
                    },
                    "selected": {
                      "gradient_l2": 10.669439315795898,
                      "learning_rate": 0.001,
                      "train_acc": 0.7035326086956522,
                      "train_loss": 3.3302386958023598,
                      "val_acc": 0.7456896551724138,
                      "val_ce_original": 0.7310185054937999,
                      "val_ce_sample_weighted": 0.7394668326295656
                    },
                    "selected_epoch": 91,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed6-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 12.664926052093506,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5330978260869565,
                        "train_loss": 4.587525969538196,
                        "val_acc": 0.5995689655172414,
                        "val_ce_original": 1.050583384037018,
                        "val_ce_sample_weighted": 1.053625544186296
                      },
                      "11-20": {
                        "gradient_l2": 15.451171970367431,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6414673913043478,
                        "train_loss": 3.872832853629671,
                        "val_acc": 0.6966594827586207,
                        "val_ce_original": 0.8441028116146724,
                        "val_ce_sample_weighted": 0.8489271449631659
                      },
                      "21-30": {
                        "gradient_l2": 17.62341203689575,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6656793478260871,
                        "train_loss": 3.6322584559177526,
                        "val_acc": 0.7251077586206897,
                        "val_ce_original": 0.7772430898745855,
                        "val_ce_sample_weighted": 0.7829984352506439
                      },
                      "81-90": {
                        "gradient_l2": 17.664669036865234,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7237228260869565,
                        "train_loss": 3.144170831811839,
                        "val_acc": 0.7579741379310345,
                        "val_ce_original": 0.6932903122901917,
                        "val_ce_sample_weighted": 0.7005731031812471
                      },
                      "91-100": {
                        "gradient_l2": 18.29391746520996,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7270380434782608,
                        "train_loss": 3.107027578353882,
                        "val_acc": 0.7608836206896552,
                        "val_ce_original": 0.6863743885358173,
                        "val_ce_sample_weighted": 0.6947070236863762
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.344529151916504,
                      "learning_rate": 0.001,
                      "train_acc": 0.7361413043478261,
                      "train_loss": 3.083157436601047,
                      "val_acc": 0.7704741379310345,
                      "val_ce_original": 0.6736556152502696,
                      "val_ce_sample_weighted": 0.6813273039357416
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed6-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 12.768557739257812,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5189130434782608,
                        "train_loss": 4.597958580378829,
                        "val_acc": 0.5799568965517241,
                        "val_ce_original": 1.0661874874432882,
                        "val_ce_sample_weighted": 1.0694956682879346
                      },
                      "11-20": {
                        "gradient_l2": 14.122056007385254,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6267934782608695,
                        "train_loss": 3.897215023945118,
                        "val_acc": 0.684698275862069,
                        "val_ce_original": 0.8709314409891764,
                        "val_ce_sample_weighted": 0.875199463038609
                      },
                      "21-30": {
                        "gradient_l2": 16.44464225769043,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6563858695652174,
                        "train_loss": 3.6486311361707484,
                        "val_acc": 0.7122844827586207,
                        "val_ce_original": 0.8063222046693166,
                        "val_ce_sample_weighted": 0.8113806494351092
                      },
                      "81-90": {
                        "gradient_l2": 16.764056777954103,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.724375,
                        "train_loss": 3.1213949972185597,
                        "val_acc": 0.7465517241379309,
                        "val_ce_original": 0.7051860547065735,
                        "val_ce_sample_weighted": 0.713132556450778
                      },
                      "91-100": {
                        "gradient_l2": 18.07524890899658,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7301086956521738,
                        "train_loss": 3.070536170334651,
                        "val_acc": 0.7490301724137931,
                        "val_ce_original": 0.6972101159890494,
                        "val_ce_sample_weighted": 0.705630087852478
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.753870010375977,
                      "learning_rate": 0.001,
                      "train_acc": 0.7296195652173914,
                      "train_loss": 3.038663654491819,
                      "val_acc": 0.7661637931034483,
                      "val_ce_original": 0.6917022287845611,
                      "val_ce_sample_weighted": 0.7001555921702549
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed6-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 12.163545608520508,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5287499999999999,
                        "train_loss": 4.582022310536483,
                        "val_acc": 0.6033405172413794,
                        "val_ce_original": 1.0480467665195465,
                        "val_ce_sample_weighted": 1.052876740694046
                      },
                      "11-20": {
                        "gradient_l2": 17.15917444229126,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6394293478260871,
                        "train_loss": 3.8332222445257775,
                        "val_acc": 0.7030172413793103,
                        "val_ce_original": 0.8352432608604431,
                        "val_ce_sample_weighted": 0.8418130574555232
                      },
                      "21-30": {
                        "gradient_l2": 19.04440689086914,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6744836956521739,
                        "train_loss": 3.5554635968701596,
                        "val_acc": 0.7288793103448276,
                        "val_ce_original": 0.760735825697581,
                        "val_ce_sample_weighted": 0.7688895564654779
                      },
                      "81-90": {
                        "gradient_l2": 22.70309534072876,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.736820652173913,
                        "train_loss": 3.0035584314116113,
                        "val_acc": 0.7678879310344827,
                        "val_ce_original": 0.6419283145666121,
                        "val_ce_sample_weighted": 0.6498787653857264
                      },
                      "91-100": {
                        "gradient_l2": 19.933960247039796,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7427445652173913,
                        "train_loss": 2.9712728640128825,
                        "val_acc": 0.7659482758620689,
                        "val_ce_original": 0.6339129489660263,
                        "val_ce_sample_weighted": 0.6415772650776239
                      }
                    },
                    "selected": {
                      "gradient_l2": 22.990966796875,
                      "learning_rate": 0.001,
                      "train_acc": 0.7358695652173913,
                      "train_loss": 3.066307306289673,
                      "val_acc": 0.7834051724137931,
                      "val_ce_original": 0.6476116855939229,
                      "val_ce_sample_weighted": 0.6534643902860838
                    },
                    "selected_epoch": 75,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed6-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 12.020586204528808,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5129891304347826,
                        "train_loss": 4.662009369093797,
                        "val_acc": 0.5745689655172415,
                        "val_ce_original": 1.0867418769995372,
                        "val_ce_sample_weighted": 1.0902019876858282
                      },
                      "11-20": {
                        "gradient_l2": 12.420953845977783,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6135869565217391,
                        "train_loss": 4.019344717880775,
                        "val_acc": 0.6686422413793104,
                        "val_ce_original": 0.9123885567982993,
                        "val_ce_sample_weighted": 0.9168696502159381
                      },
                      "21-30": {
                        "gradient_l2": 16.69142246246338,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6434782608695653,
                        "train_loss": 3.7823399568426197,
                        "val_acc": 0.6920258620689654,
                        "val_ce_original": 0.8469395271937051,
                        "val_ce_sample_weighted": 0.8533976425384653
                      },
                      "81-90": {
                        "gradient_l2": 16.146498489379884,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7072282608695653,
                        "train_loss": 3.2309334220557373,
                        "val_acc": 0.7407327586206895,
                        "val_ce_original": 0.7295536855856578,
                        "val_ce_sample_weighted": 0.7391876356355074
                      },
                      "91-100": {
                        "gradient_l2": 17.794200897216797,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7159782608695652,
                        "train_loss": 3.180652292843523,
                        "val_acc": 0.7420258620689655,
                        "val_ce_original": 0.7221939857800801,
                        "val_ce_sample_weighted": 0.7317488789558412
                      }
                    },
                    "selected": {
                      "gradient_l2": 33.13373947143555,
                      "learning_rate": 0.001,
                      "train_acc": 0.7065217391304348,
                      "train_loss": 3.2584404698733627,
                      "val_acc": 0.7553879310344828,
                      "val_ce_original": 0.7419973075389862,
                      "val_ce_sample_weighted": 0.7490664309468763
                    },
                    "selected_epoch": 75,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed6-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 12.107393360137939,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4969565217391304,
                        "train_loss": 4.794211756772008,
                        "val_acc": 0.5469827586206897,
                        "val_ce_original": 1.1186640095710754,
                        "val_ce_sample_weighted": 1.1216806150715928
                      },
                      "11-20": {
                        "gradient_l2": 13.91856508255005,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6067934782608696,
                        "train_loss": 4.115275649366707,
                        "val_acc": 0.6502155172413793,
                        "val_ce_original": 0.9297968105475108,
                        "val_ce_sample_weighted": 0.9333369014592006
                      },
                      "21-30": {
                        "gradient_l2": 18.54751491546631,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.641929347826087,
                        "train_loss": 3.8588627050662865,
                        "val_acc": 0.6865301724137931,
                        "val_ce_original": 0.8588513600826264,
                        "val_ce_sample_weighted": 0.863889684553804
                      },
                      "81-90": {
                        "gradient_l2": 17.57123851776123,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7077445652173913,
                        "train_loss": 3.296808253074515,
                        "val_acc": 0.7331896551724137,
                        "val_ce_original": 0.7423267100254695,
                        "val_ce_sample_weighted": 0.7498987847361072
                      },
                      "91-100": {
                        "gradient_l2": 18.274424457550047,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7119565217391305,
                        "train_loss": 3.275248934893772,
                        "val_acc": 0.7360991379310344,
                        "val_ce_original": 0.7289908007780711,
                        "val_ce_sample_weighted": 0.7374831057828047
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.927024841308594,
                      "learning_rate": 0.001,
                      "train_acc": 0.7065217391304348,
                      "train_loss": 3.3134547595320076,
                      "val_acc": 0.7478448275862069,
                      "val_ce_original": 0.7390659272670745,
                      "val_ce_sample_weighted": 0.7461044192314148
                    },
                    "selected_epoch": 78,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed6-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 12.185034561157227,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5091304347826087,
                        "train_loss": 4.717398827240386,
                        "val_acc": 0.5770474137931034,
                        "val_ce_original": 1.0816451974709829,
                        "val_ce_sample_weighted": 1.085017104601038
                      },
                      "11-20": {
                        "gradient_l2": 14.066061401367188,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6144565217391303,
                        "train_loss": 4.052712705217559,
                        "val_acc": 0.6747844827586207,
                        "val_ce_original": 0.8838010168075561,
                        "val_ce_sample_weighted": 0.8896101639188568
                      },
                      "21-30": {
                        "gradient_l2": 16.036235523223876,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6437499999999999,
                        "train_loss": 3.8299249200985352,
                        "val_acc": 0.7,
                        "val_ce_original": 0.829500772158305,
                        "val_ce_sample_weighted": 0.8340048561836111
                      },
                      "81-90": {
                        "gradient_l2": 15.489893341064453,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7004619565217391,
                        "train_loss": 3.342433755151157,
                        "val_acc": 0.7310344827586207,
                        "val_ce_original": 0.7380576610565186,
                        "val_ce_sample_weighted": 0.7420836606930042
                      },
                      "91-100": {
                        "gradient_l2": 17.56960525512695,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7047826086956521,
                        "train_loss": 3.313052951056382,
                        "val_acc": 0.7339439655172414,
                        "val_ce_original": 0.7325619846582414,
                        "val_ce_sample_weighted": 0.7367338223703978
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.308198928833008,
                      "learning_rate": 0.001,
                      "train_acc": 0.7008152173913044,
                      "train_loss": 3.294532870424205,
                      "val_acc": 0.7532327586206896,
                      "val_ce_original": 0.7199284652868907,
                      "val_ce_sample_weighted": 0.7248108489760037
                    },
                    "selected_epoch": 97,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed7-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 14.035963535308838,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5128260869565218,
                        "train_loss": 4.707708131033799,
                        "val_acc": 0.5492456896551724,
                        "val_ce_original": 1.1097975464661916,
                        "val_ce_sample_weighted": 1.113240475901242
                      },
                      "11-20": {
                        "gradient_l2": 16.702533340454103,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6236141304347826,
                        "train_loss": 4.0047330868655235,
                        "val_acc": 0.6306034482758621,
                        "val_ce_original": 0.9313382252057394,
                        "val_ce_sample_weighted": 0.9408203977963021
                      },
                      "21-30": {
                        "gradient_l2": 18.194011878967284,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6595108695652174,
                        "train_loss": 3.719715629363882,
                        "val_acc": 0.6561422413793102,
                        "val_ce_original": 0.8687461936473845,
                        "val_ce_sample_weighted": 0.8818144452982934
                      },
                      "81-90": {
                        "gradient_l2": 16.560122203826904,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7218749999999999,
                        "train_loss": 3.1890302131915917,
                        "val_acc": 0.7019396551724137,
                        "val_ce_original": 0.7757576592763265,
                        "val_ce_sample_weighted": 0.7897827556421018
                      },
                      "91-100": {
                        "gradient_l2": 18.24156379699707,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.725788043478261,
                        "train_loss": 3.160146277937396,
                        "val_acc": 0.7081896551724138,
                        "val_ce_original": 0.7674349508682888,
                        "val_ce_sample_weighted": 0.7814668319348632
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.682594299316406,
                      "learning_rate": 0.001,
                      "train_acc": 0.7290760869565217,
                      "train_loss": 3.1579253961300027,
                      "val_acc": 0.71875,
                      "val_ce_original": 0.7608260909716288,
                      "val_ce_sample_weighted": 0.7758883874991844
                    },
                    "selected_epoch": 100,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed7-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 13.496554374694824,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.535625,
                        "train_loss": 4.564039594551612,
                        "val_acc": 0.5717672413793103,
                        "val_ce_original": 1.0741723012924194,
                        "val_ce_sample_weighted": 1.0768291339792053
                      },
                      "11-20": {
                        "gradient_l2": 16.666329288482665,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6483967391304347,
                        "train_loss": 3.8317460130000938,
                        "val_acc": 0.6576508620689655,
                        "val_ce_original": 0.88554425795873,
                        "val_ce_sample_weighted": 0.893230088414817
                      },
                      "21-30": {
                        "gradient_l2": 17.162532329559326,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6821195652173913,
                        "train_loss": 3.524600641891874,
                        "val_acc": 0.6832974137931034,
                        "val_ce_original": 0.8221276930967967,
                        "val_ce_sample_weighted": 0.8314135990266142
                      },
                      "81-90": {
                        "gradient_l2": 18.635784721374513,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7478260869565218,
                        "train_loss": 2.967299716637052,
                        "val_acc": 0.7372844827586207,
                        "val_ce_original": 0.704760261575381,
                        "val_ce_sample_weighted": 0.7143973653686457
                      },
                      "91-100": {
                        "gradient_l2": 16.314801025390626,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7548097826086957,
                        "train_loss": 2.9093721825501015,
                        "val_acc": 0.7367456896551724,
                        "val_ce_original": 0.6961458206176758,
                        "val_ce_sample_weighted": 0.7054489412184419
                      }
                    },
                    "selected": {
                      "gradient_l2": 24.327836990356445,
                      "learning_rate": 0.001,
                      "train_acc": 0.75625,
                      "train_loss": 2.9182752288621048,
                      "val_acc": 0.7478448275862069,
                      "val_ce_original": 0.6898954610029856,
                      "val_ce_sample_weighted": 0.6981448192020943
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed7-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.969383668899535,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5050271739130434,
                        "train_loss": 4.754114667711586,
                        "val_acc": 0.5389008620689656,
                        "val_ce_original": 1.1185703023274738,
                        "val_ce_sample_weighted": 1.1225410685457031
                      },
                      "11-20": {
                        "gradient_l2": 15.810663509368897,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6085326086956522,
                        "train_loss": 4.087072127440881,
                        "val_acc": 0.6270474137931034,
                        "val_ce_original": 0.9458845428625743,
                        "val_ce_sample_weighted": 0.9547679070768685
                      },
                      "21-30": {
                        "gradient_l2": 16.773796558380127,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6374184782608696,
                        "train_loss": 3.8354881763458257,
                        "val_acc": 0.6467672413793103,
                        "val_ce_original": 0.8884421519438426,
                        "val_ce_sample_weighted": 0.8997584433391177
                      },
                      "81-90": {
                        "gradient_l2": 16.990607929229736,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7089945652173913,
                        "train_loss": 3.3068233481768905,
                        "val_acc": 0.6885775862068966,
                        "val_ce_original": 0.798173758983612,
                        "val_ce_sample_weighted": 0.8117626129553237
                      },
                      "91-100": {
                        "gradient_l2": 15.794129753112793,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7127445652173913,
                        "train_loss": 3.2560676500715062,
                        "val_acc": 0.6957974137931034,
                        "val_ce_original": 0.7840555236736934,
                        "val_ce_sample_weighted": 0.7974099231177363
                      }
                    },
                    "selected": {
                      "gradient_l2": 10.09829330444336,
                      "learning_rate": 0.001,
                      "train_acc": 0.7125,
                      "train_loss": 3.213040701274214,
                      "val_acc": 0.709051724137931,
                      "val_ce_original": 0.7762285927931468,
                      "val_ce_sample_weighted": 0.7911485598005098
                    },
                    "selected_epoch": 94,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed7-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 14.9769118309021,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5313315217391305,
                        "train_loss": 4.575311631580879,
                        "val_acc": 0.574676724137931,
                        "val_ce_original": 1.0752799812952678,
                        "val_ce_sample_weighted": 1.0784943044185638
                      },
                      "11-20": {
                        "gradient_l2": 21.801357746124268,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6456249999999999,
                        "train_loss": 3.845282714942406,
                        "val_acc": 0.6523706896551724,
                        "val_ce_original": 0.8901359824339549,
                        "val_ce_sample_weighted": 0.8981432497501374
                      },
                      "21-30": {
                        "gradient_l2": 19.784927368164062,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6745923913043479,
                        "train_loss": 3.5824544166696484,
                        "val_acc": 0.6837284482758621,
                        "val_ce_original": 0.8261063555876413,
                        "val_ce_sample_weighted": 0.835157831372886
                      },
                      "81-90": {
                        "gradient_l2": 18.32032175064087,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7328260869565217,
                        "train_loss": 3.0791695816763514,
                        "val_acc": 0.7240301724137931,
                        "val_ce_original": 0.7303728224833806,
                        "val_ce_sample_weighted": 0.7396025520974192
                      },
                      "91-100": {
                        "gradient_l2": 17.654059314727782,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7396195652173913,
                        "train_loss": 3.03677956811313,
                        "val_acc": 0.7289870689655172,
                        "val_ce_original": 0.724713176091512,
                        "val_ce_sample_weighted": 0.7329374070825248
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.818696975708008,
                      "learning_rate": 0.001,
                      "train_acc": 0.7228260869565217,
                      "train_loss": 3.175802773442762,
                      "val_acc": 0.7413793103448276,
                      "val_ce_original": 0.720268060763677,
                      "val_ce_sample_weighted": 0.7302861182854093
                    },
                    "selected_epoch": 69,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed7-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 12.544194507598878,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5239402173913043,
                        "train_loss": 4.59732458961421,
                        "val_acc": 0.5797413793103448,
                        "val_ce_original": 1.0793397823969524,
                        "val_ce_sample_weighted": 1.0829800046723466
                      },
                      "11-20": {
                        "gradient_l2": 18.97098274230957,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6347826086956522,
                        "train_loss": 3.8503570441542,
                        "val_acc": 0.6716594827586208,
                        "val_ce_original": 0.8898670579989751,
                        "val_ce_sample_weighted": 0.8987032292218045
                      },
                      "21-30": {
                        "gradient_l2": 17.293706607818603,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6663043478260869,
                        "train_loss": 3.619566969213815,
                        "val_acc": 0.6863146551724137,
                        "val_ce_original": 0.8361763630310695,
                        "val_ce_sample_weighted": 0.8460325774447671
                      },
                      "81-90": {
                        "gradient_l2": 17.66580448150635,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.730570652173913,
                        "train_loss": 3.0891204032404667,
                        "val_acc": 0.7268318965517242,
                        "val_ce_original": 0.7438288547595342,
                        "val_ce_sample_weighted": 0.7548032576667852
                      },
                      "91-100": {
                        "gradient_l2": 17.69115791320801,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7381249999999999,
                        "train_loss": 3.024929847799499,
                        "val_acc": 0.7294181034482758,
                        "val_ce_original": 0.7350825595855713,
                        "val_ce_sample_weighted": 0.7444857266442528
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.926779747009277,
                      "learning_rate": 0.001,
                      "train_acc": 0.7345108695652174,
                      "train_loss": 3.0435782177694914,
                      "val_acc": 0.7435344827586207,
                      "val_ce_original": 0.7284288922945659,
                      "val_ce_sample_weighted": 0.7395234827337593
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed7-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 14.199267435073853,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.536820652173913,
                        "train_loss": 4.541805539048951,
                        "val_acc": 0.5747844827586207,
                        "val_ce_original": 1.0652805765469868,
                        "val_ce_sample_weighted": 1.0688440051572075
                      },
                      "11-20": {
                        "gradient_l2": 17.068319511413574,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6486684782608695,
                        "train_loss": 3.7699533232327163,
                        "val_acc": 0.6643318965517242,
                        "val_ce_original": 0.8736412811279297,
                        "val_ce_sample_weighted": 0.8817363728737009
                      },
                      "21-30": {
                        "gradient_l2": 17.226205921173097,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6819836956521739,
                        "train_loss": 3.489898508170556,
                        "val_acc": 0.6893318965517241,
                        "val_ce_original": 0.8039327476421991,
                        "val_ce_sample_weighted": 0.8135838034851798
                      },
                      "81-90": {
                        "gradient_l2": 18.71461925506592,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7487228260869566,
                        "train_loss": 2.9361244460632063,
                        "val_acc": 0.7334051724137931,
                        "val_ce_original": 0.7040044017632803,
                        "val_ce_sample_weighted": 0.7129888668142516
                      },
                      "91-100": {
                        "gradient_l2": 18.970510959625244,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7534510869565217,
                        "train_loss": 2.8912891075528906,
                        "val_acc": 0.7355603448275861,
                        "val_ce_original": 0.6993591211239497,
                        "val_ce_sample_weighted": 0.7076509494206003
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.123310089111328,
                      "learning_rate": 0.001,
                      "train_acc": 0.7464673913043478,
                      "train_loss": 2.943786674532397,
                      "val_acc": 0.7478448275862069,
                      "val_ce_original": 0.6904572506745656,
                      "val_ce_sample_weighted": 0.7000448107719421
                    },
                    "selected_epoch": 83,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed7-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 13.73500623703003,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5198097826086956,
                        "train_loss": 4.613960468358007,
                        "val_acc": 0.5619612068965518,
                        "val_ce_original": 1.0936555961767833,
                        "val_ce_sample_weighted": 1.097952663076335
                      },
                      "11-20": {
                        "gradient_l2": 16.98950414657593,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6242934782608696,
                        "train_loss": 3.9384620687057237,
                        "val_acc": 0.6476293103448276,
                        "val_ce_original": 0.925972756544749,
                        "val_ce_sample_weighted": 0.9334176908279288
                      },
                      "21-30": {
                        "gradient_l2": 15.80590887069702,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6573641304347826,
                        "train_loss": 3.6930744458889135,
                        "val_acc": 0.6709051724137931,
                        "val_ce_original": 0.8665837732950846,
                        "val_ce_sample_weighted": 0.8761795261810565
                      },
                      "81-90": {
                        "gradient_l2": 15.605904006958008,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7191032608695652,
                        "train_loss": 3.18086240579342,
                        "val_acc": 0.7050646551724138,
                        "val_ce_original": 0.7707288434108099,
                        "val_ce_sample_weighted": 0.782752601442666
                      },
                      "91-100": {
                        "gradient_l2": 16.464634132385253,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7260869565217392,
                        "train_loss": 3.1157289776308783,
                        "val_acc": 0.7071120689655173,
                        "val_ce_original": 0.7676321703195572,
                        "val_ce_sample_weighted": 0.7790700976190896
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.412785530090332,
                      "learning_rate": 0.001,
                      "train_acc": 0.7266304347826087,
                      "train_loss": 3.142891970174066,
                      "val_acc": 0.7219827586206896,
                      "val_ce_original": 0.7549919486045837,
                      "val_ce_sample_weighted": 0.7662370759865333
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed7-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 12.456383991241456,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4989673913043478,
                        "train_loss": 4.781828367710114,
                        "val_acc": 0.5457974137931034,
                        "val_ce_original": 1.1282014067967734,
                        "val_ce_sample_weighted": 1.1298773120189534
                      },
                      "11-20": {
                        "gradient_l2": 17.80470371246338,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6108152173913043,
                        "train_loss": 4.0950593290657835,
                        "val_acc": 0.6325431034482759,
                        "val_ce_original": 0.9524421298503876,
                        "val_ce_sample_weighted": 0.9570865423514926
                      },
                      "21-30": {
                        "gradient_l2": 16.700508022308348,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6486684782608696,
                        "train_loss": 3.8232904660290687,
                        "val_acc": 0.6578663793103449,
                        "val_ce_original": 0.8801576656103134,
                        "val_ce_sample_weighted": 0.8877405922988364
                      },
                      "81-90": {
                        "gradient_l2": 17.317036819458007,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7145652173913044,
                        "train_loss": 3.243584509964647,
                        "val_acc": 0.7036637931034482,
                        "val_ce_original": 0.7672904036442438,
                        "val_ce_sample_weighted": 0.7789799551511633
                      },
                      "91-100": {
                        "gradient_l2": 19.050893020629882,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7202445652173914,
                        "train_loss": 3.184645706209643,
                        "val_acc": 0.70625,
                        "val_ce_original": 0.7675801879167558,
                        "val_ce_sample_weighted": 0.7788413765101597
                      }
                    },
                    "selected": {
                      "gradient_l2": 23.758024215698242,
                      "learning_rate": 0.001,
                      "train_acc": 0.7293478260869565,
                      "train_loss": 3.185221154114296,
                      "val_acc": 0.7165948275862069,
                      "val_ce_original": 0.7539271930853526,
                      "val_ce_sample_weighted": 0.7643515909540242
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed7-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 13.821605443954468,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.514375,
                        "train_loss": 4.708288453776261,
                        "val_acc": 0.5439655172413793,
                        "val_ce_original": 1.1097008768717447,
                        "val_ce_sample_weighted": 1.1128193146195904
                      },
                      "11-20": {
                        "gradient_l2": 19.671746063232423,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6228804347826087,
                        "train_loss": 3.9841071157619865,
                        "val_acc": 0.6244612068965517,
                        "val_ce_original": 0.9434995484352113,
                        "val_ce_sample_weighted": 0.9497923606428607
                      },
                      "21-30": {
                        "gradient_l2": 17.19092378616333,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6521467391304349,
                        "train_loss": 3.7325807172676613,
                        "val_acc": 0.6481681034482759,
                        "val_ce_original": 0.890181690454483,
                        "val_ce_sample_weighted": 0.89741462345781
                      },
                      "81-90": {
                        "gradient_l2": 15.294667053222657,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7176630434782608,
                        "train_loss": 3.1868511828882946,
                        "val_acc": 0.6909482758620689,
                        "val_ce_original": 0.8026102393865585,
                        "val_ce_sample_weighted": 0.8124948179927365
                      },
                      "91-100": {
                        "gradient_l2": 16.24399881362915,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7219836956521738,
                        "train_loss": 3.1616850959843603,
                        "val_acc": 0.6922413793103448,
                        "val_ce_original": 0.7948427687088648,
                        "val_ce_sample_weighted": 0.8050400386596548
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.07219696044922,
                      "learning_rate": 0.001,
                      "train_acc": 0.7236413043478261,
                      "train_loss": 3.1671014119838845,
                      "val_acc": 0.7068965517241379,
                      "val_ce_original": 0.7870673418045044,
                      "val_ce_sample_weighted": 0.7959759769768551
                    },
                    "selected_epoch": 97,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  }
                }
              },
              "disposition": "STOP_NO_WHOLE_UTILITY",
              "fold_metrics": {
                "seed6-outer0": {
                  "M4": {
                    "brier": 0.4794376842774947,
                    "confusion": [
                      [
                        97,
                        20,
                        20,
                        7
                      ],
                      [
                        33,
                        96,
                        12,
                        3
                      ],
                      [
                        9,
                        9,
                        102,
                        24
                      ],
                      [
                        12,
                        5,
                        42,
                        85
                      ]
                    ],
                    "correct": 380,
                    "counts": [
                      151,
                      130,
                      176,
                      119
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.2152777777777777,
                      "cross_errors_saved": -77,
                      "feet_tongue_direct": 75.0,
                      "group_accuracy": 86.63194444444444,
                      "group_errors": 77,
                      "hand_pred_pct": 48.78472222222222,
                      "hand_to_other": 42,
                      "left_hits": 97,
                      "nll_group": 0.3290152516102074,
                      "nll_within": 0.5489640179586386,
                      "other_to_hand": 35,
                      "right_hits": 96,
                      "true_hand_direct": 75.69444444444444,
                      "within_auc": 82.18315972222223,
                      "within_blocked": 54,
                      "within_correct": 434,
                      "within_errors_saved": -119
                    },
                    "macro_f1_pct": 66.05612195877467,
                    "minimum_count_errors": 39,
                    "nll": 0.8779792695688461,
                    "pairwise_auc": {
                      "0-1": 0.8367573302469136,
                      "0-2": 0.9409722222222222,
                      "0-3": 0.9272280092592593,
                      "1-2": 0.9620949074074074,
                      "1-3": 0.9742476851851852,
                      "2-3": 0.8069058641975309
                    },
                    "recall_pct": {
                      "0": 67.36111111111111,
                      "1": 66.66666666666667,
                      "2": 70.83333333333333,
                      "3": 59.02777777777778
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.46160225085741213,
                    "confusion": [
                      [
                        101,
                        23,
                        18,
                        2
                      ],
                      [
                        21,
                        109,
                        11,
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
      "closing_round": "mvcnet-mixture-supervision-001-v1",
      "closing_run": {
        "analysis_receipt_sha256": "01c6228ec89ecfeab8f7d5a4421e134106db2e23f0fd522145bde736262e22af",
        "artifact_manifest_sha256": "0bd1e231cd733fb5bbd11607c977c264d9384f44da081223600f55eb4b967015",
        "contract_sha256": "bb714d2add1d45e806a533439e6e06432404eccfd68912410a9528ac78ee0bca",
        "full_payload_local": false,
        "intake_path": "results/logs/remote/2026-12-20_mvcnet_mixture_supervision_001_lab10-full-w1",
        "intake_scope": "analysis_v1",
        "run_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-full-w1",
        "run_status": "complete",
        "transaction_id": "2026-12-20_mvcnet_mixture_supervision_001_lab10-tx",
        "transfer_bytes": 22916872,
        "verified": true,
        "verified_at": null
      },
      "closing_status": "COMPLETE_MAX_ROUNDS",
      "closure_reason": "User authorized one 001 M4 P W C Cw factorial experiment, 9-fold LOSO seeds 8/9 and agreed gates. 66h cumulative excluding pure queue including remote cap 60h. Lab10 upload, launch, verify and bounded repair. See ai4s/programs/mvcnet/research/factorial_supervision_001_20261221/AUTHORITY.md"
    },
    {
      "campaign_id": "mvcnet-factorial-supervision-20261221",
      "closed_at": "2026-12-21T15:20:17.325579+00:00",
      "closing_decision": {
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
                        0.679828
```
