# State 阅读分段 35

完整脱敏文件：`ai4s/programs/mvcnet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`db2dfa1378078f9dcf39c50493f137fc6647613552c933a5163cde6a3645ff96`。UTF-8 字节范围：[17000000, 17500000) / 31639365。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
,
                    "selected": {
                      "gradient_l2": 14.545014381408691,
                      "learning_rate": 0.001,
                      "train_acc": 0.6864130434782608,
                      "train_loss": 3.406883749468573,
                      "val_acc": 0.728448275862069,
                      "val_ce_original": 0.7621890942255656,
                      "val_ce_sample_weighted": 0.770872346286116
                    },
                    "selected_epoch": 70,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed4-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.380296802520752,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5089673913043479,
                        "train_loss": 4.603017127102819,
                        "val_acc": 0.5772629310344828,
                        "val_ce_original": 1.0729576595624288,
                        "val_ce_sample_weighted": 1.0786722419590786
                      },
                      "11-20": {
                        "gradient_l2": 14.552701854705811,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6197282608695651,
                        "train_loss": 3.902821394081773,
                        "val_acc": 0.6566810344827585,
                        "val_ce_original": 0.8928807272513707,
                        "val_ce_sample_weighted": 0.8981443022859509
                      },
                      "21-30": {
                        "gradient_l2": 14.629772472381593,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6522826086956522,
                        "train_loss": 3.661376192240879,
                        "val_acc": 0.6885775862068965,
                        "val_ce_original": 0.8346421909332277,
                        "val_ce_sample_weighted": 0.8382110174359948
                      },
                      "81-90": {
                        "gradient_l2": 15.16221570968628,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7259782608695652,
                        "train_loss": 3.1137919093000472,
                        "val_acc": 0.741594827586207,
                        "val_ce_original": 0.7173325910170874,
                        "val_ce_sample_weighted": 0.7211363440957562
                      },
                      "91-100": {
                        "gradient_l2": 16.10260601043701,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7270380434782607,
                        "train_loss": 3.083880368183399,
                        "val_acc": 0.7434267241379311,
                        "val_ce_original": 0.7112282692392667,
                        "val_ce_sample_weighted": 0.7154861806795514
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.675566673278809,
                      "learning_rate": 0.001,
                      "train_acc": 0.7271739130434782,
                      "train_loss": 3.054934361885334,
                      "val_acc": 0.7586206896551724,
                      "val_ce_original": 0.7060249865055084,
                      "val_ce_sample_weighted": 0.7112568678527043
                    },
                    "selected_epoch": 91,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed4-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.234425926208496,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4693478260869566,
                        "train_loss": 4.805125170740588,
                        "val_acc": 0.5266163793103449,
                        "val_ce_original": 1.1344838519891103,
                        "val_ce_sample_weighted": 1.1428203192250481
                      },
                      "11-20": {
                        "gradient_l2": 12.597525310516357,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5744021739130435,
                        "train_loss": 4.203580913050422,
                        "val_acc": 0.6216594827586207,
                        "val_ce_original": 0.9612883621454239,
                        "val_ce_sample_weighted": 0.9713613105231318
                      },
                      "21-30": {
                        "gradient_l2": 14.653867816925048,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6089673913043478,
                        "train_loss": 3.975944969160804,
                        "val_acc": 0.6502155172413793,
                        "val_ce_original": 0.90235844373703,
                        "val_ce_sample_weighted": 0.9107328396419
                      },
                      "81-90": {
                        "gradient_l2": 13.696696376800537,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6798097826086956,
                        "train_loss": 3.439262032919917,
                        "val_acc": 0.7021551724137931,
                        "val_ce_original": 0.7721129711469016,
                        "val_ce_sample_weighted": 0.7812779352582735
                      },
                      "91-100": {
                        "gradient_l2": 14.555689334869385,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6844836956521738,
                        "train_loss": 3.4170100068223888,
                        "val_acc": 0.7086206896551724,
                        "val_ce_original": 0.7662127306063969,
                        "val_ce_sample_weighted": 0.7750700244615818
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.88300895690918,
                      "learning_rate": 0.001,
                      "train_acc": 0.6777173913043478,
                      "train_loss": 3.3887182556349655,
                      "val_acc": 0.7209051724137931,
                      "val_ce_original": 0.7547663768132528,
                      "val_ce_sample_weighted": 0.7629964906593849
                    },
                    "selected_epoch": 100,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed4-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.152674150466918,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.49728260869565216,
                        "train_loss": 4.6637615031209485,
                        "val_acc": 0.5686422413793103,
                        "val_ce_original": 1.0857545049985249,
                        "val_ce_sample_weighted": 1.0922314580144552
                      },
                      "11-20": {
                        "gradient_l2": 14.215762519836426,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6113043478260869,
                        "train_loss": 3.9951699454208907,
                        "val_acc": 0.6617456896551724,
                        "val_ce_original": 0.8972239293654759,
                        "val_ce_sample_weighted": 0.903128753653888
                      },
                      "21-30": {
                        "gradient_l2": 16.069119930267334,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6433695652173913,
                        "train_loss": 3.7492307194348036,
                        "val_acc": 0.6893318965517242,
                        "val_ce_original": 0.8377495785554251,
                        "val_ce_sample_weighted": 0.8426238096993546
                      },
                      "81-90": {
                        "gradient_l2": 14.246643352508546,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7068206521739131,
                        "train_loss": 3.2313778231883874,
                        "val_acc": 0.7405172413793103,
                        "val_ce_original": 0.7190071398019791,
                        "val_ce_sample_weighted": 0.7255570750812004
                      },
                      "91-100": {
                        "gradient_l2": 15.650014781951905,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7106521739130435,
                        "train_loss": 3.204331000508933,
                        "val_acc": 0.7469827586206896,
                        "val_ce_original": 0.7087892645597458,
                        "val_ce_sample_weighted": 0.7152742190607663
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.3559627532959,
                      "learning_rate": 0.001,
                      "train_acc": 0.6978260869565217,
                      "train_loss": 3.263476984254245,
                      "val_acc": 0.759698275862069,
                      "val_ce_original": 0.7106103758017223,
                      "val_ce_sample_weighted": 0.7167534725419407
                    },
                    "selected_epoch": 84,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed4-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.112518787384033,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5002445652173912,
                        "train_loss": 4.651779439942589,
                        "val_acc": 0.5538793103448276,
                        "val_ce_original": 1.084165011246999,
                        "val_ce_sample_weighted": 1.0899676281830362
                      },
                      "11-20": {
                        "gradient_l2": 12.852810764312744,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6114402173913044,
                        "train_loss": 3.9734429367657365,
                        "val_acc": 0.6468749999999999,
                        "val_ce_original": 0.8993320977687835,
                        "val_ce_sample_weighted": 0.9055010719545955
                      },
                      "21-30": {
                        "gradient_l2": 15.485368919372558,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6417663043478262,
                        "train_loss": 3.73045373045165,
                        "val_acc": 0.6705818965517242,
                        "val_ce_original": 0.8414483328660329,
                        "val_ce_sample_weighted": 0.8465601275707113
                      },
                      "81-90": {
                        "gradient_l2": 13.965997505187989,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7080163043478261,
                        "train_loss": 3.2002006349892453,
                        "val_acc": 0.7167025862068966,
                        "val_ce_original": 0.7307200509309769,
                        "val_ce_sample_weighted": 0.7386362807504063
                      },
                      "91-100": {
                        "gradient_l2": 15.545631217956544,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7146467391304349,
                        "train_loss": 3.1641365869291898,
                        "val_acc": 0.7244612068965517,
                        "val_ce_original": 0.7171320901314417,
                        "val_ce_sample_weighted": 0.7250553389047754
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.194196701049805,
                      "learning_rate": 0.001,
                      "train_acc": 0.7135869565217391,
                      "train_loss": 3.225367615962851,
                      "val_acc": 0.740301724137931,
                      "val_ce_original": 0.7193049232165019,
                      "val_ce_sample_weighted": 0.7264510804209215
                    },
                    "selected_epoch": 84,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed4-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.109011268615722,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5058967391304348,
                        "train_loss": 4.6309332901033855,
                        "val_acc": 0.5723060344827585,
                        "val_ce_original": 1.0696362980206806,
                        "val_ce_sample_weighted": 1.075648983799178
                      },
                      "11-20": {
                        "gradient_l2": 13.677936935424805,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6183695652173913,
                        "train_loss": 3.9239256258668567,
                        "val_acc": 0.669396551724138,
                        "val_ce_original": 0.8676662941773733,
                        "val_ce_sample_weighted": 0.8738767969197239
                      },
                      "21-30": {
                        "gradient_l2": 16.13272371292114,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.648695652173913,
                        "train_loss": 3.661221475025703,
                        "val_acc": 0.7096982758620689,
                        "val_ce_original": 0.7944807432095209,
                        "val_ce_sample_weighted": 0.7979521934328407
                      },
                      "81-90": {
                        "gradient_l2": 17.053243350982665,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7186141304347826,
                        "train_loss": 3.1089150313673346,
                        "val_acc": 0.7502155172413792,
                        "val_ce_original": 0.681448816160361,
                        "val_ce_sample_weighted": 0.6843877365876888
                      },
                      "91-100": {
                        "gradient_l2": 17.05013151168823,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7266576086956522,
                        "train_loss": 3.070587618186556,
                        "val_acc": 0.746875,
                        "val_ce_original": 0.6745245653390886,
                        "val_ce_sample_weighted": 0.6780210778631013
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.147321701049805,
                      "learning_rate": 0.001,
                      "train_acc": 0.7157608695652173,
                      "train_loss": 3.095923867718927,
                      "val_acc": 0.7672413793103449,
                      "val_ce_original": 0.6735845963160197,
                      "val_ce_sample_weighted": 0.6746742375965776
                    },
                    "selected_epoch": 88,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed4-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.461648416519164,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4945380434782608,
                        "train_loss": 4.662186825686487,
                        "val_acc": 0.5424568965517242,
                        "val_ce_original": 1.0954980782667798,
                        "val_ce_sample_weighted": 1.1014958652956732
                      },
                      "11-20": {
                        "gradient_l2": 13.030876064300537,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5987228260869566,
                        "train_loss": 4.028175929908095,
                        "val_acc": 0.6314655172413793,
                        "val_ce_original": 0.9282079247633617,
                        "val_ce_sample_weighted": 0.9348541185773653
                      },
                      "21-30": {
                        "gradient_l2": 13.731956195831298,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6260054347826086,
                        "train_loss": 3.8234156785340145,
                        "val_acc": 0.6635775862068967,
                        "val_ce_original": 0.8768034193913141,
                        "val_ce_sample_weighted": 0.8819897859260954
                      },
                      "81-90": {
                        "gradient_l2": 13.892573642730714,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6925,
                        "train_loss": 3.305976964687479,
                        "val_acc": 0.700969827586207,
                        "val_ce_original": 0.772546574473381,
                        "val_ce_sample_weighted": 0.7777207240976136
                      },
                      "91-100": {
                        "gradient_l2": 14.734352970123291,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6948641304347827,
                        "train_loss": 3.2777207477339383,
                        "val_acc": 0.7094827586206897,
                        "val_ce_original": 0.7645793690284093,
                        "val_ce_sample_weighted": 0.7700478691479256
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.439233779907227,
                      "learning_rate": 0.001,
                      "train_acc": 0.6894021739130435,
                      "train_loss": 3.3133459214506478,
                      "val_acc": 0.7252155172413793,
                      "val_ce_original": 0.7532280464967092,
                      "val_ce_sample_weighted": 0.7583553914366097
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed4-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.20363254547119,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4701630434782609,
                        "train_loss": 4.8072731075615724,
                        "val_acc": 0.519073275862069,
                        "val_ce_original": 1.1406488267580668,
                        "val_ce_sample_weighted": 1.1474350651790357
                      },
                      "11-20": {
                        "gradient_l2": 11.991061973571778,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5782065217391305,
                        "train_loss": 4.226115158097498,
                        "val_acc": 0.6200431034482758,
                        "val_ce_original": 0.975342518289884,
                        "val_ce_sample_weighted": 0.985550847135741
                      },
                      "21-30": {
                        "gradient_l2": 13.246404075622559,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.611875,
                        "train_loss": 3.975877199912893,
                        "val_acc": 0.6553879310344827,
                        "val_ce_original": 0.9106582727034886,
                        "val_ce_sample_weighted": 0.920870153451788
                      },
                      "81-90": {
                        "gradient_l2": 14.205461883544922,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6855434782608696,
                        "train_loss": 3.390000707527687,
                        "val_acc": 0.710344827586207,
                        "val_ce_original": 0.7817584451039632,
                        "val_ce_sample_weighted": 0.7925032184041779
                      },
                      "91-100": {
                        "gradient_l2": 15.971131801605225,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6924184782608696,
                        "train_loss": 3.367581794590785,
                        "val_acc": 0.7096982758620689,
                        "val_ce_original": 0.7724657961726189,
                        "val_ce_sample_weighted": 0.7834549459917792
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.266356468200684,
                      "learning_rate": 0.001,
                      "train_acc": 0.6847826086956522,
                      "train_loss": 3.364329140761803,
                      "val_acc": 0.7306034482758621,
                      "val_ce_original": 0.7750725905100505,
                      "val_ce_sample_weighted": 0.7867893268322123
                    },
                    "selected_epoch": 85,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed4-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.683761930465698,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.48706521739130426,
                        "train_loss": 4.739529663940956,
                        "val_acc": 0.5401939655172414,
                        "val_ce_original": 1.1134665671984356,
                        "val_ce_sample_weighted": 1.1235167729443516
                      },
                      "11-20": {
                        "gradient_l2": 13.837244606018066,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5912771739130435,
                        "train_loss": 4.1021562272104735,
                        "val_acc": 0.6330818965517241,
                        "val_ce_original": 0.9490513706207274,
                        "val_ce_sample_weighted": 0.9627251890198938
                      },
                      "21-30": {
                        "gradient_l2": 15.63899850845337,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6242934782608696,
                        "train_loss": 3.8381686490157554,
                        "val_acc": 0.6645474137931033,
                        "val_ce_original": 0.883642121354739,
                        "val_ce_sample_weighted": 0.8979551158074676
                      },
                      "81-90": {
                        "gradient_l2": 14.784440898895264,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6902717391304348,
                        "train_loss": 3.316421195145311,
                        "val_acc": 0.7065732758620689,
                        "val_ce_original": 0.7758024384578069,
                        "val_ce_sample_weighted": 0.7888912984009446
                      },
                      "91-100": {
                        "gradient_l2": 14.918730354309082,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6929891304347826,
                        "train_loss": 3.292011547910756,
                        "val_acc": 0.7046336206896552,
                        "val_ce_original": 0.7763879408439,
                        "val_ce_sample_weighted": 0.7891682276438023
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.703304290771484,
                      "learning_rate": 0.001,
                      "train_acc": 0.6972826086956522,
                      "train_loss": 3.2683220115201226,
                      "val_acc": 0.7209051724137931,
                      "val_ce_original": 0.7588134944438935,
                      "val_ce_sample_weighted": 0.7700702486367061
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed0-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.27901782989502,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4832065217391304,
                        "train_loss": 5.77209621544542,
                        "val_acc": 0.5338362068965518,
                        "val_ce_original": 1.1308502880732216,
                        "val_ce_sample_weighted": 1.13647921989704
                      },
                      "11-20": {
                        "gradient_l2": 12.227150058746338,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5941032608695651,
                        "train_loss": 5.002635066262608,
                        "val_acc": 0.6502155172413794,
                        "val_ce_original": 0.9360313804944356,
                        "val_ce_sample_weighted": 0.9420218697909652
                      },
                      "21-30": {
                        "gradient_l2": 13.379547595977783,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6329076086956522,
                        "train_loss": 4.670202435296157,
                        "val_acc": 0.6807112068965517,
                        "val_ce_original": 0.8632803755998613,
                        "val_ce_sample_weighted": 0.869268575619007
                      },
                      "81-90": {
                        "gradient_l2": 13.321531105041505,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6986141304347827,
                        "train_loss": 4.021779735334989,
                        "val_acc": 0.7232758620689654,
                        "val_ce_original": 0.7504892275730768,
                        "val_ce_sample_weighted": 0.7576936757770077
                      },
                      "91-100": {
                        "gradient_l2": 15.108937549591065,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6998369565217392,
                        "train_loss": 3.9884029199337143,
                        "val_acc": 0.7225215517241379,
                        "val_ce_original": 0.7428952246904373,
                        "val_ce_sample_weighted": 0.7501377972035572
                      }
                    },
                    "selected": {
                      "gradient_l2": 35.42824935913086,
                      "learning_rate": 0.001,
                      "train_acc": 0.6932065217391304,
                      "train_loss": 4.064411393527327,
                      "val_acc": 0.7381465517241379,
                      "val_ce_original": 0.7493593573570252,
                      "val_ce_sample_weighted": 0.7555274860612278
                    },
                    "selected_epoch": 74,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed0-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.136180353164672,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5098641304347826,
                        "train_loss": 5.602706227631405,
                        "val_acc": 0.5632543103448275,
                        "val_ce_original": 1.0914836124579113,
                        "val_ce_sample_weighted": 1.0937248589663668
                      },
                      "11-20": {
                        "gradient_l2": 12.469101810455323,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6238586956521739,
                        "train_loss": 4.8037503974191065,
                        "val_acc": 0.6778017241379309,
                        "val_ce_original": 0.8919179403781892,
                        "val_ce_sample_weighted": 0.8932545497499664
                      },
                      "21-30": {
                        "gradient_l2": 14.800132942199706,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6627717391304349,
                        "train_loss": 4.489857309440086,
                        "val_acc": 0.7082974137931035,
                        "val_ce_original": 0.817170987725258,
                        "val_ce_sample_weighted": 0.8190668225288391
                      },
                      "81-90": {
                        "gradient_l2": 14.900366687774659,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7278260869565217,
                        "train_loss": 3.8038840326769603,
                        "val_acc": 0.7640086206896551,
                        "val_ce_original": 0.6881053404013315,
                        "val_ce_sample_weighted": 0.6933942200808689
                      },
                      "91-100": {
                        "gradient_l2": 15.845970153808594,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.730679347826087,
                        "train_loss": 3.768561427757658,
                        "val_acc": 0.7678879310344827,
                        "val_ce_original": 0.6806205773353577,
                        "val_ce_sample_weighted": 0.6856842063624283
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.118687629699707,
                      "learning_rate": 0.001,
                      "train_acc": 0.7353260869565217,
                      "train_loss": 3.7812699572793367,
                      "val_acc": 0.7801724137931034,
                      "val_ce_original": 0.6915031969547272,
                      "val_ce_sample_weighted": 0.6960092104714493
                    },
                    "selected_epoch": 85,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed0-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.278087377548218,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.46635869565217397,
                        "train_loss": 5.809974600528848,
                        "val_acc": 0.5130387931034484,
                        "val_ce_original": 1.1553273566563924,
                        "val_ce_sample_weighted": 1.1601090531924676
                      },
                      "11-20": {
                        "gradient_l2": 11.671727275848388,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5777989130434783,
                        "train_loss": 5.090973144564136,
                        "val_acc": 0.6273706896551725,
                        "val_ce_original": 0.9776606408754984,
                        "val_ce_sample_weighted": 0.9833002758437189
                      },
                      "21-30": {
                        "gradient_l2": 12.624780559539795,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6166032608695652,
                        "train_loss": 4.794192275507696,
                        "val_acc": 0.6547413793103448,
                        "val_ce_original": 0.9113030175367992,
                        "val_ce_sample_weighted": 0.9169918321329972
                      },
                      "81-90": {
                        "gradient_l2": 13.86773853302002,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6832065217391305,
                        "train_loss": 4.104672067740868,
                        "val_acc": 0.7043103448275863,
                        "val_ce_original": 0.7967558467388153,
                        "val_ce_sample_weighted": 0.8032317303378006
                      },
                      "91-100": {
                        "gradient_l2": 13.95286054611206,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6839402173913044,
                        "train_loss": 4.072174385909376,
                        "val_acc": 0.7081896551724138,
                        "val_ce_original": 0.7870304985841117,
                        "val_ce_sample_weighted": 0.7935528270129499
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.359407424926758,
                      "learning_rate": 0.001,
                      "train_acc": 0.6932065217391304,
                      "train_loss": 4.071711120934322,
                      "val_acc": 0.7198275862068966,
                      "val_ce_original": 0.7965052445729573,
                      "val_ce_sample_weighted": 0.8020083739839751
                    },
                    "selected_epoch": 88,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed0-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.742220640182495,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4996739130434783,
                        "train_loss": 5.673306230018879,
                        "val_acc": 0.5464439655172414,
                        "val_ce_original": 1.1092057653268177,
                        "val_ce_sample_weighted": 1.1128930285059173
                      },
                      "11-20": {
                        "gradient_l2": 12.426309585571289,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6141032608695652,
                        "train_loss": 4.86933105567406,
                        "val_acc": 0.6684267241379309,
                        "val_ce_original": 0.9028090266386668,
                        "val_ce_sample_weighted": 0.9069599096117349
                      },
                      "21-30": {
                        "gradient_l2": 13.445975208282471,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6510869565217392,
                        "train_loss": 4.55257543695384,
                        "val_acc": 0.6926724137931035,
                        "val_ce_original": 0.8426111483573914,
                        "val_ce_sample_weighted": 0.8463725758009943
                      },
                      "81-90": {
                        "gradient_l2": 15.166963386535645,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.711929347826087,
                        "train_loss": 3.8966210525611347,
                        "val_acc": 0.7390086206896551,
                        "val_ce_original": 0.7275780663887661,
                        "val_ce_sample_weighted": 0.7310992306676405
                      },
                      "91-100": {
                        "gradient_l2": 15.299209499359131,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7154076086956521,
                        "train_loss": 3.8541704058647155,
                        "val_acc": 0.7399784482758621,
                        "val_ce_original": 0.7285807448625565,
                        "val_ce_sample_weighted": 0.7324105803308816
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.077329635620117,
                      "learning_rate": 0.001,
                      "train_acc": 0.7021739130434783,
                      "train_loss": 3.9015801199551285,
                      "val_acc": 0.7532327586206896,
                      "val_ce_original": 0.7145062685012817,
                      "val_ce_sample_weighted": 0.7177539570578213
                    },
                    "selected_epoch": 84,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed0-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.012274265289307,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5028260869565218,
                        "train_loss": 5.630499531482828,
                        "val_acc": 0.5493534482758621,
                        "val_ce_original": 1.1061593786875406,
                        "val_ce_sample_weighted": 1.108096887119885
                      },
                      "11-20": {
                        "gradient_l2": 11.911982345581055,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6065760869565218,
                        "train_loss": 4.8713455438613895,
                        "val_acc": 0.6501077586206897,
                        "val_ce_original": 0.924811453819275,
                        "val_ce_sample_weighted": 0.926253529869277
                      },
                      "21-30": {
                        "gradient_l2": 12.911601161956787,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6451630434782608,
                        "train_loss": 4.545786954616679,
                        "val_acc": 0.6832974137931035,
                        "val_ce_original": 0.8558521099885305,
                        "val_ce_sample_weighted": 0.857313181202987
                      },
                      "81-90": {
                        "gradient_l2": 13.542352199554443,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7108152173913044,
                        "train_loss": 3.8645916297517973,
                        "val_acc": 0.7348060344827586,
                        "val_ce_original": 0.7396033932765326,
                        "val_ce_sample_weighted": 0.7422968987760872
                      },
                      "91-100": {
                        "gradient_l2": 13.891719150543214,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7166032608695652,
                        "train_loss": 3.8191014524163878,
                        "val_acc": 0.730603448275862,
                        "val_ce_original": 0.7364967628320058,
                        "val_ce_sample_weighted": 0.7383467059710931
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.959171295166016,
                      "learning_rate": 0.001,
                      "train_acc": 0.7125,
                      "train_loss": 3.8658817389915727,
                      "val_acc": 0.7456896551724138,
                      "val_ce_original": 0.7272393465042114,
                      "val_ce_sample_weighted": 0.7331239170041578
                    },
                    "selected_epoch": 87,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed0-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.85883650779724,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4969021739130435,
                        "train_loss": 5.649316333080161,
                        "val_acc": 0.5523706896551724,
                        "val_ce_original": 1.1057062037785848,
                        "val_ce_sample_weighted": 1.109260294355195
                      },
                      "11-20": {
                        "gradient_l2": 13.092040538787842,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6167119565217392,
                        "train_loss": 4.8261914598530735,
                        "val_acc": 0.6671336206896552,
                        "val_ce_original": 0.9075884437561035,
                        "val_ce_sample_weighted": 0.912431440065647
                      },
                      "21-30": {
                        "gradient_l2": 15.90009183883667,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6601630434782608,
                        "train_loss": 4.472610330992731,
                        "val_acc": 0.7061422413793104,
                        "val_ce_original": 0.8203726410865784,
                        "val_ce_sample_weighted": 0.8248925533787957
                      },
                      "81-90": {
                        "gradient_l2": 16.732287883758545,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7255706521739131,
                        "train_loss": 3.766536942432667,
                        "val_acc": 0.7484913793103448,
                        "val_ce_original": 0.6830837386846543,
                        "val_ce_sample_weighted": 0.6893893917059076
                      },
                      "91-100": {
                        "gradient_l2": 15.655038642883301,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.731820652173913,
                        "train_loss": 3.708761436774813,
                        "val_acc": 0.7493534482758621,
                        "val_ce_original": 0.6805300082763035,
                        "val_ce_sample_weighted": 0.6860363087777434
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.832944869995117,
                      "learning_rate": 0.001,
                      "train_acc": 0.7236413043478261,
                      "train_loss": 3.7730270829694024,
                      "val_acc": 0.7586206896551724,
                      "val_ce_original": 0.6772812704245249,
                      "val_ce_sample_weighted": 0.6814185237062389
                    },
                    "selected_epoch": 85,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed0-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.610439491271972,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4979347826086956,
                        "train_loss": 5.660764530609393,
                        "val_acc": 0.5407327586206897,
                        "val_ce_original": 1.117762084007263,
                        "val_ce_sample_weighted": 1.1199009558250164
                      },
                      "11-20": {
                        "gradient_l2": 11.662549018859863,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5896195652173913,
                        "train_loss": 4.957995672061526,
                        "val_acc": 0.6308189655172415,
                        "val_ce_original": 0.9583714063962301,
                        "val_ce_sample_weighted": 0.9606698987812832
                      },
                      "21-30": {
                        "gradient_l2": 13.92010726928711,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6291576086956522,
                        "train_loss": 4.649490637203743,
                        "val_acc": 0.662823275862069,
                        "val_ce_original": 0.8940368167559306,
                        "val_ce_sample_weighted": 0.8964711752431146
                      },
                      "81-90": {
                        "gradient_l2": 14.758451080322265,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6972010869565218,
                        "train_loss": 3.978786583604484,
                        "val_acc": 0.7339439655172415,
                        "val_ce_original": 0.7507281943162283,
                        "val_ce_sample_weighted": 0.7553811667294337
                      },
                      "91-100": {
                        "gradient_l2": 15.856017112731934,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7040217391304349,
                        "train_loss": 3.917116513745538,
                        "val_acc": 0.734698275862069,
                        "val_ce_original": 0.7425787234306334,
                        "val_ce_sample_weighted": 0.7464852978443276
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.504150390625,
                      "learning_rate": 0.001,
                      "train_acc": 0.6975543478260869,
                      "train_loss": 3.974966961762001,
                      "val_acc": 0.7532327586206896,
                      "val_ce_original": 0.7487785677115123,
                      "val_ce_sample_weighted": 0.7525601818643767
                    },
                    "selected_epoch": 86,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed0-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.591277456283569,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4773097826086956,
                        "train_loss": 5.807648089836384,
                        "val_acc": 0.5297413793103448,
                        "val_ce_original": 1.1440265838305157,
                        "val_ce_sample_weighted": 1.1470928249687984
                      },
                      "11-20": {
                        "gradient_l2": 11.306567478179932,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5840489130434783,
                        "train_loss": 5.119259714258129,
                        "val_acc": 0.6262931034482759,
                        "val_ce_original": 0.9723167614142099,
                        "val_ce_sample_weighted": 0.9771962770100299
                      },
                      "21-30": {
                        "gradient_l2": 15.292653369903565,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6219836956521739,
                        "train_loss": 4.787684336612965,
                        "val_acc": 0.6607758620689654,
                        "val_ce_original": 0.897832061847051,
                        "val_ce_sample_weighted": 0.9035487497675009
                      },
                      "81-90": {
                        "gradient_l2": 14.822867298126221,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6870108695652173,
                        "train_loss": 4.119475393048647,
                        "val_acc": 0.7164870689655173,
                        "val_ce_original": 0.7688352914651235,
                        "val_ce_sample_weighted": 0.7762274146080017
                      },
                      "91-100": {
                        "gradient_l2": 15.792931652069091,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6889130434782609,
                        "train_loss": 4.088388328716673,
                        "val_acc": 0.7177801724137931,
                        "val_ce_original": 0.7656205636262895,
                        "val_ce_sample_weighted": 0.7733134830820149
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.953624725341797,
                      "learning_rate": 0.001,
                      "train_acc": 0.6978260869565217,
                      "train_loss": 4.0299412752019945,
                      "val_acc": 0.7295258620689655,
                      "val_ce_original": 0.7659268021583557,
                      "val_ce_sample_weighted": 0.7740288705661379
                    },
                    "selected_epoch": 99,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed0-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.43885817527771,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4860869565217391,
                        "train_loss": 5.7537432448617345,
                        "val_acc": 0.5324353448275863,
                        "val_ce_original": 1.1178399439652762,
                        "val_ce_sample_weighted": 1.127787438959911
                      },
                      "11-20": {
                        "gradient_l2": 13.539115905761719,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5879076086956522,
                        "train_loss": 5.05062295979467,
                        "val_acc": 0.6404094827586206,
                        "val_ce_original": 0.9433033529917398,
                        "val_ce_sample_weighted": 0.9574206746857744
                      },
                      "21-30": {
                        "gradient_l2": 12.270743370056152,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6216576086956522,
                        "train_loss": 4.747794099922839,
                        "val_acc": 0.6681034482758621,
                        "val_ce_original": 0.8870435776313146,
                        "val_ce_sample_weighted": 0.9015062900452777
                      },
                      "81-90": {
                        "gradient_l2": 13.387508296966553,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6887771739130434,
                        "train_loss": 4.039178537089249,
                        "val_acc": 0.7205818965517241,
                        "val_ce_original": 0.7716997961203258,
                        "val_ce_sample_weighted": 0.7868587412710848
                      },
                      "91-100": {
                        "gradient_l2": 15.132991218566895,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6961141304347827,
                        "train_loss": 3.9913486538262206,
                        "val_acc": 0.7268318965517241,
                        "val_ce_original": 0.7599345948298774,
                        "val_ce_sample_weighted": 0.7745588404351269
                      }
                    },
                    "selected": {
                      "gradient_l2": 11.848636627197266,
                      "learning_rate": 0.001,
                      "train_acc": 0.6945652173913044,
                      "train_loss": 3.985584464566461,
                      "val_acc": 0.7370689655172413,
                      "val_ce_original": 0.7547508656978608,
                      "val_ce_sample_weighted": 0.7695168123163026
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed4-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.304138469696046,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4870380434782608,
                        "train_loss": 5.731127993813876,
                        "val_acc": 0.5420258620689655,
                        "val_ce_original": 1.1114031505584716,
                        "val_ce_sample_weighted": 1.1189708941969378
                      },
                      "11-20": {
                        "gradient_l2": 13.884219360351562,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6009782608695652,
                        "train_loss": 4.969695791293835,
                        "val_acc": 0.6389008620689655,
                        "val_ce_original": 0.9297039260466894,
                        "val_ce_sample_weighted": 0.938751526742146
                      },
                      "21-30": {
                        "gradient_l2": 14.205115032196044,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6309510869565218,
                        "train_loss": 4.7088221167695945,
                        "val_acc": 0.6540948275862069,
                        "val_ce_original": 0.8814529466629027,
                        "val_ce_sample_weighted": 0.88898028155853
                      },
                      "81-90": {
                        "gradient_l2": 13.986709594726562,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6968478260869565,
                        "train_loss": 4.056467043120286,
                        "val_acc": 0.7144396551724139,
                        "val_ce_original": 0.7629851746559142,
                        "val_ce_sample_weighted": 0.7710472893098305
                      },
                      "91-100": {
                        "gradient_l2": 15.080037117004395,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7016847826086957,
                        "train_loss": 4.023764146196432,
                        "val_acc": 0.7119612068965517,
                        "val_ce_original": 0.757629571457704,
                        "val_ce_sample_weighted": 0.7665310237942072
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.090686798095703,
                      "learning_rate": 0.001,
                      "train_acc": 0.6951086956521739,
                      "train_loss": 4.058838203035552,
                      "val_acc": 0.7306034482758621,
                      "val_ce_original": 0.7549006660779317,
                      "val_ce_sample_weighted": 0.7634498456428791
                    },
                    "selected_epoch": 81,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed4-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.129274225234985,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5041032608695653,
                        "train_loss": 5.599161840307302,
                        "val_acc": 0.5618534482758621,
                        "val_ce_original": 1.0807511246204373,
                        "val_ce_sample_weighted": 1.0864822628169222
                      },
                      "11-20": {
                        "gradient_l2": 13.652309131622314,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6244836956521739,
                        "train_loss": 4.79493359121783,
                        "val_acc": 0.6589439655172413,
                        "val_ce_original": 0.8957581530014673,
                        "val_ce_sample_weighted": 0.9020190232786638
                      },
                      "21-30": {
                        "gradient_l2": 14.401321029663086,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6591576086956522,
                        "train_loss": 4.483334230965582,
                        "val_acc": 0.6901939655172413,
                        "val_ce_original": 0.8293517770369847,
                        "val_ce_sample_weighted": 0.8343912056807813
                      },
                      "81-90": {
                        "gradient_l2": 15.625728988647461,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7303532608695653,
                        "train_loss": 3.7766831282911633,
                        "val_acc": 0.7496767241379312,
                        "val_ce_original": 0.708818411429723,
                        "val_ce_sample_weighted": 0.71369558120596
                      },
                      "91-100": {
                        "gradient_l2": 16.383359241485596,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7314673913043478,
                        "train_loss": 3.7375389284101024,
                        "val_acc": 0.7464439655172413,
                        "val_ce_original": 0.7072716744740805,
                        "val_ce_sample_weighted": 0.7124104390884268
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.323246002197266,
                      "learning_rate": 0.001,
                      "train_acc": 0.7404891304347826,
                      "train_loss": 3.7496434491256188,
                      "val_acc": 0.759698275862069,
                      "val_ce_original": 0.7059295972188314,
                      "val_ce_sample_weighted": 0.711121653688365
                    },
                    "selected_epoch": 83,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed4-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.738963222503662,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.46869565217391307,
                        "train_loss": 5.786594950741734,
                        "val_acc": 0.5276939655172412,
                        "val_ce_original": 1.1338821645577748,
                        "val_ce_sample_weighted": 1.141495694990816
                      },
                      "11-20": {
                        "gradient_l2": 12.26899242401123,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5802445652173913,
                        "train_loss": 5.080312674621056,
                        "val_acc": 0.6172413793103448,
                        "val_ce_original": 0.9625659594933191,
                        "val_ce_sample_weighted": 0.9722774080161392
                      },
                      "21-30": {
                        "gradient_l2": 14.64739923477173,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6182065217391305,
                        "train_loss": 4.774216303743165,
                        "val_acc": 0.6479525862068966,
                        "val_ce_original": 0.8997462288538616,
                        "val_ce_sample_weighted": 0.9080695912755768
                      },
                      "81-90": {
                        "gradient_l2": 15.0619722366333,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6875,
                        "train_loss": 4.0887385713643045,
                        "val_acc": 0.6992456896551724,
                        "val_ce_original": 0.7698439226547876,
                        "val_ce_sample_weighted": 0.7804142426827859
                      },
                      "91-100": {
                        "gradient_l2": 15.693235969543457,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6922282608695652,
                        "train_loss": 4.058477554650142,
                        "val_acc": 0.7062499999999999,
                        "val_ce_original": 0.7649652457237244,
                        "val_ce_sample_weighted": 0.7747592560176193
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.545438766479492,
                      "learning_rate": 0.001,
                      "train_acc": 0.7010869565217391,
                      "train_loss": 4.022560271723517,
                      "val_acc": 0.7176724137931034,
                      "val_ce_original": 0.7534006853898366,
                      "val_ce_sample_weighted": 0.7648670755583664
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed4-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.553951025009155,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4965489130434782,
                        "train_loss": 5.6529561782705375,
                        "val_acc": 0.5670258620689655,
                        "val_ce_original": 1.086359108686447,
                        "val_ce_sample_weighted": 1.0935153455569826
                      },
                      "11-20": {
                        "gradient_l2": 13.716665744781494,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6196467391304348,
                        "train_loss": 4.865825013456673,
                        "val_acc": 0.6661637931034483,
                        "val_ce_original": 0.8935357753435772,
                        "val_ce_sample_weighted": 0.9003911887777264
                      },
                      "21-30": {
                        "gradient_l2": 16.948605155944826,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6489673913043478,
                        "train_loss": 4.580025296786736,
                        "val_acc": 0.6918103448275863,
                        "val_ce_original": 0.8348082166910171,
                        "val_ce_sample_weighted": 0.840030982987634
                      },
                      "81-90": {
                        "gradient_l2": 14.648005867004395,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7092391304347827,
                        "train_loss": 3.9158227661560323,
                        "val_acc": 0.7405172413793103,
                        "val_ce_original": 0.7180108039577802,
                        "val_ce_sample_weighted": 0.7258473737486477
                      },
                      "91-100": {
                        "gradient_l2": 16.05566511154175,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7111956521739131,
                        "train_loss": 3.8892166602200477,
                        "val_acc": 0.7456896551724139,
                        "val_ce_original": 0.710262467265129,
                        "val_ce_sample_weighted": 0.7175874729608667
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.407597541809082,
                      "learning_rate": 0.001,
                      "train_acc": 0.7133152173913043,
                      "train_loss": 3.8643755378394293,
                      "val_acc": 0.7586206896551724,
                      "val_ce_original": 0.6956806103388469,
                      "val_ce_sample_weighted": 0.7018262517863306
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed4-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.760926628112793,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4994021739130434,
                        "train_loss": 5.623395272781109,
                        "val_acc": 0.5533405172413793,
                        "val_ce_original": 1.084568656285604,
                        "val_ce_sample_weighted": 1.0902269151704067
                      },
                      "11-20": {
                        "gradient_l2": 12.934757232666016,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6161684782608695,
                        "train_loss": 4.8472252516910945,
                        "val_acc": 0.643426724137931,
                        "val_ce_original": 0.9000183508793512,
                        "val_ce_sample_weighted": 0.9061525355125296
                      },
                      "21-30": {
                        "gradient_l2": 15.789285564422608,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6473369565217391,
                        "train_loss": 4.560364081530735,
                        "val_acc": 0.6685344827586207,
                        "val_ce_original": 0.8454772108793259,
                        "val_ce_sample_weighted": 0.8507826593415491
                      },
                      "81-90": {
                        "gradient_l2": 13.62137336730957,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7201358695652174,
                        "train_loss": 3.845825426742949,
                        "val_acc": 0.7183189655172414,
                        "val_ce_original": 0.7284111275275549,
                        "val_ce_sample_weighted": 0.735759360934126
                      },
                      "91-100": {
                        "gradient_l2": 16.091232585906983,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7233423913043479,
                        "train_loss": 3.8069192212203453,
                        "val_acc": 0.7177801724137931,
                        "val_ce_original": 0.7152946625153225,
                        "val_ce_sample_weighted": 0.7230917402382555
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.114808082580566,
                      "learning_rate": 0.001,
                      "train_acc": 0.7298913043478261,
                      "train_loss": 3.830996953207871,
                      "val_acc": 0.7306034482758621,
                      "val_ce_original": 0.7111576298872629,
                      "val_ce_sample_weighted": 0.7183119243588941
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed4-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.948580312728883,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5032336956521739,
                        "train_loss": 5.609205372580166,
                        "val_acc": 0.571875,
                        "val_ce_original": 1.0707557443777722,
                        "val_ce_sample_weighted": 1.077069257456681
                      },
                      "11-20": {
                        "gradient_l2": 14.018598079681396,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6215217391304348,
                        "train_loss": 4.818679276417042,
                        "val_acc": 0.6647629310344827,
                        "val_ce_original": 0.8714154342810314,
                        "val_ce_sample_weighted": 0.8788655445493501
                      },
                      "21-30": {
                        "gradient_l2": 16.309660053253175,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6561413043478261,
                        "train_loss": 4.502136743890828,
                        "val_acc": 0.7025862068965516,
                        "val_ce_original": 0.7981409444411596,
                        "val_ce_sample_weighted": 0.8028135441500565
                      },
                      "81-90": {
                        "gradient_l2": 16.197090530395506,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7223913043478262,
                        "train_loss": 3.8083657564788025,
                        "val_acc": 0.7505387931034482,
                        "val_ce_original": 0.677173220316569,
                        "val_ce_sample_weighted": 0.6809283252420096
                      },
                      "91-100": {
                        "gradient_l2": 19.541923141479494,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7292391304347826,
                        "train_loss": 3.752928340435028,
                        "val_acc": 0.7490301724137931,
                        "val_ce_original": 0.6678060622016588,
                        "val_ce_sample_weighted": 0.6722272251186698
                      }
                    },
                    "selected": {
                      "gradient_l2": 21.147565841674805,
                      "learning_rate": 0.001,
                      "train_acc": 0.7282608695652174,
                      "train_loss": 3.7487439204906594,
                      "val_acc": 0.7607758620689655,
                      "val_ce_original": 0.6530948489904403,
                      "val_ce_sample_weighted": 0.6586842670522887
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed4-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.58799695968628,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4947826086956521,
                        "train_loss": 5.640514557937096,
                        "val_acc": 0.5423491379310345,
                        "val_ce_original": 1.0945474171638487,
                        "val_ce_sample_weighted": 1.1009769990526397
                      },
                      "11-20": {
                        "gradient_l2": 13.556788158416747,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5969565217391304,
                        "train_loss": 4.935567108516035,
                        "val_acc": 0.6275862068965516,
                        "val_ce_original": 0.9354719422260921,
                        "val_ce_sample_weighted": 0.9431551189258179
                      },
                      "21-30": {
                        "gradient_l2": 14.007128715515137,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6264402173913044,
                        "train_loss": 4.683529394659503,
                        "val_acc": 0.6588362068965516,
                        "val_ce_original": 0.8885400505860648,
                        "val_ce_sample_weighted": 0.8949570370131525
                      },
                      "81-90": {
                        "gradient_l2": 14.67606496810913,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6955434782608696,
                        "train_loss": 3.993724836974308,
                        "val_acc": 0.7106681034482759,
                        "val_ce_original": 0.7741850906610489,
                        "val_ce_sample_weighted": 0.7804534704520785
                      },
                      "91-100": {
                        "gradient_l2": 15.469480514526367,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6989402173913042,
                        "train_loss": 3.9792608113124452,
                        "val_acc": 0.7095905172413793,
                        "val_ce_original": 0.7667424933115641,
                        "val_ce_sample_weighted": 0.7728147504658534
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.25704574584961,
                      "learning_rate": 0.001,
                      "train_acc": 0.7105978260869565,
                      "train_loss": 3.9156907344686576,
                      "val_acc": 0.7241379310344828,
                      "val_ce_original": 0.7551684975624084,
                      "val_ce_sample_weighted": 0.7614336239880529
                    },
                    "selected_epoch": 100,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed4-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.338158369064331,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4730978260869566,
                        "train_loss": 5.789739483800428,
                        "val_acc": 0.5252155172413793,
                        "val_ce_original": 1.1367753235499065,
                        "val_ce_sample_weighted": 1.1444117122683033
                      },
                      "11-20": {
                        "gradient_l2": 11.240560340881348,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5776902173913043,
                        "train_loss": 5.122729547270413,
                        "val_acc": 0.6200431034482758,
                        "val_ce_original": 0.9764278290669124,
                        "val_ce_sample_weighted": 0.9878028086547193
                      },
                      "21-30": {
                        "gradient_l2": 13.71261568069458,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6179347826086957,
                        "train_loss": 4.8265611488243625,
                        "val_acc": 0.6552801724137931,
                        "val_ce_original": 0.9130470875898997,
                        "val_ce_sample_weighted": 0.9248523377138993
                      },
                      "81-90": {
                        "gradient_l2": 13.614446067810059,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6842663043478261,
                        "train_loss": 4.105677050146563,
                        "val_acc": 0.7029094827586208,
                        "val_ce_original": 0.7772440576553346,
                        "val_ce_sample_weighted": 0.7902654535811523
                      },
                      "91-100": {
                        "gradient_l2": 16.273442935943603,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6885326086956521,
                        "train_loss": 4.07272997354639,
                        "val_acc": 0.7078663793103448,
                        "val_ce_original": 0.7725925828019778,
                        "val_ce_sample_weighted": 0.7854310552621709
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.93559455871582,
                      "learning_rate": 0.001,
                      "train_acc": 0.6891304347826087,
                      "train_loss": 4.066905190204752,
                      "val_acc": 0.7209051724137931,
                      "val_ce_original": 0.7640806754430135,
                      "val_ce_sample_weighted": 0.7771117132285545
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-BNCI2014001-seed4-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.787445449829102,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4867934782608696,
                        "train_loss": 5.697255480700525,
                        "val_acc": 0.5436422413793103,
                        "val_ce_original": 1.1117655901114145,
                        "val_ce_sample_weighted": 1.1219353338767744
                      },
                      "11-20": {
                        "gradient_l2": 13.047310256958008,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5973097826086956,
                        "train_loss": 4.969891123113961,
                        "val_acc": 0.627155172413793,
                        "val_ce_original": 0.9511576684315999,
                        "val_ce_sample_weighted": 0.9651007389200144
                      },
                      "21-30": {
                        "gradient_l2": 14.288156032562256,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6320652173913043,
                        "train_loss": 4.685313097772928,
                        "val_acc": 0.6600215517241379,
                        "val_ce_original": 0.8933779646952946,
                        "val_ce_sample_weighted": 0.9072387240056333
                      },
                      "81-90": {
                        "gradient_l2": 15.030884933471679,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.692391304347826,
                        "train_loss": 4.002733030812493,
                        "val_acc": 0.7049568965517242,
                        "val_ce_original": 0.7856878409783046,
                        "val_ce_sample_weighted": 0.7973415669696085
                      },
                      "91-100": {
                        "gradient_l2": 14.365319633483887,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6983152173913043,
                        "train_loss": 3.979428569612831,
                        "val_acc": 0.7050646551724137,
                        "val_ce_original": 0.7836409358183543,
                        "val_ce_sample_weighted": 0.7947904095567505
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.209428787231445,
                      "learning_rate": 0.001,
                      "train_acc": 0.6918478260869565,
                      "train_loss": 3.977844871323684,
                      "val_acc": 0.7165948275862069,
                      "val_ce_original": 0.7671828329563141,
                      "val_ce_sample_weighted": 0.7789687195728565
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  }
                }
              },
              "disposition": "UNCERTAIN_TIMING",
              "fold_metrics": {
                "seed0-outer0": {
                  "C": {
                    "confusion": [
                      [
                        87,
                        24,
                        25,
                        8
                      ],
                      [
                        31,
                        99,
                        9,
                        5
                      ],
                      [
                        7,
                        8,
                        106,
                        23
                      ],
                      [
                        7,
                        3,
                        49,
                        85
                      ]
                    ],
                    "correct": 377,
                    "denominator": 576,
                    "macro_f1_pct": 65.52027672587336,
                    "nll": 0.896735006353011,
                    "pairwise_auc": {
                      "0-1": 0.8328510802469136,
                      "0-2": 0.9541377314814815,
                      "0-3": 0.9387538580246914,
                      "1-2": 0.9622878086419753,
                      "1-3": 0.9602623456790124,
                      "2-3": 0.7883873456790124
                    },
                    "recall_pct": {
                      "0": 60.416666666666664,
                      "1": 68.75,
                      "2": 73.61111111111111,
                      "3": 59.02777777777778
                    }
                  },
                  "D2": {
                    "confusion": [
                      [
                        113,
                        12,
                        16,
                        3
                      ],
                      [
                        37,
                        88,
                        18,
                        1
                      ],
                      [
                        11,
                        7,
                        96,
                        30
                      ],
                      [
                        17,
                        2,
                        48,
                        77
                      ]
                    ],
                    "correct": 374,
                    "denominator": 576,
                    "macro_f1_pct": 64.94275971258068,
                    "nll": 0.9056746607962481,
                    "pairwise_auc": {
                      "0-1": 0.9119405864197531,
                      "0-2": 0.9447820216049383,
                      "0-3": 0.9274691358024691,
                      "1-2": 0.9528838734567902,
                      "1-3": 0.9809992283950617,
                      "2-3": 0.7567515432098766
                    },
                    "recall_pct": {
                      "0": 78.47222222222223,
                      "1": 61.111111111111114,
                      "2": 66.66666666666667,
                      "3": 53.47222222222222
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        102,
                        14,
                        25,
                        3
                      ],
                      [
                        35,
                        92,
                        12,
                        5
                      ],
                      [
                        8,
                        4,
                        105,
                        27
                      ],
                      [
                        19,
                        3,
                        43,
                        79
                      ]
                    ],
                    "correct": 378,
                    "denominator": 576,
                    "macro_f1_pct": 65.72479857115694,
                    "nll": 0.8852463923389465,
                    "pairwise_auc": {
                      "0-1": 0.8881655092592593,
                      "0-2": 0.9478202160493827,
                      "0-3": 0.9333526234567902,
                      "1-2": 0.9656153549382716,
                      "1-3": 0.9701485339506173,
                      "2-3": 0.8095582561728395
                    },
                    "recall_pct": {
                      "0": 70.83333333333333,
                      "1": 63.888888888888886,
                      "2": 72.91666666666667,
                      "3": 54.861111111111114
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        109,
                        11,
                        22,
                        2
                      ],
                      [
                        34,
                        97,
                        11,
                        2
                      ],
                      [
                        11,
                        6,
                        102,
                        25
                      ],
                      [
                        14,
                        2,
                        50,
                        78
                      ]
                    ],
                    "correct": 386,
                    "denominator": 576,
                    "macro_f1_pct": 67.16116323421146,
                    "nll": 0.8626383823347097,
                    "pairwise_auc": {
                      "0-1": 0.910204475308642,
                      "0-2": 0.9450713734567902,
                      "0-3": 0.9442515432098766,
                      "1-2": 0.9696662808641975,
                      "1-3": 0.9816261574074074,
                      "2-3": 0.7879533179012346
                    },
                    "recall_pct": {
                      "0": 75.69444444444444,
                      "1": 67.36111111111111,
                      "2": 70.83333333333333,
                      "3": 54.166666666666664
                    }
                  }
                },
                "seed0-outer1": {
                  "C": {
                    "confusion": [
                      [
                        49,
                        19,
                        56,
                        20
                      ],
                      [
                        17,
                        50,
                        54,
                        23
                      ],
                      [
                        10,
                        10,
                        101,
                        23
                      ],
                      [
                        11,
                        31,
                        37,
                        65
                      ]
                    ],
                    "correct": 265,
                    "denominator": 576,
                    "macro_f1_pct": 45.14941517050628,
                    "nll": 1.2442245204904536,
                    "pairwise_auc": {
                      "0-1": 0.7349537037037037,
                      "0-2": 0.7490354938271605,
                      "0-3": 0.7994791666666666,
                      "1-2": 0.7805266203703703,
                      "1-3": 0.7373167438271605,
                      "2-3": 0.8037712191358025
                    },
                    "recall_pct": {
                      "0": 34.02777777777778,
                      "1": 34.72222222222222,
                      "2": 70.13888888888889,
                      "3": 45.138888888888886
                    }
                  },
                  "D2": {
                    "confusion": [
                      [
                        24,
                        7,
                        45,
                        68
                      ],
                      [
                        2,
                        30,
                        42,
                        70
                      ],
                      [
                        2,
                        6,
                        73,
                        63
                      ],
                      [
                        11,
                        13,
                        11,
                        109
                      ]
                    ],
                    "correct": 236,
                    "denominator": 576,
                    "macro_f1_pct": 37.649083922825525,
                    "nll": 1.3336121203221347,
                    "pairwise_auc": {
                      "0-1": 0.76171875,
                      "0-2": 0.7288773148148148,
                      "0-3": 0.6643036265432098,
                      "1-2": 0.7527970679012346,
                      "1-3": 0.6829668209876543,
                      "2-3": 0.7739197530864198
                    },
                    "recall_pct": {
                      "0": 16.666666666666668,
                      "1": 20.833333333333332,
                      "2": 50.69444444444444,
                      "3": 75.69444444444444
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        16,
                        17,
                        56,
                        55
                      ],
                      [
                        3,
                        34,
                        43,
                        64
                      ],
                      [
                        4,
                        12,
                        79,
                        49
                      ],
                      [
                        11,
                        16,
                        14,
                        103
                      ]
                    ],
                    "correct": 232,
                    "denominator": 576,
                    "macro_f1_pct": 36.28329134329138,
                    "nll": 1.3032337873487245,
                    "pairwise_auc": {
                      "0-1": 0.7569926697530864,
                      "0-2": 0.7154224537037037,
                      "0-3": 0.6962770061728395,
                      "1-2": 0.7585841049382716,
                      "1-3": 0.7048611111111112,
                      "2-3": 0.8122588734567902
                    },
                    "recall_pct": {
                      "0": 11.11111111111111,
                      "1": 23.61111111111111,
                      "2": 54.861111111111114,
                      "3": 71.52777777777777
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        25,
                        13,
                        47,
                        59
                      ],
                      [
                        4,
                        40,
                        41,
                        59
                      ],
                      [
                        7,
                        7,
                        85,
                        45
                      ],
                      [
                        13,
                        12,
                        15,
                        104
                      ]
                    ],
                    "correct": 254,
                    "denominator": 576,
                    "macro_f1_pct": 41.18921614288089,
                    "nll": 1.321214061560129,
                    "pairwise_auc": {
                      "0-1": 0.7712673611111112,
                      "0-2": 0.7264660493827161,
                      "0-3": 0.6616030092592593,
                      "1-2": 0.7536651234567902,
                      "1-3": 0.6802662037037037,
                      "2-3": 0.8051215277777778
                    },
                    "recall_pct": {
                      "0": 17.36111111111111,
                      "1": 27.77777777777778,
                      "2": 59.02777777777778,
                      "3": 72.22222222222223
                    }
                  }
                },
                "seed0-outer2": {
                  "C": {
                    "confusion": [
                      [
                        116,
                        8,
                        5,
                        15
                      ],
                      [
                        22,
                        104,
                        10,
                        8
                      ],
                      [
                        12,
                        8,
                        112,
                        12
                      ],
                      [
                        6,
                        5,
                        8,
                        125
                      ]
                    ],
                    "correct": 457,
                    "denominator": 576,
                    "macro_f1_pct": 79.2950834660501,
                    "nll": 0.6166778148567023,
                    "pairwise_auc": {
                      "0-1": 0.9504726080246914,
                      "0-2": 0.9798900462962963,
                      "0-3": 0.9714023919753086,
                      "1-2": 0.9781057098765432,
                      "1-3": 0.9794077932098766,
                      "2-3": 0.9704861111111112
                    },
                    "recall_pct": {
                      "0": 80.55555555555556,
                      "1": 72.22222222222223,
                      "2": 77.77777777777777,
                      "3": 86.80555555555556
                    }
                  },
                  "D2": {
                    "confusion": [
                      [
                        119,
                        8,
                        11,
                        6
                      ],
                      [
                        12,
                        114,
                        10,
                        8
                      ],
                      [
                        12,
                        6,
                        115,
                        11
                      ],
                      [
                        6,
                        5,
                        11,
                        122
                      ]
                    ],
                    "correct": 470,
                    "denominator": 576,
                    "macro_f1_pct": 81.60643404855082,
                    "nll": 0.6398476873114282,
                    "pairwise_auc": {
                      "0-1": 0.9662422839506173,
                      "0-2": 0.9581404320987654,
                      "0-3": 0.9683641975308642,
                      "1-2": 0.9799382716049383,
                      "1-3": 0.9807581018518519,
                      "2-3": 0.9546199845679012
                    },
                    "recall_pct": {
                      "0": 82.63888888888889,
                      "1": 79.16666666666667,
                      "2": 79.86111111111111,
                      "3": 84.72222222222223
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        128,
                        5,
                        6,
                        5
                      ],
                      [
                        22,
                        100,
                        11,
                        11
                      ],
                      [
                        16,
                        5,
                        115,
                        8
                      ],
                      [
                        8,
                        4,
                        11,
                        121
                      ]
                    ],
                    "correct": 464,
                    "denominator": 576,
                    "macro_f1_pct": 80.47473038570055,
                    "nll": 0.596418242122984,
                    "pairwise_auc": {
                      "0-1": 0.9642650462962963,
                      "0-2": 0.9754050925925926,
                      "0-3": 0.9755979938271605,
                      "1-2": 0.9859182098765432,
                      "1-3": 0.9842303240740741,
                      "2-3": 0.9719328703703703
                    },
                    "recall_pct": {
                      "0": 88.88888888888889,
                      "1": 69.44444444444444,
                      "2": 79.86111111111111,
                      "3": 84.02777777777777
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        124,
                        4,
                        6,
                        10
                      ],
                      [
                        31,
                        85,
                        11,
                        17
                      ],
                      [
                        16,
                        3,
                        116,
                        9
                      ],
                      [
                        8,
                        3,
                        8,
                        125
                      ]
                    ],
                    "correct": 450,
                    "denominator": 576,
                    "macro_f1_pct": 77.82015368954214,
                    "nll": 0.6424987994054939,
                    "pairwise_auc": {
                      "0-1": 0.9633969907407407,
                      "0-2": 0.9716435185185185,
                      "0-3": 0.9649884259259259,
                      "1-2": 0.9842785493827161,
                      "1-3": 0.9779610339506173,
                      "2-3": 0.9695216049382716
                    },
                    "recall_pct": {
                      "0": 86.11111111111111,
                      "1": 59.02777777777778,
                      "2": 80.55555555555556,
                      "3": 86.80555555555556
                    }
                  }
                },
                "seed0-outer3": {
                  "C": {
                    "confusion": [
                      [
                        54,
                        30,
                        57,
                        3
                      ],
                      [
                        9,
                        85,
                        46,
                        4
                      ],
                      [
                        10,
                        23,
                        105,
                        6
                      ],
                      [
                        7,
                        38,
                        45,
                        54
                      ]
                    ],
                    "correct": 298,
                    "denominator": 576,
                    "macro_f1_pct": 51.35521131957863,
                    "nll": 1.093485634153059,
                    "pairwise_auc": {
                      "0-1": 0.8343942901234568,
                      "0-2": 0.8333815586419753,
                      "0-3": 0.9279031635802469,
                      "1-2": 0.8260030864197531,
                      "1-3": 0.8748553240740741,
                      "2-3": 0.87109375
                    },
                    "recall_pct": {
                      "0": 37.5,
                      "1": 59.02777777777778,
                      "2": 72.91666666666667,
                      "3": 37.5
                    }
                  },
                  "D2": {
                    "confusion": [
                      [
                        43,
                        31,
                        67,
                        3
                      ],
                      [
                        7,
                        95,
                        40,
                        2
                      ],
                      [
                        12,
                        23,
                        100,
                        9
                      ],
                      [
                        6,
                        39,
                        51,
                        48
                      ]
                    ],
                    "correct": 286,
                    "denominator": 576,
                    "macro_f1_pct": 48.53703473179175,
                    "nll": 1.1417949736716346,
                    "pairwise_auc": {
                      "0-1": 0.8362268518518519,
                      "0-2": 0.7727141203703703,
                      "0-3": 0.9075038580246914,
                      "1-2": 0.8295235339506173,
                      "1-3": 0.884741512345679,
                      "2-3": 0.824170524691358
                    },
                    "recall_pct": {
                      "0": 29.86111111111111,
                      "1": 65.97222222222223,
                      "2": 69.44444444444444,
                      "3": 33.333333333333336
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        27,
                        28,
                        67,
                        22
                      ],
                      [
                        3,
                        89,
                        41,
                        11
                      ],
                      [
                        6,
                        18,
                        100,
                        20
                      ],
                      [
                        2,
                        21,
                        26,
                        95
                      ]
                    ],
                    "correct": 311,
                    "denominator": 576,
                    "macro_f1_pct": 51.74555226610021,
                    "nll": 1.1015295021984446,
                    "pairwise_auc": {
                      "0-1": 0.8526234567901234,
                      "0-2": 0.7718460648148148,
                      "0-3": 0.9134837962962963,
                      "1-2": 0.8308256172839507,
                      "1-3": 0.8973283179012346,
                      "2-3": 0.8565297067901234
                    },
                    "recall_pct": {
                      "0": 18.75,
                      "1": 61.80555555555556,
                      "2": 69.44444444444444,
                      "3": 65.97222222222223
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        27,
                        31,
                        67,
                        19
                      ],
                      [
                        5,
                        91,
                        41,
                        7
                      ],
                      [
                        4,
                        19,
                        102,
                        19
                      ],
                      [
                        2,
                        23,
                        34,
                        85
                      ]
                    ],
                    "correct": 305,
                    "denominator": 576,
                    "macro_f1_pct": 50.8455884923264,
                    "nll": 1.1063593183307925,
                    "pairwise_auc": {
                      "0-1": 0.8539737654320988,
                      "0-2": 0.7905574845679012,
                      "0-3": 0.9067322530864198,
                      "1-2": 0.8443287037037037,
                      "1-3": 0.916039737654321,
                      "2-3": 0.8555652006172839
                    },
                    "recall_pct": {
                      "0": 18.75,
                      "1": 63.19444444444444,
                      "2": 70.83333333333333,
                      "3": 59.02777777777778
                    }
                  }
                },
                "seed0-outer4": {
                  "C": {
                    "confusion": [
                      [
                        139,
                        4,
                        0,
                        1
                      ],
                      [
                        46,
                        92,
                        1,
                        5
                      ],
                      [
                        93,
                        27,
                        22,
                        2
                      ],
                      [
                        104,
                        26,
                        0,
                        14
                      ]
                    ],
                    "correct": 267,
                    "denominator": 576,
                    "macro_f1_pct": 39.716280276910574,
                    "nll": 1.2533911595204392,
                    "pairwise_auc": {
                      "0-1": 0.9476273148148148,
                      "0-2": 0.9415027006172839,
                      "0-3": 0.8380111882716049,
                      "1-2": 0.9247202932098766,
                      "1-3": 0.7850115740740741,
                      "2-3": 0.8973765432098766
                    },
                    "recall_pct": {
                      "0": 96.52777777777777,
                      "1": 63.888888888888886,
                      "2": 15.277777777777779,
                      "3": 9.722222222222221
                    }
                  },
                  "D2": {
                    "confusion": [
                      [
                        139,
                        5,
                        0,
                        0
                      ],
                      [
                        51,
                        93,
                        0,
                        0
                      ],
                      [
                        110,
                        31,
                        3,
                        0
                      ],
                      [
                        124,
                        20,
                        0,
                        0
                      ]
                    ],
                    "correct": 235,
                    "denominator": 576,
                    "macro_f1_pct": 29.126630823458548,
                    "nll": 1.4965229898910635,
                    "pairwise_auc": {
                      "0-1": 0.9445891203703703,
                      "0-2": 0.8872974537037037,
                      "0-3": 0.8185281635802469,
                      "1-2": 0.863329475308642,
                      "1-3": 0.8297646604938271,
                      "2-3": 0.8852237654320988
                    },
                    "recall_pct": {
                      "0": 96.52777777777777,
                      "1": 64.58333333333333,
                      "2": 2.0833333333333335,
                      "3": 0.0
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        141,
                        3,
                        0,
                        0
                      ],
                      [
                        58,
                        85,
                        1,
                        0
                      ],
                      [
                        119,
                        18,
                        7,
                        0
                      ],
                      [
                        125,
                        19,
                        0,
                        0
                      ]
                    ],
                    "correct": 233,
                    "denominator": 576,
                    "macro_f1_pct": 30.112109549600234,
                    "nll": 1.4019474388345265,
                    "pairwise_auc": {
                      "0-1": 0.949266975308642,
                      "0-2": 0.9380787037037037,
                      "0-3": 0.8285590277777778,
                      "1-2": 0.8926986882716049,
                      "1-3": 0.8127411265432098,
                      "2-3": 0.9136284722222222
                    },
                    "recall_pct": {
                      "0": 97.91666666666667,
                      "1": 59.02777777777778,
                      "2": 4.861111111111111,
                      "3": 0.0
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        139,
                        5,
                        0,
                        0
                      ],
                      [
                        47,
                        96,
                        1,
                        0
                      ],
                      [
                        112,
                        28,
                        4,
                        0
                      ],
                      [
                        125,
                        17,
                        0,
                        2
                      ]
                    ],
                    "correct": 241,
                    "denominator": 576,
                    "macro_f1_pct": 30.836433114803906,
                    "nll": 1.3552482276965219,
                    "pairwise_auc": {
                      "0-1": 0.9510513117283951,
                      "0-2": 0.9135320216049383,
                      "0-3": 0.828125,
                      "1-2": 0.8901909722222222,
                      "1-3": 0.8217592592592593,
                      "2-3": 0.9186439043209876
                    },
                    "recall_pct": {
                      "0": 96.52777777777777,
                      "1": 66.66666666666667,
                      "2": 2.7777777777777777,
                      "3": 1.3888888888888888
                    }
                  }
                },
                "seed0-outer5": {
                  "C": {
                    "confusion": [
                      [
                        45,
                        13,
                        32,
                        54
                      ],
                      [
                        7,
                        29,
                        45,
                        63
                      ],
                      [
                        3,
                        6,
                        96,
                        39
                      ],
                      [
                        6,
                        6,
                        28,
                        104
                      ]
                    ],
                    "correct": 274,
                    "denominator": 576,
                    "macro_f1_pct": 45.08317268630363,
                    "nll": 2.0677237836761853,
                    "pairwise_auc": {
                      "0-1": 0.8579764660493827,
                      "0-2": 0.8779899691358025,
                      "0-3": 0.8397472993827161,
                      "1-2": 0.8137056327160493,
                      "1-3": 0.7896412037037037,
                      "2-3": 0.8147183641975309
                    },
                    "recall_pct": {
                      "0": 31.25,
                      "1": 20.13888888888889,
                      "2": 66.66666666666667,
                      "3": 72.22222222222223
                    }
                  },
                  "D2": {
                    "confusion": [
                      [
                        14,
                        3,
                        52,
                        75
                      ],
                      [
                        3,
                        13,
                        55,
                        73
                      ],
                      [
                        2,
                        1,
                        103,
                        38
                      ],
                      [
                        4,
                        0,
                        33,
                        107
                      ]
                    ],
                    "correct": 237,
                    "denominator": 576,
                    "macro_f1_pct": 33.778940316325865,
                    "nll": 2.3226670663936577,
                    "pairwise_auc": {
                      "0-1": 0.8660783179012346,
                      "0-2": 0.9147376543209876,
                      "0-3": 0.8342978395061729,
                      "1-2": 0.8682002314814815,
                      "1-3": 0.7985628858024691,
                      "2-3": 0.8249421296296297
                    },
                    "recall_pct": {
                      "0": 9.722222222222221,
                      "1": 9.027777777777779,
                      "2": 71.52777777777777,
                      "3": 74.30555555555556
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        20,
                        5,
                        57,
                        62
                      ],
                      [
                        4,
                        21,
                        57,
                        62
                      ],
                      [
                        3,
                        2,
                        104,
                        35
                      ],
                      [
                        5,
                        1,
                        35,
                        103
                      ]
                    ],
                    "correct": 248,
                    "denominator": 576,
                    "macro_f1_pct": 37.53414818352594,
                    "nll": 2.176254924543562,
                    "pairwise_auc": {
                      "0-1": 0.8798707561728395,
                      "0-2": 0.8931327160493827,
                      "0-3": 0.8364197530864198,
                      "1-2": 0.8500675154320988,
                      "1-3": 0.7993344907407407,
                      "2-3": 0.814429012345679
                    },
                    "recall_pct": {
                      "0": 13.88888888888889,
                      "1": 14.583333333333334,
                      "2": 72.22222222222223,
                      "3": 71.52777777777777
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        16,
                        10,
                        43,
                        75
                      ],
                      [
                        3,
                        28,
                        43,
                        70
                      ],
                      [
                        1,
                        3,
                        94,
                        46
                      ],
                      [
                        4,
                        1,
                        30,
                        109
                      ]
                    ],
                    "correct": 247,
                    "denominator": 576,
                    "macro_f1_pct": 37.84039741530173,
                    "nll": 2.2069188581080743,
                    "pairwise_auc": {
                      "0-1": 0.8661265432098766,
                      "0-2": 0.9012345679012346,
                      "0-3": 0.8340567129629629,
                      "1-2": 0.8670428240740741,
                      "1-3": 0.7977430555555556,
                      "2-3": 0.8025655864197531
                    },
                    "recall_pct": {
                      "0": 11.11111111111111,
                      "1": 19.444444444444443,
                      "2": 65.27777777777777,
                      "3": 75.69444444444444
                    }
                  }
                },
                "seed0-outer6": {
                  "C": {
                    "confusion": [
                      [
                        124,
                        6,
                        11,
                        3
                      ],
                      [
                        27,
                        93,
                        10,
                        14
                      ],
                      [
                        36,
                        17,
                        86,
                        5
                      ],
                      [
                        31,
                        14,
                        5,
                        94
                      ]
                    ],
                    "correct": 397,
                    "denominator": 576,
                    "macro_f1_pct": 68.97167281983553,
                    "nll": 0.8186551402011669,
                    "pairwise_auc": {
                      "0-1": 0.9515817901234568,
                      "0-2": 0.9055748456790124,
                      "0-3": 0.9423707561728395,
                      "1-2": 0.929735725308642,
                      "1-3": 0.904320987654321,
                      "2-3": 0.9496527777777778
                    },
                    "recall_pct": {
                      "0": 86.11111111111111,
                      "1": 64.58333333333333,
                      "2": 59.72222222222222,
                      "3": 65.27777777777777
                    }
                  },
                  "D2": {
                    "confusion": [
                      [
                        124,
                        11,
                        8,
                        1
                      ],
                      [
                        15,
                        119,
                        10,
                        0
                      ],
                      [
                        53,
                        33,
                        57,
                        1
                      ],
                      [
                        58,
                        42,
                        10,
                        34
                      ]
                    ],
                    "correct": 334,
                    "denominator": 576,
                    "macro_f1_pct": 54.67461050246227,
                    "nll": 1.0449657251237936,
                    "pairwise_auc": {
                      "0-1": 0.9477237654320988,
                      "0-2": 0.8390239197530864,
                      "0-3": 0.9039351851851852,
                      "1-2": 0.8762056327160493,
                      "1-3": 0.9191261574074074,
                      "2-3": 0.9180652006172839
                    },
                    "recall_pct": {
                      "0": 86.11111111111111,
                      "1": 82.63888888888889,
                      "2": 39.583333333333336,
                      "3": 23.61111111111111
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        123,
                        11,
                        8,
                        2
                      ],
                      [
                        17,
                        118,
                        6,
                        3
                      ],
                      [
                        51,
                        26,
                        66,
                        1
                      ],
                      [
                        48,
                        45,
                        6,
                        45
                      ]
                    ],
                    "correct": 352,
                    "denominator": 576,
                    "macro_f1_pct": 59.09489166937944,
                    "nll": 0.9816577679561829,
                    "pairwise_auc": {
                      "0-1": 0.9497010030864198,
                      "0-2": 0.8521894290123457,
                      "0-3": 0.904272762345679,
                      "1-2": 0.9076485339506173,
                      "1-3": 0.9204282407407407,
                      "2-3": 0.9342689043209876
                    },
                    "recall_pct": {
                      "0": 85.41666666666667,
                      "1": 81.94444444444444,
                      "2": 45.833333333333336,
                      "3": 31.25
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        124,
                        12,
                        8,
                        0
                      ],
                      [
                        18,
                        119,
                        4,
                        3
                      ],
                      [
                        56,
                        33,
                        53,
                        2
                      ],
                      [
                        54,
                        40,
                        11,
                        39
                      ]
                    ],
                    "correct": 335,
                    "denominator": 576,
                    "macro_f1_pct": 55.1720617769774,
                    "nll": 0.9991238422852375,
                    "pairwise_auc": {
                      "0-1": 0.9509548611111112,
                      "0-2": 0.8551311728395061,
                      "0-3": 0.8911554783950617,
                      "1-2": 0.9061535493827161,
                      "1-3": 0.9116030092592593,
                      "2-3": 0.9216820987654321
                    },
                    "recall_pct": {
                      "0": 86.11111111111111,
                      "1": 82.63888888888889,
                      "2": 36.80555555555556,
                      "3": 27.083333333333332
                    }
                  }
                },
                "seed0-outer7": {
                  "C": {
                    "confusion": [
                      [
                        92,
                        5,
                        16,
                        31
                      ],
                      [
                        1,
                        117,
                        8,
                        18
                      ],
                      [
                        10,
                        28,
                        72,
                        34
                      ],
                      [
                        0,
                        7,
                        11,
                        126
                      ]
                    ],
                    "correct": 407,
                    "denominator": 576,
                    "macro_f1_pct": 70.2483527060428,
                    "nll": 0.7307869264936017,
                    "pairwise_auc": {
                      "0-1": 0.9820601851851852,
                      "0-2": 0.9234664351851852,
                      "0-3": 0.9747781635802469,
                      "1-2": 0.9389949845679012,
                      "1-3": 0.9675443672839507,
                      "2-3": 0.9320023148148148
                    },
                    "recall_pct": {
                      "0": 63.888888888888886,
                      "1": 81.25,
                      "2": 50.0,
                      "3": 87.5
                    }
                  },
                  "D2": {
                    "confusion": [
                      [
                        103,
                        7,
                        16,
                        18
                      ],
                      [
                        2,
                        117,
                        6,
                        19
                      ],
                      [
                        14,
                        31,
                        79,
                        20
                      ],
                      [
                        2,
                        9,
                        15,
                        118
                      ]
                    ],
                    "correct": 417,
                    "denominator": 576,
                    "macro_f1_pct": 72.11507425560775,
                    "nll": 0.6960456514371993,
                    "pairwise_auc": {
                      "0-1": 0.9873649691358025,
                      "0-2": 0.9225983796296297,
                      "0-3": 0.9703896604938271,
                      "1-2": 0.9262152777777778,
                      "1-3": 0.9561149691358025,
                      "2-3": 0.9393325617283951
                    },
                    "recall_pct": {
                      "0": 71.52777777777777,
                      "1": 81.25,
                      "2": 54.861111111111114,
                      "3": 81.94444444444444
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        105,
                        12,
                        12,
                        15
                      ],
                      [
                        1,
                        126,
                        2,
                        15
                      ],
                      [
                        10,
                        54,
                        58,
                        22
                      ],
                      [
                        0,
                        18,
                        6,
                        120
                      ]
                    ],
                    "correct": 409,
                    "denominator": 576,
                    "macro_f1_pct": 70.03932269701419,
                    "nll": 0.7162528813287925,
                    "pairwise_auc": {
                      "0-1": 0.9844714506172839,
                      "0-2": 0.9333043981481481,
                      "0-3": 0.9743441358024691,
                      "1-2": 0.9352334104938271,
                      "1-3": 0.9572723765432098,
                      "2-3": 0.9503761574074074
                    },
                    "recall_pct": {
                      "0": 72.91666666666667,
                      "1": 87.5,
                      "2": 40.27777777777778,
                      "3": 83.33333333333333
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        104,
                        12,
                        11,
                        17
                      ],
                      [
                        0,
                        124,
                        3,
                        17
                      ],
                      [
                        12,
                        45,
                        65,
                        22
                      ],
                      [
                        2,
                        13,
                        6,
                        123
                      ]
                    ],
                    "correct": 416,
                    "denominator": 576,
                    "macro_f1_pct": 71.42291092655684,
                    "nll": 0.712467691871853,
                    "pairwise_auc": {
                      "0-1": 0.9870273919753086,
                      "0-2": 0.9201388888888888,
                      "0-3": 0.9754050925925926,
                      "1-2": 0.9339795524691358,
                      "1-3": 0.9621913580246914,
                      "2-3": 0.9447820216049383
                    },
                    "recall_pct": {
                      "0": 72.22222222222223,
                      "1": 86.11111111111111,
                      "2": 45.138888888888886,
                      "3": 85.41666666666667
                    }
                  }
                },
                "seed0-outer8": {
                  "C": {
                    "confusion": [
                      [
                        78,
                        54,
                        11,
                        1
                      ],
                      [
                        2,
                        91,
                        35,
                        16
                      ],
                      [
                        7,
                        27,
                        89,
                        21
                      ],
                      [
                        4,
                        7,
                        21,
                        112
                      ]
                    ],
                    "correct": 370,
                    "denominator": 576,
                    "macro_f1_pct": 64.563384368305,
                    "nll": 1.175656196436941,
                    "pairwise_auc": {
                      "0-1": 0.9157021604938271,
                      "0-2": 0.9641685956790124,
                      "0-3": 0.9951774691358025,
                      "1-2": 0.8232542438271605,
                      "1-3": 0.9426601080246914,
                      "2-3": 0.8952546296296297
                    },
                    "recall_pct": {
                      "0": 54.166666666666664,
                      "1": 63.19444444444444,
                      "2": 61.80555555555556,
                      "3": 77.77777777777777
                    }
                  },
                  "D2": {
                    "confusion": [
                      [
                        97,
                        42,
                        4,
                        1
                      ],
                      [
                        2,
                        95,
                        29,
                        18
                      ],
                      [
                        12,
                        20,
                        88,
                        24
                      ],
                      [
                        5,
                        4,
                        17,
                        118
                      ]
                    ],
                    "correct": 398,
                    "denominator": 576,
                    "macro_f1_pct": 69.17471582016402,
                    "nll": 0.96538516729684,
                    "pairwise_auc": {
                      "0-1": 0.9228395061728395,
                      "0-2": 0.9697145061728395,
                      "0-3": 0.9952256944444444,
                      "1-2": 0.8630401234567902,
                      "1-3": 0.9488329475308642,
                      "2-3": 0.902295524691358
                    },
                    "recall_pct": {
                      "0": 67.36111111111111,
                      "1": 65.97222222222223,
                      "2": 61.111111111111114,
                      "3": 81.94444444444444
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        94,
                        45,
                        4,
                        1
                      ],
                      [
                        2,
                        88,
                        43,
                        11
                      ],
                      [
                        9,
                        22,
                        95,
                        18
                      ],
                      [
                        4,
                        2,
                        26,
                        112
                      ]
                    ],
                    "correct": 389,
                    "denominator": 576,
                    "macro_f1_pct": 67.99979385292833,
                    "nll": 1.0484321677079196,
                    "pairwise_auc": {
                      "0-1": 0.9232735339506173,
                      "0-2": 0.9803240740740741,
                      "0-3": 0.9955632716049383,
                      "1-2": 0.8494888117283951,
                      "1-3": 0.9478684413580247,
                      "2-3": 0.9194637345679012
                    },
                    "recall_pct": {
                      "0": 65.27777777777777,
                      "1": 61.111111111111114,
                      "2": 65.97222222222223,
                      "3": 77.77777777777777
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        99,
                        40,
                        4,
                        1
                      ],
                      [
                        3,
                        87,
                        40,
                        14
                      ],
                      [
                        10,
                        21,
                        92,
                        21
                      ],
                      [
                        4,
                        2,
                        16,
                        122
                      ]
                    ],
                    "correct": 400,
                    "denominator": 576,
                    "macro_f1_pct": 69.57359594303776,
                    "nll": 1.0317822679197535,
                    "pairwise_auc": {
                      "0-1": 0.9165702160493827,
                      "0-2": 0.9761284722222222,
                      "0-3": 0.9958043981481481,
                      "1-2": 0.8487654320987654,
                      "1-3": 0.9513888888888888,
                      "2-3": 0.9205246913580247
                    },
                    "recall_pct": {
                      "0": 68.75,
                      "1": 60.416666666666664,
                      "2": 63.888888888888886,
                      "3": 84.72222222222223
                    }
                  }
                },
                "seed4-outer0": {
                  "C": {
                    "confusion": [
                      [
                        85,
                        25,
                        31,
                        3
                      ],
                      [
                        40,
                        84,
                        18,
                        2
                      ],
                      [
                        4,
                        8,
                        110,
                        22
                      ],
                      [
                        12,
                        3,
                        72,
                        57
                      ]
                    ],
                    "correct": 336,
                    "denominator": 576,
                    "macro_f1_pct": 57.988038277511954,
                    "nll": 1.0198318344561512,
                    "pairwise_auc": {
                      "0-1": 0.7971161265432098,
                      "0-2": 0.9441550925925926,
                      "0-3": 0.9295910493827161,
                      "1-2": 0.9506655092592593,
                      "1-3": 0.9658082561728395,
                      "2-3": 0.7720389660493827
                    },
                    "recall_pct": {
                      "0": 59.02777777777778,
                      "1": 58.333333333333336,
                      "2": 76.38888888888889,
                      "3": 39.583333333333336
                    }
                  },
                  "D2": {
                    "confusion": [
                      [
                        104,
                        16,
                        23,
                        1
                      ],
                      [
                        35,
                        98,
                        11,
                        0
                      ],
                      [
                        11,
                        7,
                        100,
                        26
                      ],
                      [
                        16,
                        0,
                        54,
                        74
                      ]
                    ],
                    "correct": 376,
                    "denominator": 576,
                    "macro_f1_pct": 65.4270413663049,
                    "nll": 0.8944753392445707,
                    "pairwise_auc": {
                      "0-1": 0.8957851080246914,
                      "0-2": 0.9348958333333334,
                      "0-3": 0.9463252314814815,
                      "1-2": 0.9475790895061729,
                      "1-3": 0.9837480709876543,
                      "2-3": 0.7736304012345679
                    },
                    "recall_pct": {
                      "0": 72.22222222222223,
                      "1": 68.05555555555556,
                      "2": 69.44444444444444,
                      "3": 51.388888888888886
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        110,
                        16,
                        16,
                        2
                      ],
                      [
                        35,
                        97,
                        11,
                        1
                      ],
                      [
                        11,
                        7,
                        105,
                        21
                      ],
                      [
                        14,
                        2,
                        51,
                        77
                      ]
                    ],
                    "correct": 389,
                    "denominator": 576,
                    "macro_f1_pct": 67.51833785949125,
                    "nll": 0.8742437962624199,
                    "pairwise_auc": {
                      "0-1": 0.8844521604938271,
                      "0-2": 0.955054012345679,
                      "0-3": 0.9510030864197531,
                      "1-2": 0.962866512345679,
                      "1-3": 0.9768036265432098,
                      "2-3": 0.8062789351851852
                    },
                    "recall_pct": {
                      "0": 76.38888888888889,
                      "1": 67.36111111111111,
                      "2": 72.91666666666667,
                      "3": 53.47222222222222
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        103,
                        25,
                        16,
                        0
                      ],
                      [
                        30,
                        103,
                        10,
                        1
                      ],
                      [
                        9,
                        9,
                        104,
                        22
                      ],
                      [
                        16,
                        4,
                        50,
                        74
                      ]
                    ],
                    "correct": 384,
                    "denominator": 576,
                    "macro_f1_pct": 66.52523538253189,
                    "nll": 0.8664926951900997,
                    "pairwise_auc": {
                      "0-1": 0.878858024691358,
                      "0-2": 0.9469039351851852,
                      "0-3": 0.9501350308641975,
                      "1-2": 0.9654224537037037,
                      "1-3": 0.9809992283950617,
                      "2-3": 0.7947048611111112
                    },
                    "recall_pct": {
                      "0": 71.52777777777777,
                      "1": 71.52777777777777,
                      "2": 72.22222222222223,
                      "3": 51.388888888888886
                    }
                  }
                },
                "seed4-outer1": {
                  "C": {
                    "confusion": [
                      [
                        33,
                        24,
                        59,
                        28
                      ],
                      [
                        11,
                        58,
                        42,
                        33
                      ],
                      [
                        6,
                        18,
                        97,
                        23
                      ],
                      [
                        10,
                        40,
                        26,
                        68
                      ]
                    ],
                    "correct": 256,
                    "denominator": 576,
                    "macro_f1_pct": 42.9653372123249,
                    "nll": 1.2650056277796886,
                    "pairwise_auc": {
                      "0-1": 0.732397762345679,
                      "0-2": 0.7491801697530864,
                      "0-3": 0.7359182098765432,
                      "1-2": 0.76953125,
                      "1-3": 0.6838348765432098,
                      "2-3": 0.8154417438271605
                    },
                    "recall_pct": {
                      "0": 22.916666666666668,
                      "1": 40.27777777777778,
                      "2": 67.36111111111111,
                      "3": 47.22222222222222
                    }
                  },
                  "D2": {
                    "confusion": [
                      [
                        52,
                        13,
                        41,
                        38
                      ],
                      [
                        11,
                        40,
                        39,
                        54
                      ],
                      [
                        19,
                        12,
                        66,
                        47
                      ],
                      [
                        32,
                        22,
                        12,
                        78
                      ]
                    ],
                    "correct": 236,
                    "denominator": 576,
                    "macro_f1_pct": 40.46600445545741,
                    "nll": 1.3002955387861834,
                    "pairwise_auc": {
                      "0-1": 0.7867476851851852,
                      "0-2": 0.7017746913580247,
                      "0-3": 0.6397087191358025,
                      "1-2": 0.7201485339506173,
                      "1-3": 0.646460262345679,
                      "2-3": 0.7485050154320988
                    },
                    "recall_pct": {
                      "0": 36.111111111111114,
                      "1": 27.77777777777778,
                      "2": 45.833333333333336,
                      "3": 54.166666666666664
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        27,
                        22,
                        51,
                        44
                      ],
                      [
                        7,
                        53,
                        35,
                        49
                      ],
                      [
                        5,
                        17,
                        85,
                        37
                      ],
                      [
                        14,
                        26,
                        13,
                        91
                      ]
                    ],
                    "correct": 256,
                    "denominator": 576,
                    "macro_f1_pct": 42.39036619279475,
                    "nll": 1.3021133909007387,
                    "pairwise_auc": {
                      "0-1": 0.7475405092592593,
                      "0-2": 0.6978202160493827,
                      "0-3": 0.6500771604938271,
                      "1-2": 0.7639853395061729,
                      "1-3": 0.7133005401234568,
                      "2-3": 0.8102334104938271
                    },
                    "recall_pct": {
                      "0": 18.75,
                      "1": 36.80555555555556,
                      "2": 59.02777777777778,
                      "3": 63.19444444444444
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        41,
                        25,
                        52,
                        26
                      ],
                      [
                        15,
                        53,
                        39,
                        37
                      ],
                      [
                        9,
                        20,
                        88,
                        27
                      ],
                      [
                        26,
                        30,
                        16,
                        72
                      ]
                    ],
                    "correct": 254,
                    "denominator": 576,
                    "macro_f1_pct": 43.210108228944,
                    "nll": 1.2626241094789856,
                    "pairwise_auc": {
                      "0-1": 0.755883487654321,
                      "0-2": 0.7198591820987654,
                      "0-3": 0.6781442901234568,
                      "1-2": 0.7453703703703703,
                      "1-3": 0.6942033179012346,
                      "2-3": 0.8146701388888888
                    },
                    "recall_pct": {
                      "0": 28.47222222222222,
                      "1": 36.80555555555556,
                      "2": 61.111111111111114,
                      "3": 50.0
                    }
                  }
                },
                "seed4-outer2": {
                  "C": {
                    "confusion": [
                      [
                        118,
                        7,
                        9,
                        10
                      ],
                      [
                        21,
                        104,
                        15,
                        4
                      ],
                      [
                        9,
                        6,
                        121,
                        8
                      ],
                      [
                        5,
                        11,
                        11,
                        117
                      ]
                    ],
                    "correct": 460,
                    "denominator": 576,
                    "macro_f1_pct": 79.82101168268285,
                    "nll": 0.6167740183935505,
                    "pairwise_auc": {
                      "0-1": 0.947289737654321,
                      "0-2": 0.9774305555555556,
                      "0-3": 0.9742476851851852,
                      "1-2": 0.9712577160493827,
                      "1-3": 0.9747299382716049,
                      "2-3": 0.9738618827160493
                    },
                    "recall_pct": {
                      "0": 81.94444444444444,
                      "1": 72.22222222222223,
                      "2": 84.02777777777777,
                      "3": 81.25
                    }
                  },
                  "D2": {
                    "confusion": [
                      [
                        133,
                        5,
                        5,
                        1
                      ],
                      [
                        40,
                        93,
                        6,
                        5
                      ],
                      [
                        27,
                        5,
                        104,
                        8
                      ],
                      [
                        19,
                        3,
                        12,
                        110
                      ]
                    ],
                    "correct": 440,
                    "denominator": 576,
                    "macro_f1_pct": 76.63013917027045,
                    "nll": 0.6962863554659324,
                    "pairwise_auc": {
                      "0-1": 0.9604552469135802,
                      "0-2": 0.9585262345679012,
                      "0-3": 0.9604552469135802,
                      "1-2": 0.982445987654321,
                      "1-3": 0.9770447530864198,
                      "2-3": 0.9568865740740741
                    },
                    "recall_pct": {
                      "0": 92.36111111111111,
                      "1": 64.58333333333333,
                      "2": 72.22222222222223,
                      "3": 76.38888888888889
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        123,
                        5,
                        12,
                        4
                      ],
                      [
                        24,
                        103,
                        12,
                        5
                      ],
                      [
                        13,
                        4,
                        120,
                        7
                      ],
                      [
                        11,
                        4,
                        12,
                        117
                      ]
                    ],
                    "correct": 463,
                    "denominator": 576,
                    "macro_f1_pct": 80.45063540550905,
                    "nll": 0.6143732994173331,
                    "pairwise_auc": {
                      "0-1": 0.9666280864197531,
                      "0-2": 0.9684606481481481,
                      "0-3": 0.972608024691358,
                      "1-2": 0.9839409722222222,
                      "1-3": 0.9826388888888888,
                      "2-3": 0.9734278549382716
                    },
                    "recall_pct": {
                      "0": 85.41666666666667,
                      "1": 71.52777777777777,
                      "2": 83.33333333333333,
                      "3": 81.25
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        122,
                        7,
                        9,
                        6
                      ],
                      [
                        21,
                        108,
                        11,
                        4
                      ],
                      [
                        14,
                        6,
                        118,
                        6
                      ],
                      [
                        10,
                        9,
                        12,
                        113
                      ]
                    ],
                    "correct": 461,
                    "denominator": 576,
                    "macro_f1_pct": 80.08617501390319,
                    "nll": 0.6467585933714575,
                    "pairwise_auc": {
                      "0-1": 0.9621431327160493,
                      "0-2": 0.9645061728395061,
                      "0-3": 0.9673032407407407,
                      "1-2": 0.9787326388888888,
                      "1-3": 0.9777681327160493,
                      "2-3": 0.9735725308641975
                    },
                    "recall_pct": {
                      "0": 84.72222222222223,
                      "1": 75.0,
                      "2": 81.94444444444444,
                      "3": 78.47222222222223
                    }
                  }
                },
                "seed4-outer3": {
                  "C": {
                    "confusion": [
                      [
                        60,
                        34,
                        47,
                        3
                      ],
                      [
                        14,
                        81,
                        44,
                        5
                      ],
                      [
                        18,
                        23,
                        95,
                        8
                      ],
                      [
                        7,
                        35,
                        35,
                        67
                      ]
                    ],
                    "correct": 303,
                    "denominator": 576,
                    "macro_f1_pct": 52.893112130177045,
                    "nll": 1.070462501293638,
                    "pairwise_auc": {
                      "0-1": 0.7933545524691358,
                      "0-2": 0.7959104938271605,
                      "0-3": 0.9184510030864198,
                      "1-2": 0.8413869598765432,
                      "1-3": 0.8875385802469136,
                      "2-3": 0.8882137345679012
                    },
                    "recall_pct": {
                      "0": 41.666666666666664,
                      "1": 56.25,
                      "2": 65.97222222222223,
                      "3": 46.52777777777778
                    }
                  },
                  "D2": {
                    "confusion": [
                      [
                        29,
                        30,
                        81,
                        4
                      ],
                      [
                        2,
                        92,
                        48,
                        2
                      ],
                      [
                        6,
                        20,
                        110,
                        8
                      ],
                      [
                        4,
                        32,
                        66,
                        42
                      ]
                    ],
                    "correct": 273,
                    "denominator": 576,
                    "macro_f1_pct": 45.05268984999623,
                    "nll": 1.1572671876830232,
                    "pairwise_auc": {
                      "0-1": 0.8545042438271605,
                      "0-2": 0.7738715277777778,
                      "0-3": 0.8938560956790124,
                      "1-2": 0.8664158950617284,
                      "1-3": 0.9173418209876543,
                      "2-3": 0.8196373456790124
                    },
                    "recall_pct": {
                      "0": 20.13888888888889,
                      "1": 63.888888888888886,
                      "2": 76.38888888888889,
                      "3": 29.166666666666668
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        32,
                        37,
                        68,
                        7
                      ],
                      [
                        2,
                        105,
                        35,
                        2
                      ],
                      [
                        8,
                        24,
                        99,
                        13
                      ],
                      [
                        3,
                        28,
                        46,
                        67
                      ]
                    ],
                    "correct": 303,
                    "denominator": 576,
                    "macro_f1_pct": 51.00338626814833,
                    "nll": 1.1172428248833732,
                    "pairwise_auc": {
                      "0-1": 0.8540219907407407,
                      "0-2": 0.7727141203703703,
                      "0-3": 0.8910590277777778,
                      "1-2": 0.8591338734567902,
                      "1-3": 0.9173418209876543,
                      "2-3": 0.8420138888888888
                    },
                    "recall_pct": {
                      "0": 22.22222222222222,
                      "1": 72.91666666666667,
                      "2": 68.75,
                      "3": 46.52777777777778
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        32,
                        23,
                        84,
                        5
                      ],
                      [
                        2,
                        73,
                        64,
                        5
                      ],
                      [
                        6,
                        15,
                        117,
                        6
                      ],
                      [
                        5,
                        26,
                        57,
                        56
                      ]
                    ],
                    "correct": 278,
                    "denominator": 576,
                    "macro_f1_pct": 46.97154334065733,
                    "nll": 1.1478429874045117,
                    "pairwise_auc": {
                      "0-1": 0.8531057098765432,
                      "0-2": 0.8019868827160493,
                      "0-3": 0.9230806327160493,
                      "1-2": 0.8405189043209876,
                      "1-3": 0.9065393518518519,
                      "2-3": 0.8533468364197531
                    },
                    "recall_pct": {
                      "0": 22.22222222222222,
                      "1": 50.69444444444444,
                      "2": 81.25,
                      "3": 38.888888888888886
                    }
                  }
                },
                "seed4-outer4": {
                  "C": {
                    "confusion": [
                      [
                        126,
                        17,
                        0,
                        1
                      ],
                      [
                        13,
                        128,
                        0,
                        3
                      ],
                      [
                        53,
                        68,
                        20,
                        3
                      ],
                      [
                        51,
                        90,
                        0,
                        3
                      ]
                    ],
                    "correct": 277,
                    "denominator": 576,
                    "macro_f1_pct": 37.66833009515365,
                    "nll": 1.2387319950731326,
                    "pairwise_auc": {
                      "0-1": 0.9619020061728395,
                      "0-2": 0.9434799382716049,
                      "0-3": 0.8567226080246914,
                      "1-2": 0.9244791666666666,
                      "1-3": 0.7804301697530864,
                      "2-3": 0.8936631944444444
                    },
                    "recall_pct": {
                      "0": 87.5,
                      "1": 88.88888888888889,
                      "2": 13.88888888888889,
                      "3": 2.0833333333333335
                    }
                  },
                  "D2": {
                    "confusion": [
                      [
                        141,
                        3,
                        0,
                        0
                      ],
                      [
                        44,
                        97,
                        2,
                        1
                      ],
                      [
                        98,
                        37,
                        9,
                        0
                      ],
                      [
                        124,
                        20,
                        0,
                        0
                      ]
                    ],
                    "correct": 247,
                    "denominator": 576,
                    "macro_f1_pct": 31.811100947391374,
                    "nll": 1.3971726580289117,
                    "pairwise_auc": {
                      "0-1": 0.9468074845679012,
                      "0-2": 0.9010416666666666,
                      "0-3": 0.8155864197530864,
                      "1-2": 0.8630401234567902,
                      "1-3": 0.8395543981481481,
                      "2-3": 0.9013310185185185
                    },
                    "recall_pct": {
                      "0": 97.91666666666667,
                      "1": 67.36111111111111,
                      "2": 6.25,
                      "3": 0.0
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        139,
                        5,
                        0,
                        0
                      ],
                      [
                        31,
                        112,
                        0,
                        1
                      ],
                      [
                        92,
                        42,
                        10,
                        0
                      ],
                      [
                        104,
                        39,
                        0,
                        1
                      ]
                    ],
                    "correct": 262,
                    "denominator": 576,
                    "macro_f1_pct": 33.59093898641801,
                    "nll": 1.3910400105565237,
                    "pairwise_auc": {
                      "0-1": 0.9450713734567902,
                      "0-2": 0.9378375771604939,
                      "0-3": 0.8194444444444444,
                      "1-2": 0.8871045524691358,
                      "1-3": 0.8079185956790124,
                      "2-3": 0.9124228395061729
                    },
                    "recall_pct": {
                      "0": 96.52777777777777,
                      "1": 77.77777777777777,
                      "2": 6.944444444444445,
                      "3": 0.6944444444444444
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        141,
                        3,
                        0,
                        0
                      ],
                      [
                        60,
                        84,
                        0,
                        0
                      ],
                      [
                        115,
                        17,
                        12,
                        0
                      ],
                      [
                        129,
                        14,
                        0,
                        1
                      ]
                    ],
                    "correct": 238,
                    "denominator": 576,
                    "macro_f1_pct": 32.190955511858924,
                    "nll": 1.4112996875584976,
                    "pairwise_auc": {
                      "0-1": 0.9443962191358025,
                      "0-2": 0.9365354938271605,
                      "0-3": 0.8511766975308642,
                      "1-2": 0.8902874228395061,
                      "1-3": 0.8216145833333334,
                      "2-3": 0.9131944444444444
                    },
                    "recall_pct": {
                      "0": 97.91666666666667,
                      "1": 58.333333333333336,
                      "2": 8.333333333333334,
                      "3": 0.6944444444444444
                    }
                  }
                },
                "seed4-outer5": {
                  "C": {
                    "confusion": [
                      [
                        43,
                        7,
                        37,
                        57
                      ],
                      [
                        8,
                        27,
                        50,
                        59
                      ],
                      [
                        6,
                        2,
                        96,
                        40
                      ],
                      [
                        10,
                        3,
                        29,
                        102
                      ]
                    ],
                    "correct": 268,
                    "denominator": 576,
                    "macro_f1_pct": 43.736335871638346,
                    "nll": 1.930168278483681,
                    "pairwise_auc": {
                      "0-1": 0.8653067129629629,
                      "0-2": 0.8670428240740741,
                      "0-3": 0.8428819444444444,
                      "1-2": 0.8282214506172839,
                      "1-3": 0.8002507716049383,
                      "2-3": 0.8211805555555556
                    },
                    "recall_pct": {
                      "0": 29.86111111111111,
                      "1": 18.75,
                      "2": 66.66666666666667,
                      "3": 70.83333333333333
                    }
                  },
                  "D2": {
                    "confusion": [
                      [
                        12,
                        6,
                        70,
                        56
                      ],
                      [
                        5,
                        10,
                        77,
                        52
                      ],
                      [
                        1,
                        1,
                        111,
                        31
                      ],
                      [
                        3,
                        1,
                        54,
                        86
                      ]
                    ],
                    "correct": 219,
                    "denominator": 576,
                    "macro_f1_pct": 30.546952552194316,
                    "nll": 2.3221385664588556,
                    "pairwise_auc": {
                      "0-1": 0.8736014660493827,
                      "0-2": 0.9065875771604939,
                      "0-3": 0.8424479166666666,
                      "1-2": 0.8474633487654321,
                      "1-3": 0.7967785493827161,
                      "2-3": 0.7749807098765432
                    },
                    "recall_pct": {
                      "0": 8.333333333333334,
                      "1": 6.944444444444445,
                      "2": 77.08333333333333,
                      "3": 59.72222222222222
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        15,
                        6,
                        74,
                        49
                      ],
                      [
                        5,
                        20,
                        68,
                        51
                      ],
                      [
                        2,
                        1,
                        118,
                        23
                      ],
                      [
                        5,
                        1,
                        49,
                        89
                      ]
                    ],
                    "correct": 242,
                    "denominator": 576,
                    "macro_f1_pct": 35.7242009613592,
                    "nll": 2.260272206083369,
                    "pairwise_auc": {
                      "0-1": 0.87109375,
                      "0-2": 0.8941936728395061,
                      "0-3": 0.8427854938271605,
                      "1-2": 0.8560474537037037,
                      "1-3": 0.8072434413580247,
                      "2-3": 0.8114390432098766
                    },
                    "recall_pct": {
                      "0": 10.416666666666666,
                      "1": 13.88888888888889,
                      "2": 81.94444444444444,
                      "3": 61.80555555555556
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        24,
                        8,
                        48,
                        64
                      ],
                      [
                        5,
                        25,
                        55,
                        59
                      ],
                      [
                        4,
                        2,
                        103,
                        35
                      ],
                      [
                        4,
                        1,
                        37,
                        102
                      ]
                    ],
                    "correct": 254,
                    "denominator": 576,
                    "macro_f1_pct": 39.50553461487739,
                    "nll": 2.101014527944161,
                    "pairwise_auc": {
                      "0-1": 0.869116512345679,
                      "0-2": 0.8898051697530864,
                      "0-3": 0.8417245370370371,
                      "1-2": 0.8332851080246914,
                      "1-3": 0.8029513888888888,
                      "2-3": 0.8153935185185185
                    },
                    "recall_pct": {
                      "0": 16.666666666666668,
                      "1": 17.36111111111111,
                      "2": 71.52777777777777,
                      "3": 70.83333333333333
                    }
                  }
                },
                "seed4-outer6": {
                  "C": {
                    "confusion": [
                      [
                        123,
                        7,
                        8,
                        6
                      ],
                      [
                        23,
                        103,
                        5,
                        13
                      ],
                      [
                        33,
                        22,
                        84,
                        5
                      ],
                      [
                        23,
                        26,
                        9,
                        86
                      ]
                    ],
                    "correct": 396,
                    "denominator": 576,
                    "macro_f1_pct": 68.5566804647065,
                    "nll": 0.8446904092931905,
                    "pairwise_auc": {
                      "0-1": 0.9515817901234568,
                      "0-2": 0.9082754629629629,
                      "0-3": 0.9367283950617284,
                      "1-2": 0.9339795524691358,
                      "1-3": 0.8940489969135802,
                      "2-3": 0.9442033179012346
                    },
                    "recall_pct": {
                      "0": 85.41666666666667,
                      "1": 71.52777777777777,
                      "2": 58.333333333333336,
                      "3": 59.72222222222222
                    }
                  },
                  "D2": {
                    "confusion": [
                      [
                        127,
                        10,
                        7,
                        0
                      ],
                      [
                        23,
                        112,
                        7,
                        2
                      ],
                      [
                        59,
                        30,
                        53,
                        2
                      ],
                      [
                        59,
                        49,
                        8,
                        28
                      ]
                    ],
                    "correct": 320,
                    "denominator": 576,
                    "macro_f1_pct": 51.69950749274433,
                    "nll": 1.0618703864500165,
                    "pairwise_auc": {
                      "0-1": 0.9418885030864198,
                      "0-2": 0.8460165895061729,
                      "0-3": 0.8931327160493827,
                      "1-2": 0.8813657407407407,
                      "1-3": 0.9130497685185185,
                      "2-3": 0.904320987654321
                    },
                    "recall_pct": {
                      "0": 88.19444444444444,
                      "1": 77.77777777777777,
                      "2": 36.80555555555556,
                      "3": 19.444444444444443
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        129,
                        6,
                        5,
                        4
                      ],
                      [
                        25,
                        112,
                        3,
                        4
                      ],
                      [
                        55,
                        29,
                        58,
                        2
                      ],
                      [
                        49,
                        29,
                        4,
                        62
                      ]
                    ],
                    "correct": 361,
                    "denominator": 576,
                    "macro_f1_pct": 61.44802984041371,
                    "nll": 0.9548953290869989,
                    "pairwise_auc": {
                      "0-1": 0.9467592592592593,
                      "0-2": 0.8612075617283951,
                      "0-3": 0.8977141203703703,
                      "1-2": 0.9026813271604939,
                      "1-3": 0.9072145061728395,
                      "2-3": 0.9341242283950617
                    },
                    "recall_pct": {
                      "0": 89.58333333333333,
                      "1": 77.77777777777777,
                      "2": 40.27777777777778,
                      "3": 43.05555555555556
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        128,
                        9,
                        5,
                        2
                      ],
                      [
                        22,
                        113,
                        5,
                        4
                      ],
                      [
                        58,
                        25,
                        58,
                        3
                      ],
                      [
                        57,
                        29,
                        4,
                        54
                      ]
                    ],
                    "correct": 353,
                    "denominator": 576,
                    "macro_f1_pct": 59.7735759471867,
                    "nll": 0.9618975667784595,
                    "pairwise_auc": {
                      "0-1": 0.9545717592592593,
                      "0-2": 0.8698398919753086,
                      "0-3": 0.9055748456790124,
                      "1-2": 0.9119888117283951,
                      "1-3": 0.9163773148148148,
                      "2-3": 0.9347511574074074
                    },
                    "recall_pct": {
                      "0": 88.88888888888889,
                      "1": 78.47222222222223,
                      "2": 40.27777777777778,
                      "3": 37.5
                    }
                  }
                },
                "seed4-outer7": {
                  "C": {
                    "confusion": [
                      [
                        99,
                        8,
                        14,
                        23
                      ],
                      [
                        2,
                        116,
                        8,
                        18
                      ],
                      [
                        7,
                        38,
                        66,
                        33
                      ],
                      [
                        0,
                        7,
                        10,
                        127
                      ]
                    ],
                    "correct": 408,
                    "denominator": 576,
                    "macro_f1_pct": 70.21536931836974,
                    "nll": 0.7308259629917446,
                    "pairwise_auc": {
                      "0-1": 0.9809027777777778,
                      "0-2": 0.9331597222222222,
                      "0-3": 0.9799382716049383,
                      "1-2": 0.929735725308642,
                      "1-3": 0.9602623456790124,
                      "2-3": 0.9190779320987654
                    },
                    "recall_pct": {
                      "0": 68.75,
                      "1": 80.55555555555556,
                      "2": 45.833333333333336,
                      "3": 88.19444444444444
                    }
                  },
                  "D2": {
                    "confusion": [
                      [
                        101,
                        11,
                        5,
                        27
                      ],
                      [
                        1,
                        115,
                        2,
                        26
                      ],
                      [
                        9,
                        49,
                        54,
                        32
                      ],
                      [
                        1,
                        8,
                        4,
                        131
                      ]
                    ],
                    "correct": 401,
                    "denominator": 576,
                    "macro_f1_pct": 68.42376509085301,
                    "nll": 0.743719984823404,
                    "pairwise_auc": {
                      "0-1": 0.9862557870370371,
                      "0-2": 0.9412133487654321,
                      "0-3": 0.9761284722222222,
                      "1-2": 0.9244791666666666,
                      "1-3": 0.9566936728395061,
                      "2-3": 0.9449749228395061
                    },
                    "recall_pct": {
                      "0": 70.13888888888889,
                      "1": 79.86111111111111,
                      "2": 37.5,
                      "3": 90.97222222222223
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        106,
                        4,
                        18,
                        16
                      ],
                      [
                        1,
                        112,
                        7,
                        24
                      ],
                      [
                        10,
                        25,
                        86,
                        23
                      ],
                      [
                        0,
                        8,
                        6,
                        130
                      ]
                    ],
                    "correct": 434,
                    "denominator": 576,
                    "macro_f1_pct": 75.1820710096436,
                    "nll": 0.63286839614193,
                    "pairwise_auc": {
                      "0-1": 0.9884259259259259,
                      "0-2": 0.9440104166666666,
                      "0-3": 0.982397762345679,
                      "1-2": 0.9453125,
                      "1-3": 0.9633487654320988,
                      "2-3": 0.955102237654321
                    },
                    "recall_pct": {
                      "0": 73.61111111111111,
                      "1": 77.77777777777777,
                      "2": 59.72222222222222,
                      "3": 90.27777777777777
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        102,
                        9,
                        13,
                        20
                      ],
                      [
                        2,
                        115,
                        5,
                        22
                      ],
                      [
                        10,
                        36,
                        75,
                        23
                      ],
                      [
                        2,
                        10,
                        7,
                        125
                      ]
                    ],
                    "correct": 417,
                    "denominator": 576,
                    "macro_f1_pct": 72.00891383552843,
                    "nll": 0.6820810147476812,
                    "pairwise_auc": {
                      "0-1": 0.9861111111111112,
                      "0-2": 0.9344135802469136,
                      "0-3": 0.9769000771604939,
                      "1-2": 0.9437692901234568,
                      "1-3": 0.9642168209876543,
                      "2-3": 0.9562114197530864
                    },
                    "recall_pct": {
                      "0": 70.83333333333333,
                      "1": 79.86111111111111,
                      "2": 52.083333333333336,
                      "3": 86.80555555555556
                    }
                  }
                },
                "seed4-outer8": {
                  "C": {
                    "confusion": [
                      [
                        79,
                        53,
                        9,
                        3
                      ],
                      [
                        2,
                        90,
                        31,
                        21
                      ],
                      [
                        8,
                        27,
                        71,
                        38
                      ],
                      [
                        3,
                        2,
                        16,
                        123
                      ]
                    ],
                    "correct": 363,
                    "denominator": 576,
                    "macro_f1_pct": 62.77043457955814,
                    "nll": 1.2646135936091625,
                    "pairwise_auc": {
                      "0-1": 0.912085262345679,
                      "0-2": 0.9563560956790124,
                      "0-3": 0.9956597222222222,
                      "1-2": 0.8030478395061729,
                      "1-3": 0.9485435956790124,
                      "2-3": 0.871045524691358
                    },
                    "recall_pct": {
                      "0": 54.861111111111114,
                      "1": 62.5,
                      "2": 49.30555555555556,
                      "3": 85.41666666666667
                    }
                  },
                  "D2": {
                    "confusion": [
                      [
                        87,
                        51,
                        5,
                        1
                      ],
                      [
                        2,
                        89,
                        33,
                        20
                      ],
                      [
                        8,
                        23,
                        88,
                        25
                      ],
                      [
                        2,
                        3,
                        11,
                        128
                      ]
                    ],
                    "correct": 392,
                    "denominator": 576,
                    "macro_f1_pct": 68.0402224304245,
                    "nll": 1.0244080270596492,
                    "pairwise_auc": {
                      "0-1": 0.9207175925925926,
                      "0-2": 0.9612268518518519,
                      "0-3": 0.9962866512345679,
                      "1-2": 0.8464023919753086,
                      "1-3": 0.953076774691358,
                      "2-3": 0.9319540895061729
                    },
                    "recall_pct": {
                      "0": 60.416666666666664,
                      "1": 61.80555555555556,
                      "2": 61.111111111111114,
                      "3": 88.88888888888889
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        92,
                        44,
                        7,
                        1
                      ],
                      [
                        2,
                        84,
                        44,
                        14
                      ],
                      [
                        6,
                        23,
                        97,
                        18
                      ],
                      [
                        1,
                        1,
                        20,
                        122
                      ]
                    ],
                    "correct": 395,
                    "denominator": 576,
                    "macro_f1_pct": 68.91090898078475,
                    "nll": 1.0588535585762573,
                    "pairwise_auc": {
                      "0-1": 0.9271315586419753,
                      "0-2": 0.9703896604938271,
                      "0-3": 0.9961902006172839,
                      "1-2": 0.8446180555555556,
                      "1-3": 0.9558256172839507,
                      "2-3": 0.9240933641975309
                    },
                    "recall_pct": {
                      "0": 63.888888888888886,
                      "1": 58.333333333333336,
                      "2": 67.36111111111111,
                      "3": 84.72222222222223
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        94,
                        40,
                        8,
                        2
                      ],
                      [
                        2,
                        84,
                        49,
                        9
                      ],
                      [
                        8,
                        24,
                        97,
                        15
                      ],
                      [
                        2,
                        1,
                        27,
                        114
                      ]
                    ],
                    "correct": 389,
                    "denominator": 576,
                    "macro_f1_pct": 68.12797044804928,
                    "nll": 1.0492943691606615,
                    "pairwise_auc": {
                      "0-1": 0.918016975308642,
                      "0-2": 0.9592978395061729,
                      "0-3": 0.996045524691358,
                      "1-2": 0.8327064043209876,
                      "1-3": 0.9566936728395061,
                      "2-3": 0.915991512345679
                    },
                    "recall_pct": {
                      "0": 65.27777777777777,
                      "1": 58.333333333333336,
                      "2": 67.36111111111111,
                      "3": 79.16666666666667
                    }
                  }
                }
              },
              "framework_followup_supported": false,
              "gates": {
                "P-C": false,
                "P-D2": true,
                "P-S0": true,
                "memory": true,
                "time": false
              },
              "outcome": "TIMING_REVIEW",
              "peak_mib": {
                "C": 1569,
                "D2": 1589,
                "P": 1589,
                "S0": 7623
              },
              "timing": {
                "best": 0.0,
                "observed": 0.23082660158468457,
                "pairs": {
                  "seed0-outer0": {
                    "clean": false,
                    "ratio": 0.44923444883628494
                  },
                  "seed0-outer1": {
                    "clean": false,
                    "ratio": 0.4169386932855334
                  },
                  "seed0-outer2": {
                    "clean": false,
                    "ratio": 0.4364885190087218
                  },
                  "seed0-outer3": {
                    "clean": false,
                    "ratio": 0.47978311375056154
                  },
                  "seed0-outer4": {
                    "clean": false,
                    "ratio": 0.4486411533424628
                  },
                  "seed0-outer5": {
                    "clean": false,
                    "ratio": 0.40665806134924715
                  },
                  "seed0-outer6": {
                    "clean": false,
                    "ratio": 0.17009261365295078
                  },
                  "seed0-outer7": {
                    "clean": false,
                    "ratio": 0.19981796799739776
                  },
                  "seed0-outer8": {
                    "clean": false,
                    "ratio": 0.21721366710121814
                  },
                  "seed4-outer0": {
                    "clean": false,
                    "ratio": 0.46277074917809813
                  },
                  "seed4-outer1": {
                    "clean": false,
                    "ratio": 0.22661166007107633
                  },
                  "seed4-outer2": {
                    "clean": false,
                    "ratio": 0.2039602760164118
                  },
                  "seed4-outer3": {
                    "clean": false,
                    "ratio": 0.20701403464288903
                  },
                  "seed4-outer4": {
                    "clean": false,
                    "ratio": 0.2083334127602901
                  },
                  "seed4-outer5": {
                    "clean": false,
                    "ratio": 0.2752403456002158
                  },
                  "seed4-outer6": {
                    "clean": false,
                    "ratio": 0.1803958620501672
                  },
                  "seed4-outer7": {
                    "clean": false,
                    "ratio": 0.2350415430982928
                  },
                  "seed4-outer8": {
                    "clean": false,
                    "ratio": 0.21352175981714505
                  }
                },
                "worst": "inf"
              },
              "utility": true
            }
          },
          "fit_count": 72,
          "fit_seal_sha256": "27d6023767bb3ad2bc6f348e9ad78db3c9bc5221e980cdc46a9191761f73c693",
          "framework_followup_supported": false,
          "hosts_sha256": "f73bb67abae3121c79c746c72b23a74b047fa759c94417cacb950d03feecce74",
          "intake_proof": {
            "analysis_receipt_sha256": "c33dd064aa14bea0e0ffd4a4f7c4c6a14499b236dcbe671154806f7f4782172c",
            "artifact_manifest_sha256": "c3954f1bdf9aada104b599e3385167ac778401e40fabc12adddf48e85c61ed77",
            "contract_sha256": "3e299e806f764f1eec508a6f2be26a1d177547a221e4fce8911634d65be3fbb9",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-19_mvcnet_view_supervision_001_lab10-full-w1",
            "transaction_id": "2026-12-19_mvcnet_view_supervision_001_lab10-tx",
            "transfer_bytes": 20632762,
            "verified": true
          },
          "outcome": "TIMING_REVIEW",
          "round_id": "mvcnet-view-supervision-001-v1",
          "run_id": "2026-12-19_mvcnet_view_supervision_001_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [],
          "transaction_id": "2026-12-19_mvcnet_view_supervision_001_lab10-tx",
          "utility": true
        },
        "next_training_authorized": false,
        "reason": "UNCERTAIN_TIMING",
        "round_id": "mvcnet-view-supervision-001-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-view-supervision-001-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-view-supervision-001-v1",
      "round_id": "mvcnet-view-supervision-001-v1",
      "run": {
        "bundle_id": "2026-12-19_mvcnet_view_supervision_001_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 33.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 148,
        "recorded_at": "2026-12-19T12:11:02.153069+00:00",
        "round_id": "mvcnet-view-supervision-001-v1",
        "run_prefix": "2026-12-19_mvcnet_view_supervision_001_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-19T12:13:07.682613+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-19_mvcnet_view_supervision_001_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-19T12:13:15.813752+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-19_mvcnet_view_supervision_001_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-19T12:13:31.562402+00:00",
            "result": {
              "action": "WAIT_FOR_RESOURCES",
              "node_id": "qualification",
              "run_id": "2026-12-19_mvcnet_view_supervision_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "3e299e806f764f1eec508a6f2be26a1d177547a221e4fce8911634d65be3fbb9",
                "execution_seconds": 3.0077412128448486,
                "queue_seconds": 11.201233148574829,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-19_mvcnet_view_supervision_001_lab10-full-w1",
                "transaction_id": "2026-12-19_mvcnet_view_supervision_001_lab10-tx",
                "waiting_for_resources": true,
                "wall_seconds": 14.208974361419678
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-19T13:34:18.226013+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-19_mvcnet_view_supervision_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "3e299e806f764f1eec508a6f2be26a1d177547a221e4fce8911634d65be3fbb9",
                "execution_seconds": 4703.813192367554,
                "queue_seconds": 157.14916563034058,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-19_mvcnet_view_supervision_001_lab10-full-w1",
                "transaction_id": "2026-12-19_mvcnet_view_supervision_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 4860.962357997894
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-19T17:07:52.688151+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-19_mvcnet_view_supervision_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "3e299e806f764f1eec508a6f2be26a1d177547a221e4fce8911634d65be3fbb9",
                "execution_seconds": 17451.90324282646,
                "queue_seconds": 221.60340118408203,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-19_mvcnet_view_supervision_001_lab10-full-w1",
                "transaction_id": "2026-12-19_mvcnet_view_supervision_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 17673.506644010544
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-19T18:08:03.447681+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-19_mvcnet_view_supervision_001_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "3e299e806f764f1eec508a6f2be26a1d177547a221e4fce8911634d65be3fbb9",
                "execution_seconds": 19535.079523086548,
                "queue_seconds": 237.77453136444092,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-19_mvcnet_view_supervision_001_lab10-full-w1",
                "transaction_id": "2026-12-19_mvcnet_view_supervision_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 19772.85405445099
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-19T18:13:05.783085+00:00",
            "result": {
              "analysis_receipt_sha256": "c33dd064aa14bea0e0ffd4a4f7c4c6a14499b236dcbe671154806f7f4782172c",
              "artifact_manifest_sha256": "c3954f1bdf9aada104b599e3385167ac778401e40fabc12adddf48e85c61ed77",
              "contract_sha256": "3e299e806f764f1eec508a6f2be26a1d177547a221e4fce8911634d65be3fbb9",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-19_mvcnet_view_supervision_001_lab10-full-w1",
              "transaction_id": "2026-12-19_mvcnet_view_supervision_001_lab10-tx",
              "transfer_bytes": 20632762,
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
        "mvcnet_raw_supervision_analysis": {
          "arm_pass": {
            "C": false,
            "M4": false,
            "P": false
          },
          "check_count": 72,
          "contract_sha256": "ef7bbfb377b60009816fe2b396993daab91819d8ce3a95fadc30a7b9816e9065",
          "datasets": {
            "BNCI2014001": {
              "arm_accuracy_pct": {
                "C": 59.62577160493827,
                "M4": 59.62577160493827,
                "P": 59.16280864197531,
                "R1": 59.114583333333336
              },
              "arm_pass": {
                "C": false,
                "M4": false,
                "P": false
              },
              "contrasts_pp": {
                "C-M4": {
                  "by_person": {
                    "0": 0.3472222222222222,
                    "1": -0.5208333333333334,
                    "2": 0.8680555555555556,
                    "3": 0.9548611111111112,
                    "4": 1.8229166666666667,
                    "5": -1.4756944444444444,
                    "6": -1.0416666666666667,
                    "7": -0.8680555555555556,
                    "8": -0.08680555555555555
                  },
                  "by_seed": {
                    "1": 0.3279320987654321,
                    "2": -0.3279320987654321
                  },
                  "checks": {
                    "harm_guard": true,
                    "loo_positive": false,
                    "minimum": false,
                    "seed_positive": false,
                    "severe_guard": true
                  },
                  "largest_gain_person": 4,
                  "leave_one_out_pp": {
                    "0": -0.043402777777777776,
                    "1": 0.06510416666666667,
                    "2": -0.10850694444444445,
                    "3": -0.1193576388888889,
                    "4": -0.22786458333333334,
                    "5": 0.18446180555555555,
                    "6": 0.13020833333333334,
                    "7": 0.10850694444444445,
                    "8": 0.010850694444444444
                  },
                  "mean": 0.0,
                  "mean_excluding_largest_gain_person": -0.22786458333333334,
                  "new_correct": 352,
                  "new_wrong": 352,
                  "people_harmed_10": [],
                  "people_harmed_5": [],
                  "person_bootstrap95": [
                    -0.6462191358024691,
                    0.6751543209876544
                  ],
                  "threshold_pp": 0.6
                },
                "C-R1": {
                  "by_person": {
                    "0": 0.2604166666666667,
                    "1": -1.3020833333333333,
                    "2": 0.6076388888888888,
                    "3": -0.8680555555555556,
                    "4": 0.2604166666666667,
                    "5": 2.0833333333333335,
                    "6": 0.4340277777777778,
                    "7": -1.1284722222222223,
                    "8": 4.253472222222222
                  },
                  "by_seed": {
                    "1": 0.4243827160493827,
                    "2": 0.5979938271604939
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
                    "0": 0.5425347222222222,
                    "1": 0.7378472222222222,
                    "2": 0.4991319444444444,
                    "3": 0.68359375,
                    "4": 0.5425347222222222,
                    "5": 0.3146701388888889,
                    "6": 0.5208333333333334,
                    "7": 0.7161458333333334,
                    "8": 0.043402777777777776
                  },
                  "mean": 0.5111882716049383,
                  "mean_excluding_largest_gain_person": 0.043402777777777776,
                  "new_correct": 536,
                  "new_wrong": 483,
                  "people_harmed_10": [],
                  "people_harmed_5": [],
                  "person_bootstrap95": [
                    -0.45331790123456783,
                    1.6784818672839297
                  ],
                  "threshold_pp": 1.0
                },
                "M4-R1": {
                  "by_person": {
                    "0": -0.08680555555555555,
                    "1": -0.78125,
                    "2": -0.2604166666666667,
                    "3": -1.8229166666666667,
                    "4": -1.5625,
                    "5": 3.5590277777777777,
                    "6": 1.4756944444444444,
                    "7": -0.2604166666666667,
                    "8": 4.340277777777778
                  },
                  "by_seed": {
                    "1": 0.09645061728395062,
                    "2": 0.9259259259259259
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
                    "0": 0.5859375,
                    "1": 0.6727430555555556,
                    "2": 0.6076388888888888,
                    "3": 0.8029513888888888,
                    "4": 0.7703993055555556,
                    "5": 0.13020833333333334,
                    "6": 0.390625,
                    "7": 0.6076388888888888,
                    "8": 0.032552083333333336
                  },
                  "mean": 0.5111882716049383,
                  "mean_excluding_largest_gain_person": 0.032552083333333336,
                  "new_correct": 525,
                  "new_wrong": 472,
                  "people_harmed_10": [],
                  "people_harmed_5": [],
                  "person_bootstrap95": [
                    -0.7233796296296297,
                    1.9290123456790123
                  ],
                  "threshold_pp": 1.0
                },
                "P-C": {
                  "by_person": {
                    "0": 2.951388888888889,
                    "1": -3.0381944444444446,
                    "2": 1.3020833333333333,
                    "3": -0.78125,
                    "4": -4.774305555555555,
                    "5": -3.732638888888889,
                    "6": -7.552083333333333,
                    "7": 7.378472222222222,
                    "8": 4.079861111111111
                  },
                  "by_seed": {
                    "1": -0.11574074074074074,
                    "2": -0.8101851851851852
                  },
                  "checks": {
                    "harm_guard": true,
                    "loo_positive": false,
                    "minimum": false,
                    "seed_positive": false,
                    "severe_guard": true
                  },
                  "largest_gain_person": 7,
                  "leave_one_out_pp": {
                    "0": -0.8897569444444444,
                    "1": -0.1410590277777778,
                    "2": -0.68359375,
                    "3": -0.4231770833333333,
                    "4": 0.0759548611111111,
                    "5": -0.054253472222222224,
                    "6": 0.4231770833333333,
                    "7": -1.4431423611111112,
                    "8": -1.0308159722222223
                  },
                  "mean": -0.46296296296296297,
                  "mean_excluding_largest_gain_person": -1.4431423611111112,
                  "new_correct": 817,
                  "new_wrong": 865,
                  "people_harmed_10": [],
                  "people_harmed_5": [
                    6
                  ],
                  "person_bootstrap95": [
                    -3.3371913580246915,
                    2.527006172839506
                  ],
                  "threshold_pp": 0.6
                },
                "P-M4": {
                  "by_person": {
                    "0": 3.298611111111111,
                    "1": -3.5590277777777777,
                    "2": 2.170138888888889,
                    "3": 0.1736111111111111,
                    "4": -2.951388888888889,
                    "5": -5.208333333333333,
                    "6": -8.59375,
                    "7": 6.510416666666667,
                    "8": 3.9930555555555554
                  },
                  "by_seed": {
                    "1": 0.21219135802469136,
                    "2": -1.1381172839506173
                  },
                  "checks": {
                    "harm_guard": false,
                    "loo_positive": false,
                    "minimum": false,
                    "seed_positive": false,
                    "severe_guard": true
                  },
                  "largest_gain_person": 7,
                  "leave_one_out_pp": {
                    "0": -0.9331597222222222,
                    "1": -0.0759548611111111,
                    "2": -0.7921006944444444,
                    "3": -0.5425347222222222,
                    "4": -0.1519097222222222,
                    "5": 0.13020833333333334,
                    "6": 0.5533854166666666,
                    "7": -1.3346354166666667,
                    "8": -1.0199652777777777
                  },
                  "mean": -0.46296296296296297,
                  "mean_excluding_largest_gain_person": -1.3346354166666667,
                  "new_correct": 811,
                  "new_wrong": 859,
                  "people_harmed_10": [],
                  "people_harmed_5": [
                    5,
                    6
                  ],
                  "person_bootstrap95": [
                    -3.5204475308641974,
                    2.4980709876543212
                  ],
                  "threshold_pp": 0.6
                },
                "P-R1": {
                  "by_person": {
                    "0": 3.2118055555555554,
                    "1": -4.340277777777778,
                    "2": 1.9097222222222223,
                    "3": -1.6493055555555556,
                    "4": -4.513888888888889,
                    "5": -1.6493055555555556,
                    "6": -7.118055555555555,
                    "7": 6.25,
                    "8": 8.333333333333334
                  },
                  "by_seed": {
                    "1": 0.30864197530864196,
                    "2": -0.21219135802469136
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
                    "0": -0.3472222222222222,
                    "1": 0.5967881944444444,
                    "2": -0.18446180555555555,
                    "3": 0.2604166666666667,
                    "4": 0.6184895833333334,
                    "5": 0.2604166666666667,
                    "6": 0.9440104166666666,
                    "7": -0.7269965277777778,
                    "8": -0.9874131944444444
                  },
                  "mean": 0.04822530864197531,
                  "mean_excluding_largest_gain_person": -0.9874131944444444,
                  "new_correct": 885,
                  "new_wrong": 880,
                  "people_harmed_10": [],
                  "people_harmed_5": [
                    6
                  ],
                  "person_bootstrap95": [
                    -3.0671296296296293,
                    3.3468364197530867
                  ],
                  "threshold_pp": 1.0
                }
              },
              "dataset": "BNCI2014001",
              "descriptive_timing": {
                "C": {
                  "median_seconds": 280.903,
                  "observed_without_contention": 1
                },
                "M4": {
                  "median_seconds": 155.8895,
                  "observed_without_contention": 1
                },
                "P": {
                  "median_seconds": 491.353,
                  "observed_without_contention": 1
                },
                "R1": {
                  "median_seconds": 145.8675,
                  "observed_without_contention": 0
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "source_probes": {
                  "fit-C-BNCI2014001-seed1-outer0": [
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
                      "head_grad_cos": [
                        0.7193366902626597,
                        0.7293606686655676,
                        0.739814547248508
                      ]
                    },
                    {
                      "affine_l2": [
                        0.2672708034515381,
                        0.2853526771068573,
                        0.253959596157074
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.03510313853621483,
                        0.03784136474132538,
                        0.03471286967396736
                      ],
                      "head_grad_cos": [
                        0.44653009368837615,
                        0.4440199063863348,
                        0.41389323382234816
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7510503530502319,
                        0.7343398332595825,
                        0.7505159974098206
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.04572400450706482,
                        0.0468507818877697,
                        0.04503939300775528
                      ],
                      "head_grad_cos": [
                        0.3350572070969322,
                        0.2505824791035368,
                        0.33824990981820247
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8931006193161011,
                        0.8908146023750305,
                        0.9227654933929443
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.05088173970580101,
                        0.06203622743487358,
                        0.059508029371500015
                      ],
                      "head_grad_cos": [
                        0.4195376968295783,
                        0.4389424974421317,
                        0.35383739393641966
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed1-outer1": [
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
                      "head_grad_cos": [
                        0.7167228686373912,
                        0.7309828480742736,
                        0.7386172539072723
                      ]
                    },
                    {
                      "affine_l2": [
                        0.2995885908603668,
                        0.29274091124534607,
                        0.2639602720737457
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.041654061526060104,
                        0.03719276562333107,
                        0.033898528665304184
                      ],
                      "head_grad_cos": [
                        0.4990826106364303,
                        0.4391985630147849,
                        0.36854741653268563
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8253486752510071,
                        0.7836034297943115,
                        0.9294723272323608
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.05253072455525398,
                        0.04278228059411049,
                        0.04346582666039467
                      ],
                      "head_grad_cos": [
                        0.42626289677508455,
                        0.2684273874657477,
                        0.39501356643991703
                      ]
                    },
                    {
                      "affine_l2": [
                        0.9906905889511108,
                        0.8681151270866394,
                        1.0552334785461426
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.061153072863817215,
                        0.05711846798658371,
                        0.05530669540166855
                      ],
                      "head_grad_cos": [
                        0.3912592047480368,
                        0.3963233783014621,
                        0.27934579675490073
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed1-outer2": [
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
                      "head_grad_cos": [
                        0.7145122093888556,
                        0.7301092251014338,
                        0.7361994595513094
                      ]
                    },
                    {
                      "affine_l2": [
                        0.28600969910621643,
                        0.2877979278564453,
                        0.2469528615474701
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0383329801261425,
                        0.038956813514232635,
                        0.03253874182701111
                      ],
                      "head_grad_cos": [
                        0.363055126297505,
                        0.3046800585293846,
                        0.24471327040140023
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7678201794624329,
                        0.7227555513381958,
                        0.8053766489028931
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0533512681722641,
                        0.04363982379436493,
                        0.04098450392484665
                      ],
                      "head_grad_cos": [
                        0.5012735426760608,
                        0.32660918285999385,
                        0.3834465626601278
                      ]
                    },
                    {
                      "affine_l2": [
                        1.0120794773101807,
                        0.8461009860038757,
                        0.8250130414962769
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.06013241410255432,
                        0.052377935498952866,
                        0.05155894532799721
                      ],
                      "head_grad_cos": [
                        0.3706827352984706,
                        0.3828071040648167,
                        0.2663926267368323
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed1-outer3": [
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
                      "head_grad_cos": [
                        0.751061271731087,
                        0.7464608507613364,
                        0.750159512654797
                      ]
                    },
                    {
                      "affine_l2": [
                        0.29242417216300964,
                        0.28040173649787903,
                        0.2752995491027832
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.04131956025958061,
                        0.0411035381257534,
                        0.03559845685958862
                      ],
                      "head_grad_cos": [
                        0.4174462162891791,
                        0.30395754039320266,
                        0.27500508010604796
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7755571603775024,
                        0.869590699672699,
                        0.8235098719596863
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.04285748302936554,
                        0.03868343308568001,
                        0.044588852673769
                      ],
                      "head_grad_cos": [
                        0.3842788195358197,
                        0.5326824728852563,
                        0.2736167040783988
                      ]
                    },
                    {
                      "affine_l2": [
                        1.0183005332946777,
                        0.942085862159729,
                        1.0321937799453735
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.06385442614555359,
                        0.057513099163770676,
                        0.05416865646839142
                      ],
                      "head_grad_cos": [
                        0.38470655456084113,
                        0.4197360556619656,
                        0.32504200345693246
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed1-outer4": [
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
                      "head_grad_cos": [
                        0.75201593674676,
                        0.7475374640503982,
                        0.7559346933213223
                      ]
                    },
                    {
                      "affine_l2": [
                        0.2689107060432434,
                        0.2796616554260254,
                        0.2757483720779419
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.04090878739953041,
                        0.04191132262349129,
                        0.03956029191613197
                      ],
                      "head_grad_cos": [
                        0.3838614556009189,
                        0.28548108025013796,
                        0.26230035748149316
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7550778985023499,
                        0.7630931735038757,
                        0.7834012508392334
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.04544294998049736,
                        0.04367434233427048,
                        0.044098857790231705
                      ],
                      "head_grad_cos": [
                        0.43831065665495705,
                        0.40639817102952114,
                        0.40107388972001895
                      ]
                    },
                    {
                      "affine_l2": [
                        0.9596165418624878,
                        0.8424910306930542,
                        0.9007318615913391
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.05436548590660095,
                        0.06020810082554817,
                        0.06339660286903381
                      ],
                      "head_grad_cos": [
                        0.46742228353488346,
                        0.4781595376686353,
                        0.3426181817184722
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed1-outer5": [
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
                      "head_grad_cos": [
                        0.7419661666215054,
                        0.7414721200809138,
                        0.7541761643697942
                      ]
                    },
                    {
                      "affine_l2": [
                        0.29562437534332275,
                        0.30966463685035706,
                        0.2852703034877777
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.040723588317632675,
                        0.04317377880215645,
                        0.03812703490257263
                      ],
                      "head_grad_cos": [
                        0.28644131509265264,
                        0.27451716104042334,
                        0.231924756260022
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8413717746734619,
                        0.8206392526626587,
                        0.8573926687240601
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.05459147319197655,
                        0.04378146305680275,
                        0.043071452528238297
                      ],
                      "head_grad_cos": [
                        0.38407394638818576,
                        0.29305761535235564,
                        0.3460822851398225
                      ]
                    },
                    {
                      "affine_l2": [
                        1.0098692178726196,
                        0.8723791241645813,
                        0.9373989701271057
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.06170861795544624,
                        0.05454903095960617,
                        0.0601457878947258
                      ],
                      "head_grad_cos": [
                        0.3583030831815238,
                        0.3105741217749853,
                        0.16538265725114548
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed1-outer6": [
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
                      "head_grad_cos": [
                        0.7600429054754858,
                        0.7507362485581736,
                        0.779686507081839
                      ]
                    },
                    {
                      "affine_l2": [
                        0.26921766996383667,
                        0.3103500306606293,
                        0.26214244961738586
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0405593179166317,
                        0.045320555567741394,
                        0.03893120586872101
                      ],
                      "head_grad_cos": [
                        0.37545310983679225,
                        0.423269294768468,
                        0.32374158576412604
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8483995795249939,
                        0.8158506751060486,
                        0.7813259363174438
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.05214086174964905,
                        0.0475585050880909,
                        0.048970356583595276
                      ],
                      "head_grad_cos": [
                        0.3164786463943383,
                        0.28857939035748165,
                        0.2538710287413353
                      ]
                    },
                    {
                      "affine_l2": [
                        1.074817180633545,
                        1.0681174993515015,
                        0.9739871621131897
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.052801650017499924,
                        0.051960062235593796,
                        0.04817517474293709
                      ],
                      "head_grad_cos": [
                        0.35236425911668934,
                        0.4454453188878126,
                        0.2299768777002748
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed1-outer7": [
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
                      "head_grad_cos": [
                        0.767213290042484,
                        0.76584213656904,
                        0.7904482344398772
                      ]
                    },
                    {
                      "affine_l2": [
                        0.26946404576301575,
                        0.3122867941856384,
                        0.27829238772392273
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.039266154170036316,
                        0.047070231288671494,
                        0.03588731586933136
                      ],
                      "head_grad_cos": [
                        0.314071434866954,
                        0.2733090215878257,
                        0.2769113932942695
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8664019703865051,
                        0.8215665221214294,
                        0.8171769380569458
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.06137942150235176,
                        0.05063367262482643,
                        0.05322453752160072
                      ],
                      "head_grad_cos": [
                        0.43528540174568237,
                        0.3821471892476125,
                        0.41149904895383593
                      ]
                    },
                    {
                      "affine_l2": [
                        0.9614564776420593,
                        1.0696372985839844,
                        1.0360620021820068
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.05975283309817314,
                        0.059182312339544296,
                        0.06525157392024994
                      ],
                      "head_grad_cos": [
                        0.23019719038543335,
                        0.3811358285095514,
                        0.2590583938393236
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed1-outer8": [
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
                      "head_grad_cos": [
                        0.7912719284174485,
                        0.7902125168660774,
                        0.7961499492315052
                      ]
                    },
                    {
                      "affine_l2": [
                        0.2954530715942383,
                        0.3050254285335541,
                        0.2923967242240906
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.03580644354224205,
                        0.04604607820510864,
                        0.03594984486699104
                      ],
                      "head_grad_cos": [
                        0.3184459792904184,
                        0.3263122018330483,
                        0.3084141646256692
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8898912668228149,
                        0.8710730075836182,
                        0.9517247080802917
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.06762901693582535,
                        0.05967206135392189,
                        0.057342734187841415
                      ],
                      "head_grad_cos": [
                        0.38318729706393606,
                        0.3910359189202493,
                        0.4001775006203635
                      ]
                    },
                    {
                      "affine_l2": [
                        0.9705908894538879,
                        1.0143134593963623,
                        0.9803570508956909
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.06051599234342575,
                        0.07648622244596481,
                        0.05931941047310829
                      ],
                      "head_grad_cos": [
                        0.2616772157631552,
                        0.3289672100438724,
                        0.3204951416458576
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed2-outer0": [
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
                      "head_grad_cos": [
                        0.5409889240421294,
                        0.548030667366801,
                        0.5091703137030754
                      ]
                    },
                    {
                      "affine_l2": [
                        0.2917880713939667,
                        0.28598517179489136,
                        0.288009375333786
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.03654563054442406,
                        0.03157404437661171,
                        0.03613360971212387
                      ],
                      "head_grad_cos": [
                        0.47831677178012194,
                        0.5585158342395138,
                        0.4888473832220904
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7397913932800293,
                        0.7384034991264343,
                        0.6793796420097351
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.05360328406095505,
                        0.0528297945857048,
                        0.05440161004662514
                      ],
                      "head_grad_cos": [
                        0.6725774176600902,
                        0.7047187177591221,
                        0.7251091733255702
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7747217416763306,
                        0.7940144538879395,
                        0.6999377608299255
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.049432411789894104,
                        0.05744139105081558,
                        0.04662052541971207
                      ],
                      "head_grad_cos": [
                        0.4033471936684804,
                        0.4017214634467728,
                        0.2572975258230512
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed2-outer1": [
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
                      "head_grad_cos": [
                        0.5591404602460917,
                        0.5618180065813795,
                        0.5338906110516168
                      ]
                    },
                    {
                      "affine_l2": [
                        0.3110422194004059,
                        0.30288323760032654,
                        0.2999112606048584
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.036911074072122574,
                        0.03310352563858032,
                        0.03576108068227768
                      ],
                      "head_grad_cos": [
                        0.44118143698304574,
                        0.4936894990911529,
                        0.4597601503157888
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7592647671699524,
                        0.7913849353790283,
                        0.7661447525024414
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.05146744102239609,
                        0.05352376773953438,
                        0.06099719554185867
                      ],
                      "head_grad_cos": [
                        0.5749775172122202,
                        0.6185324894711769,
                        0.6443566542099441
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8020098209381104,
                        0.9336476922035217,
                        0.9070858955383301
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.05884541943669319,
                        0.05735449865460396,
                        0.05801327899098396
                      ],
                      "head_grad_cos": [
                        0.3202276540326267,
                        0.42135254243108733,
                        0.3998649441862694
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed2-outer2": [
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
                      "head_grad_cos": [
                        0.566689422367771,
                        0.56145687495628,
                        0.5382091356146856
                      ]
                    },
                    {
                      "affine_l2": [
                        0.27482086420059204,
                        0.30557534098625183,
                        0.3083951771259308
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.03508136421442032,
                        0.0363449901342392,
                        0.03746781125664711
                      ],
                      "head_grad_cos": [
                        0.4643750844685235,
                        0.569099984094219,
                        0.532106463148625
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7193772196769714,
                        0.7481237649917603,
                        0.6662867665290833
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.05597250536084175,
                        0.04665243625640869,
                        0.053301528096199036
                      ],
                      "head_grad_cos": [
                        0.4828680432977571,
                        0.5866192566789519,
                        0.6054996399006656
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8230198621749878,
                        0.8554894328117371,
                        0.813546359539032
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.057669684290885925,
                        0.06163183972239494,
                        0.04541555419564247
                      ],
                      "head_grad_cos": [
                        0.2752284528621647,
                        0.45568250562896123,
                        0.24604925599443522
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed2-outer3": [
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
                      "head_grad_cos": [
                        0.5676394864154987,
                        0.5426923284458873,
                        0.5196693678369416
                      ]
                    },
                    {
                      "affine_l2": [
                        0.283894807100296,
                        0.3029666543006897,
                        0.30599498748779297
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.03686366230249405,
                        0.036417167633771896,
                        0.03981864079833031
                      ],
                      "head_grad_cos": [
                        0.476647029998496,
                        0.5209620737879597,
                        0.5043957312960041
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6957712173461914,
                        0.6072561144828796,
                        0.6816850900650024
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.052523065358400345,
                        0.052869994193315506,
                        0.04745755344629288
                      ],
                      "head_grad_cos": [
                        0.5794926277005381,
                        0.5904550010103982,
                        0.5527862599662446
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7914641499519348,
                        0.6763237714767456,
                        0.7331133484840393
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.04769190028309822,
                        0.046993356198072433,
                        0.04835014045238495
                      ],
                      "head_grad_cos": [
                        0.3711963205587153,
                        0.33254477042214703,
                        0.21976851043756226
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed2-outer4": [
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
                      "head_grad_cos": [
                        0.5561005035656778,
                        0.5337663344907508,
                        0.5104702646387344
                      ]
                    },
                    {
                      "affine_l2": [
                        0.3006622791290283,
                        0.30493655800819397,
                        0.29350727796554565
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.04121227189898491,
                        0.037355419248342514,
                        0.038966741412878036
                      ],
                      "head_grad_cos": [
                        0.46693097455355737,
                        0.5157709195628726,
                        0.4903167424095892
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7189987301826477,
                        0.7703666090965271,
                        0.7879854440689087
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.04871319606900215,
                        0.054747458547353745,
                        0.05942229926586151
                      ],
                      "head_grad_cos": [
                        0.5933986820436883,
                        0.6182255137083723,
                        0.5646801968275368
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8603112697601318,
                        0.7548999190330505,
                        0.7762253880500793
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0590016208589077,
                        0.04865057021379471,
                        0.05697798728942871
                      ],
                      "head_grad_cos": [
                        0.3244731090220466,
                        0.44727042343522344,
                        0.3444402088920221
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed2-outer5": [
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
                      "head_grad_cos": [
                        0.49437362151158465,
                        0.4833099673634782,
                        0.4641536153910169
                      ]
                    },
                    {
                      "affine_l2": [
                        0.2838318347930908,
                        0.3003029227256775,
                        0.305844783782959
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.035678695887327194,
                        0.036739666014909744,
                        0.038618773221969604
                      ],
                      "head_grad_cos": [
                        0.4477216522276407,
                        0.5093797351198067,
                        0.49873741524927073
                      ]
                    },
                    {
                      "affine_l2": [
                        0.753513753414154,
                        0.74894779920578,
                        0.7585407495498657
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.05396849662065506,
                        0.0529417060315609,
                        0.05265128239989281
                      ],
                      "head_grad_cos": [
                        0.4893110509307034,
                        0.6129829557299238,
                        0.5242066182994349
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8029099702835083,
                        0.7797802686691284,
                        0.7562143206596375
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0558089055120945,
                        0.05934901908040047,
                        0.05046163871884346
                      ],
                      "head_grad_cos": [
                        0.45015521100201167,
                        0.4158040917519782,
                        0.42134363807777786
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed2-outer6": [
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
                      "head_grad_cos": [
                        0.5258188539029144,
                        0.5141760097610153,
                        0.4971715007739582
                      ]
                    },
                    {
                      "affine_l2": [
                        0.31864726543426514,
                        0.2780708074569702,
                        0.3085315227508545
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.037151139229536057,
                        0.035104673355817795,
                        0.038580600172281265
                      ],
                      "head_grad_cos": [
                        0.5220381215631904,
                        0.5589919671301765,
                        0.5344723333696577
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6852028965950012,
                        0.702525794506073,
                        0.7448685765266418
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.048330049961805344,
                        0.0550374872982502,
                        0.058092378079891205
                      ],
                      "head_grad_cos": [
                        0.4246257230846429,
                        0.5353789344519353,
                        0.4190030711530489
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7162400484085083,
                        0.7394839525222778,
                        0.8430671691894531
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.048295579850673676,
                        0.05193052440881729,
                        0.047033511102199554
                      ],
                      "head_grad_cos": [
                        0.4783054907577393,
                        0.36211912404140023,
                        0.2829383536550265
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed2-outer7": [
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
                      "head_grad_cos": [
                        0.544079968139446,
                        0.5301540970642576,
                        0.5200854269577889
                      ]
                    },
                    {
                      "affine_l2": [
                        0.3019352853298187,
                        0.2794177830219269,
                        0.30538472533226013
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.03932177275419235,
                        0.03268475830554962,
                        0.037936992943286896
                      ],
                      "head_grad_cos": [
                        0.5322838603338466,
                        0.5804325527135006,
                        0.5388419128333377
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7011427879333496,
                        0.7878692746162415,
                        0.8922201991081238
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.055262912064790726,
                        0.05319033935666084,
                        0.059689123183488846
                      ],
                      "head_grad_cos": [
                        0.36565452724451314,
                        0.41393791205115776,
                        0.4075289333172504
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8361626267433167,
                        0.9077175259590149,
                        0.9052267670631409
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.051628950983285904,
                        0.05989396944642067,
                        0.05976660177111626
                      ],
                      "head_grad_cos": [
                        0.3788788809276349,
                        0.35623842649646975,
                        0.23862085589445034
                      ]
                    }
                  ],
                  "fit-C-BNCI2014001-seed2-outer8": [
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
                      "head_grad_cos": [
                        0.5849601117528551,
                        0.5933551078534758,
                        0.6027442705455563
                      ]
                    },
                    {
                      "affine_l2": [
                        0.28482264280319214,
                        0.282428115606308,
                        0.29159823060035706
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.039549607783555984,
                        0.03419652208685875,
                        0.041162993758916855
                      ],
                      "head_grad_cos": [
                        0.5820122963628058,
                        0.569577515065896,
                        0.5445826105624763
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6946148872375488,
                        0.7266347408294678,
                        0.7244718074798584
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.04784005880355835,
                        0.06062395125627518,
                        0.0596688874065876
                      ],
                      "head_grad_cos": [
                        0.4732968130627473,
                        0.4535425325755775,
                        0.4310574105751972
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8593792915344238,
                        0.8578527569770813,
                        0.9338559508323669
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.05924458056688309,
                        0.05493362247943878,
                        0.05572514608502388
                      ],
                      "head_grad_cos": [
                        0.5501341154972967,
                        0.3654809509860767,
                        0.41054074803709173
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed1-outer0": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": [
                        0.7193366902626597,
                        0.7293606686655676,
                        0.739814547248508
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
                      "head_grad_cos": [
                        0.42174486021137636,
                        0.4215387321045082,
                        0.4025387123459676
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
                      "head_grad_cos": [
                        0.3844694891469562,
                        0.3644893002354088,
                        0.3775535295096323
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
                      "head_grad_cos": [
                        0.40555834638798716,
                        0.3862797981482745,
                        0.3659405528205759
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed1-outer1": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": [
                        0.7167228686373912,
                        0.7309828480742736,
                        0.7386172539072723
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
                      "head_grad_cos": [
                        0.4931281376184126,
                        0.43178862769398585,
                        0.377323277240547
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
                      "head_grad_cos": [
                        0.3476615089479387,
                        0.22446417390026313,
                        0.3980321151214861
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
                      "head_grad_cos": [
                        0.34420699932608856,
                        0.3635789081352587,
                        0.2687156528952559
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed1-outer2": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": [
                        0.7145122093888556,
                        0.7301092251014338,
                        0.7361994595513094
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
                      "head_grad_cos": [
                        0.3790919618300751,
                        0.29348516184928153,
                        0.2841114124413173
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
                      "head_grad_cos": [
                        0.4802395808054675,
                        0.33355973118439186,
                        0.36993872994911614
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
                      "head_grad_cos": [
                        0.3696577537517255,
                        0.37713951801220186,
                        0.29723876645259456
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed1-outer3": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": [
                        0.751061271731087,
                        0.7464608507613364,
                        0.750159512654797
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
                      "head_grad_cos": [
                        0.4218617256416015,
                        0.3302626368290165,
                        0.2784269834593108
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
                      "head_grad_cos": [
                        0.5239286423179563,
                        0.5351584903116653,
                        0.26220185329569246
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
                      "head_grad_cos": [
                        0.38839393285936996,
                        0.41697315193387263,
                        0.30929325493309495
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed1-outer4": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": [
                        0.75201593674676,
                        0.7475374640503982,
                        0.7559346933213223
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
                      "head_grad_cos": [
                        0.3801870053807953,
                        0.30261009821446055,
                        0.2601151096008919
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
                      "head_grad_cos": [
                        0.3866068450111835,
                        0.36636663915100764,
                        0.37458877299264604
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
                      "head_grad_cos": [
                        0.460636924849171,
                        0.4937733399195689,
                        0.37435146880083514
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed1-outer5": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": [
                        0.7419661666215054,
                        0.7414721200809138,
                        0.7541761643697942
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
                      "head_grad_cos": [
                        0.30588548318059483,
                        0.2638114468818422,
                        0.2425080828511148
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
                      "head_grad_cos": [
                        0.3974311878536574,
                        0.315510429993963,
                        0.32538813487395557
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
                      "head_grad_cos": [
                        0.33128399657925245,
                        0.35069362088043576,
                        0.2674169520029277
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed1-outer6": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": [
                        0.7600429054754858,
                        0.7507362485581736,
                        0.779686507081839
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
                      "head_grad_cos": [
                        0.3320182092743022,
                        0.3650735228292625,
                        0.26476559186500453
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
                      "head_grad_cos": [
                        0.2850765714547905,
                        0.2810802354805806,
                        0.2504735076945402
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
                      "head_grad_cos": [
                        0.2840975919581731,
                        0.43052114211178333,
                        0.22485956902794713
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed1-outer7": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": [
                        0.767213290042484,
                        0.76584213656904,
                        0.7904482344398772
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
                      "head_grad_cos": [
                        0.2858601263049077,
                        0.27266095239313515,
                        0.27313502134614553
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
                      "head_grad_cos": [
                        0.402630875211515,
                        0.3850230233269618,
                        0.3758316527079242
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
                      "head_grad_cos": [
                        0.34041213717948837,
                        0.42769679636968283,
                        0.3567181140537279
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed1-outer8": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": [
                        0.7912719284174485,
                        0.7902125168660774,
                        0.7961499492315052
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
                      "head_grad_cos": [
                        0.3069892208756426,
                        0.35093364640902003,
                        0.30892362980276533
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
                      "head_grad_cos": [
                        0.36319808960108135,
                        0.3378819966093558,
                        0.37659379699104767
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
                      "head_grad_cos": [
                        0.25854820762263747,
                        0.3381817896449423,
                        0.3488446100311404
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed2-outer0": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": [
                        0.5409889240421294,
                        0.548030667366801,
                        0.5091703137030754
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
                      "head_grad_cos": [
                        0.5206191318386604,
                        0.5697642621883698,
                        0.49283397439674975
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
                      "head_grad_cos": [
                        0.6530035008749295,
                        0.6783250993849657,
                        0.7306354356416173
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
                      "head_grad_cos": [
                        0.3969329743840148,
                        0.37075459104542174,
                        0.3498963873663737
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed2-outer1": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": [
                        0.5591404602460917,
                        0.5618180065813795,
                        0.5338906110516168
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
                      "head_grad_cos": [
                        0.44472968088641635,
                        0.5118222936486372,
                        0.474231395298587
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
                      "head_grad_cos": [
                        0.5448823181118339,
                        0.6563301582116848,
                        0.6802836795120998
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
                      "head_grad_cos": [
                        0.3960903332336422,
                        0.3510644241660109,
                        0.23940274371585415
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed2-outer2": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": [
                        0.566689422367771,
                        0.56145687495628,
                        0.5382091356146856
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
                      "head_grad_cos": [
                        0.4906064572081403,
                        0.4931128285587493,
                        0.4624442129303207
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
                      "head_grad_cos": [
                        0.4935013367891198,
                        0.5834883152371669,
                        0.5833846830275885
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
                      "head_grad_cos": [
                        0.27259535983335076,
                        0.5253737087820055,
                        0.2511109251605531
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed2-outer3": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": [
                        0.5676394864154987,
                        0.5426923284458873,
                        0.5196693678369416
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
                      "head_grad_cos": [
                        0.48326621982569207,
                        0.5312867214888979,
                        0.5180623077885061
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
                      "head_grad_cos": [
                        0.5927129476068725,
                        0.6132238093399974,
                        0.6093272041405517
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
                      "head_grad_cos": [
                        0.38218789140631404,
                        0.44526788404486217,
                        0.23229554566362004
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed2-outer4": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": [
                        0.5561005035656778,
                        0.5337663344907508,
                        0.5104702646387344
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
                      "head_grad_cos": [
                        0.4542541461352517,
                        0.5136116627171112,
                        0.4863972072777082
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
                      "head_grad_cos": [
                        0.6042826096883187,
                        0.6415457201842605,
                        0.5900346830453249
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
                      "head_grad_cos": [
                        0.36636284286044124,
                        0.42770085183410933,
                        0.2986359524082886
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed2-outer5": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": [
                        0.49437362151158465,
                        0.4833099673634782,
                        0.4641536153910169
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
                      "head_grad_cos": [
                        0.41872551640705746,
                        0.5153803685426905,
                        0.4550146466867325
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
                      "head_grad_cos": [
                        0.51807316492402,
                        0.6061695061296495,
                        0.5281609198737451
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
                      "head_grad_cos": [
                        0.4137499635641896,
                        0.39699334600070224,
                        0.4161705724290987
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed2-outer6": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": [
                        0.5258188539029144,
                        0.5141760097610153,
                        0.4971715007739582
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
                      "head_grad_cos": [
                        0.5415921805491202,
                        0.6007084348539834,
                        0.5453988602591091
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
                      "head_grad_cos": [
                        0.42307065897273144,
                        0.5185857156382246,
                        0.3972389337990512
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
                      "head_grad_cos": [
                        0.4545518370996126,
                        0.378677727835151,
                        0.3199155749389644
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed2-outer7": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": [
                        0.544079968139446,
                        0.5301540970642576,
                        0.5200854269577889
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
                      "head_grad_cos": [
                        0.5314857935397984,
                        0.6111958942675237,
                        0.5729203334530715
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
                      "head_grad_cos": [
                        0.387398996923208,
                        0.45590101217261153,
                        0.4168086168054157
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
                      "head_grad_cos": [
                        0.39255697338588036,
                        0.3341949113890948,
                        0.23033630801863253
                      ]
                    }
                  ],
                  "fit-M4-BNCI2014001-seed2-outer8": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": [
                        0.5849601117528551,
                        0.5933551078534758,
                        0.6027442705455563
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
                      "head_grad_cos": [
                        0.5496757372759862,
                        0.5587243197582399,
                        0.503155987938199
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
                      "head_grad_cos": [
                        0.473007392236623,
                        0.4252695223365101,
                        0.4357489477536696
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
                      "head_grad_cos": [
                        0.5013919821676986,
                        0.3618491486277676,
                        0.38842716941518696
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed1-outer0": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9812086224555969,
                        0.5006610751152039,
                        0.4581461548805237
                      ],
                      "head_grad_cos": [
                        0.5346228692858656,
                        0.6670328416985675,
                        0.6107925174849529
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6064570546150208,
                        0.5092859864234924,
                        0.3575567901134491
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.04307222366333,
                        0.6202981472015381,
                        0.5094028115272522
                      ],
                      "head_grad_cos": [
                        0.13867393340894008,
                        0.31507150068877143,
                        0.2225409476008205
                      ]
                    },
                    {
                      "affine_l2": [
                        5.429667949676514,
                        4.677465438842773,
                        3.0487968921661377
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.9515725374221802,
                        0.6979045271873474,
                        0.6801124215126038
                      ],
                      "head_grad_cos": [
                        0.32962093467199766,
                        0.3264111887144088,
                        -0.13027745732847207
                      ]
                    },
                    {
                      "affine_l2": [
                        6.981348514556885,
                        6.170714378356934,
                        4.745284557342529
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.8415163159370422,
                        0.7548980712890625,
                        0.755858302116394
                      ],
                      "head_grad_cos": [
                        0.2442947311551518,
                        0.22187395089326045,
                        0.1616210265999981
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed1-outer1": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9895240664482117,
                        0.5066857933998108,
                        0.4576719105243683
                      ],
                      "head_grad_cos": [
                        0.532290300988735,
                        0.6532235538860542,
                        0.6304997594344429
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6511430740356445,
                        0.46181437373161316,
                        0.3105553090572357
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.024126648902893,
                        0.5989939570426941,
                        0.46910127997398376
                      ],
                      "head_grad_cos": [
                        0.19012596702556137,
                        0.39480541324595364,
                        0.19777000578526183
                      ]
                    },
                    {
                      "affine_l2": [
                        5.62661075592041,
                        4.456377029418945,
                        2.4540441036224365
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.9845303893089294,
                        0.6675059795379639,
                        0.6517965197563171
                      ],
                      "head_grad_cos": [
                        0.23115794421489538,
                        0.3352481770951511,
                        -0.1538947828646529
                      ]
                    },
                    {
                      "affine_l2": [
                        7.13725471496582,
                        5.855734348297119,
                        3.6270368099212646
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.8649917840957642,
                        0.7368999123573303,
                        0.7339072227478027
                      ],
                      "head_grad_cos": [
                        0.17374047177773072,
                        0.25090823175746607,
                        0.13027610411002438
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed1-outer2": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9880251884460449,
                        0.5043531060218811,
                        0.4554480016231537
                      ],
                      "head_grad_cos": [
                        0.5453633013321848,
                        0.6578634418350816,
                        0.6280805784243711
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6675634384155273,
                        0.47353675961494446,
                        0.30393779277801514
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.0571215152740479,
                        0.6444961428642273,
                        0.4872627258300781
                      ],
                      "head_grad_cos": [
                        0.15225575817355919,
                        0.3122939138324042,
                        0.1551333947735679
                      ]
                    },
                    {
                      "affine_l2": [
                        6.090470790863037,
                        4.920673370361328,
                        2.9059808254241943
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        1.051227331161499,
                        0.7211713194847107,
                        0.6700085401535034
                      ],
                      "head_grad_cos": [
                        0.12492062979571311,
                        0.2512686417894283,
                        0.05233162929592184
                      ]
                    },
                    {
                      "affine_l2": [
                        7.68841552734375,
                        6.317291736602783,
                        3.9880549907684326
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.9625020027160645,
                        0.8079045414924622,
                        0.832373321056366
                      ],
                      "head_grad_cos": [
                        0.22226600425156723,
                        0.2608810415264221,
                        0.21240713704049388
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed1-outer3": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9560540318489075,
                        0.4977661669254303,
                        0.4488198161125183
                      ],
                      "head_grad_cos": [
                        0.5618243505977092,
                        0.6821407309533736,
                        0.6410750431186241
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6233304738998413,
                        0.4318685233592987,
                        0.2915002703666687
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.9989474415779114,
                        0.6180013418197632,
                        0.45488911867141724
                      ],
                      "head_grad_cos": [
                        0.13401859781275854,
                        0.30705763685478704,
                        0.15313916261571392
                      ]
                    },
                    {
                      "affine_l2": [
                        5.35848331451416,
                        4.489658832550049,
                        2.595341682434082
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.9653481841087341,
                        0.6833505630493164,
                        0.6260731220245361
                      ],
                      "head_grad_cos": [
                        0.21238991117318967,
                        0.31542234515137135,
                        0.026143014512365302
                      ]
                    },
                    {
                      "affine_l2": [
                        6.468897342681885,
                        5.711827278137207,
                        3.8943655490875244
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.8246201872825623,
                        0.7714463472366333,
                        0.7549529671669006
                      ],
                      "head_grad_cos": [
                        0.19066941473628088,
                        0.3178695659038474,
                        0.172653663036669
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed1-outer4": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9743982553482056,
                        0.4954501986503601,
                        0.4436863362789154
                      ],
                      "head_grad_cos": [
                        0.5649547658359626,
                        0.6845955589906427,
                        0.6310640626727979
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6780241131782532,
                        0.5428027510643005,
                        0.32692864537239075
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.9752539992332458,
                        0.5961964726448059,
                        0.4125528335571289
                      ],
                      "head_grad_cos": [
                        0.1489538327247371,
                        0.28194534536235405,
                        0.08747617349499304
                      ]
                    },
                    {
                      "affine_l2": [
                        4.66728401184082,
                        4.317268371582031,
                        3.0099234580993652
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.9250196218490601,
                        0.6512734293937683,
                        0.6061800122261047
                      ],
                      "head_grad_cos": [
                        0.35618180688117607,
                        0.32457553992731036,
                        -0.0964561830053633
                      ]
                    },
                    {
                      "affine_l2": [
                        6.0543694496154785,
                        5.673907279968262,
                        4.417055130004883
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.7904766798019409,
                        0.7624828815460205,
                        0.7453143000602722
                      ],
                      "head_grad_cos": [
                        0.18244744355363302,
                        0.1921091580263029,
                        0.10525336476325786
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed1-outer5": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.983924925327301,
                        0.4986255466938019,
                        0.443412184715271
                      ],
                      "head_grad_cos": [
                        0.5473737391611462,
                        0.6751556991178356,
                        0.5951919627941513
                      ]
                    },
                    {
                      "affine_l2": [
                        0.567783772945404,
                        0.4608689844608307,
                        0.30149585008621216
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.0003893375396729,
                        0.583139181137085,
                        0.4864060878753662
                      ],
                      "head_grad_cos": [
                        0.135941889697438,
                        0.29187458541857025,
                        0.22448361920893728
                      ]
                    },
                    {
                      "affine_l2": [
                        5.465936183929443,
                        4.767930507659912,
                        2.9021902084350586
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.8971598148345947,
                        0.7049093842506409,
                        0.6301764845848083
                      ],
                      "head_grad_cos": [
                        0.2170690837059505,
                        0.21421416982908895,
                        -0.06004794444000343
                      ]
                    },
                    {
                      "affine_l2": [
                        7.014415264129639,
                        6.479244232177734,
                        4.488027572631836
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.7517995834350586,
                        0.7259070873260498,
                        0.7861658334732056
                      ],
                      "head_grad_cos": [
                        0.22110019488259056,
                        0.23048280284717815,
                        0.04337698267350014
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed1-outer6": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9478694796562195,
                        0.4948558807373047,
                        0.43036308884620667
                      ],
                      "head_grad_cos": [
                        0.6042986671945945,
                        0.6950594326341352,
                        0.5328620894940539
                      ]
                    },
                    {
                      "affine_l2": [
                        0.5590016841888428,
                        0.47218868136405945,
                        0.319359689950943
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.0152913331985474,
                        0.6208919286727905,
                        0.40694740414619446
                      ],
                      "head_grad_cos": [
                        0.14363667549092107,
                        0.2791117951061932,
                        0.19105739224028845
                      ]
                    },
                    {
                      "affine_l2": [
                        5.517819881439209,
                        4.512723445892334,
                        2.6528046131134033
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.9660767316818237,
                        0.6630561947822571,
                        0.592666745185852
                      ],
                      "head_grad_cos": [
                        0.2644164625262583,
                        0.26749499699105006,
                        -0.033570210173079464
                      ]
                    },
                    {
                      "affine_l2": [
                        6.768791198730469,
                        5.809488296508789,
                        4.090765476226807
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.8185228705406189,
                        0.7519093155860901,
                        0.7627024054527283
                      ],
                      "head_grad_cos": [
                        0.16388599683131685,
                        0.28150344368850416,
                        -0.0828035498188637
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed1-outer7": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.993385910987854,
                        0.5087851881980896,
                        0.4066871702671051
                      ],
                      "head_grad_cos": [
                        0.5612310041517121,
                        0.6941343667423687,
                        0.6071737487087001
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6481003165245056,
                        0.5000019669532776,
                        0.30752331018447876
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.0144490003585815,
                        0.6251937747001648,
                        0.45151063799858093
                      ],
                      "head_grad_cos": [
                        0.052522766973312054,
                        0.25355598466800144,
                        0.14446922587711397
                      ]
                    },
                    {
                      "affine_l2": [
                        6.208106517791748,
                        4.720907211303711,
                        2.498424768447876
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        1.0552617311477661,
                        0.6940246224403381,
                        0.6115341782569885
                      ],
                      "head_grad_cos": [
                        0.14526196185202098,
                        0.23719385363239243,
                        0.0523630788771027
                      ]
                    },
                    {
                      "affine_l2": [
                        8.050618171691895,
                        6.009202003479004,
                        3.641207456588745
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.9648705720901489,
                        0.8382648825645447,
                        0.7882549166679382
                      ],
                      "head_grad_cos": [
                        0.19348618177786847,
                        0.2509646561746335,
                        -0.18730730220179992
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed1-outer8": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        1.0218822956085205,
                        0.5094502568244934,
                        0.4226903021335602
                      ],
                      "head_grad_cos": [
                        0.5886323041771597,
                        0.723886409356541,
                        0.6136588171766226
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6984466314315796,
                        0.5571908950805664,
                        0.3073858618736267
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.0939643383026123,
                        0.6364100575447083,
                        0.4970075190067291
                      ],
                      "head_grad_cos": [
                        0.06256576680923902,
                        0.2527374439283487,
                        0.19598493008820875
                      ]
                    },
                    {
                      "affine_l2": [
                        5.851726055145264,
                        4.868945121765137,
                        2.336606740951538
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.9663880467414856,
                        0.868931770324707,
                        0.7001850605010986
                      ],
                      "head_grad_cos": [
                        0.1502386689595803,
                        0.22712445532130113,
                        -0.021245538724671522
                      ]
                    },
                    {
                      "affine_l2": [
                        7.141579627990723,
                        6.212250709533691,
                        3.170358896255493
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.9717505574226379,
                        0.8660142421722412,
                        0.7933011651039124
                      ],
                      "head_grad_cos": [
                        0.1687149623220378,
                        0.1686109785782802,
                        -0.03818191091072926
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed2-outer0": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.909551203250885,
                        0.48097214102745056,
                        0.31536629796028137
                      ],
                      "head_grad_cos": [
                        0.23569281749602666,
                        0.44737955274640384,
                        0.33353494079411894
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7168134450912476,
                        0.501706063747406,
                        0.38144928216934204
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.9879508018493652,
                        0.5739510655403137,
                        0.42158812284469604
                      ],
                      "head_grad_cos": [
                        0.10510046400337417,
                        0.42168133457169577,
                        -0.03733073783632072
                      ]
                    },
                    {
                      "affine_l2": [
                        5.833022594451904,
                        4.323086738586426,
                        2.5998899936676025
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.9016395211219788,
                        0.7190908193588257,
                        0.6695377230644226
                      ],
                      "head_grad_cos": [
                        0.3250834272008145,
                        0.4468131425843651,
                        0.19756532099356178
                      ]
                    },
                    {
                      "affine_l2": [
                        7.302911758422852,
                        5.715870380401611,
                        4.127985000610352
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.8974897265434265,
                        0.7224671244621277,
                        0.8036601543426514
                      ],
                      "head_grad_cos": [
                        0.20036691543655344,
                        0.2685009720281495,
                        0.06074316324127295
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed2-outer1": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.924575686454773,
                        0.4947431683540344,
                        0.3201443552970886
                      ],
                      "head_grad_cos": [
                        0.24110237590749747,
                        0.47056465521024987,
                        0.36794597012731833
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6699873208999634,
                        0.4835282266139984,
                        0.3590962588787079
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.9633845090866089,
                        0.5489523410797119,
                        0.4638482630252838
                      ],
                      "head_grad_cos": [
                        0.1854697247374646,
                        0.42146820913364064,
                        -0.13280568293969988
                      ]
                    },
                    {
                      "affine_l2": [
                        4.846249103546143,
                        4.24554967880249,
                        2.6226603984832764
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.7253277897834778,
                        0.7304936051368713,
                        0.6939936280250549
                      ],
                      "head_grad_cos": [
                        0.4745883932041574,
                        0.44405477111996206,
                        0.2450294980744964
                      ]
                    },
                    {
                      "affine_l2": [
                        5.883085250854492,
                        5.806545257568359,
                        4.159974575042725
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.7564077973365784,
                        0.7257674932479858,
                        0.7967278361320496
                      ],
                      "head_grad_cos": [
                        0.37112163726096226,
                        0.27968534449252325,
                        0.15467219734756765
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed2-outer2": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9142969250679016,
                        0.49377432465553284,
                        0.32222896814346313
                      ],
                      "head_grad_cos": [
                        0.273925694094292,
                        0.4682733311723035,
                        0.3802948909996451
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6627976298332214,
                        0.491781085729599,
                        0.3335553705692291
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.0414483547210693,
                        0.6042917966842651,
                        0.47851312160491943
                      ],
                      "head_grad_cos": [
                        0.09643002242350676,
                        0.3768955325599009,
                        -0.06105258022658168
                      ]
                    },
                    {
                      "affine_l2": [
                        5.63223123550415,
                        4.344079494476318,
                        2.457089424133301
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.8882173895835876,
                        0.7569178938865662,
                        0.6908710598945618
                      ],
                      "head_grad_cos": [
                        0.3519766515925051,
                        0.4427614500538355,
                        0.20619156078181688
                      ]
                    },
                    {
                      "affine_l2": [
                        7.029722690582275,
                        6.050284385681152,
                        3.751887559890747
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.879918098449707,
                        0.7369152903556824,
                        0.7277494072914124
                      ],
                      "head_grad_cos": [
                        0.22253701417647814,
                        0.2973293262932096,
                        0.05479678008852328
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed2-outer3": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.8877807259559631,
                        0.49318769574165344,
                        0.3154895305633545
                      ],
                      "head_grad_cos": [
                        0.2918508177151258,
                        0.45735569016847416,
                        0.4252306019714388
                      ]
                    },
                    {
                      "affine_l2": [
                        0.5804392695426941,
                        0.505558431148529,
                        0.3581096827983856
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.9562063217163086,
                        0.6048163771629333,
                        0.4403136968612671
                      ],
                      "head_grad_cos": [
                        0.2074607226886257,
                        0.39678996727391413,
                        -0.05218326977515212
                      ]
                    },
                    {
                      "affine_l2": [
                        5.605534553527832,
                        4.711343765258789,
                        2.7683753967285156
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.8803436756134033,
                        0.7422006130218506,
                        0.6984204649925232
                      ],
                      "head_grad_cos": [
                        0.29041732281257326,
                        0.3040161414215482,
                        0.24336238829457782
                      ]
                    },
                    {
                      "affine_l2": [
                        6.983107089996338,
                        5.9455742835998535,
                        3.876772880554199
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.8447016477584839,
                        0.7160760760307312,
                        0.7648776173591614
                      ],
                      "head_grad_cos": [
                        0.279632278074498,
                        0.23514545887307636,
                        0.14948130015378414
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed2-outer4": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.8737368583679199,
                        0.4933318495750427,
                        0.3140714466571808
                      ],
                      "head_grad_cos": [
                        0.2907990183283159,
                        0.44925721538536534,
                        0.4139389850567551
                      ]
                    },
                    {
                      "affine_l2": [
                        0.5772228240966797,
                        0.513592004776001,
                        0.3734320104122162
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.9510704874992371,
                        0.584635853767395,
                        0.37014979124069214
                      ],
                      "head_grad_cos": [
                        0.2433303310116563,
                        0.4044119190907385,
                        -0.03302346064723339
                      ]
                    },
                    {
                      "affine_l2": [
                        5.159759521484375,
                        4.042306423187256,
                        2.5506527423858643
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.8733286261558533,
                        0.7309637069702148,
                        0.6699729561805725
                      ],
                      "head_grad_cos": [
                        0.4092453514032038,
                        0.4129370746635722,
                        0.06187530914184482
                      ]
                    },
                    {
                      "affine_l2": [
                        6.477701663970947,
                        5.4528021812438965,
                        3.817049264907837
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.8314912915229797,
                        0.6985560059547424,
                        0.7669411301612854
                      ],
                      "head_grad_cos": [
                        0.34444857539150836,
                        0.31924806348104395,
                        0.08123835165902832
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed2-outer5": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.8582486510276794,
                        0.4877672791481018,
                        0.3184609115123749
                      ],
                      "head_grad_cos": [
                        0.3092592784484052,
                        0.40856645061793195,
                        0.348783385504734
                      ]
                    },
                    {
                      "affine_l2": [
                        0.7091310620307922,
                        0.5103529691696167,
                        0.3497669994831085
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.9078543186187744,
                        0.5554865598678589,
                        0.42763158679008484
                      ],
                      "head_grad_cos": [
                        0.286256131119279,
                        0.40098073181373434,
                        -0.18996399133160113
                      ]
                    },
                    {
                      "affine_l2": [
                        5.02530574798584,
                        4.294931888580322,
                        2.7885489463806152
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.7721607685089111,
                        0.7197242379188538,
                        0.7006613612174988
                      ],
                      "head_grad_cos": [
                        0.45167106424569536,
                        0.36890519297251245,
                        -0.2106913229837205
                      ]
                    },
                    {
                      "affine_l2": [
                        6.899562835693359,
                        5.877545356750488,
                        4.251391887664795
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.7272779941558838,
                        0.6948342323303223,
                        0.7858933210372925
                      ],
                      "head_grad_cos": [
                        0.3737191981142957,
                        0.3617692727745101,
                        0.12344144786050285
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed2-outer6": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.8443849086761475,
                        0.4883863031864166,
                        0.31829363107681274
                      ],
                      "head_grad_cos": [
                        0.3300945448647612,
                        0.44091159869562646,
                        0.3772911858546689
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6516259908676147,
                        0.49334660172462463,
                        0.39778199791908264
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.9507135152816772,
                        0.5842605233192444,
                        0.41015374660491943
                      ],
                      "head_grad_cos": [
                        0.32355038458078533,
                        0.4144969249404148,
                        -0.17188967640723618
                      ]
                    },
                    {
                      "affine_l2": [
                        4.9056878089904785,
                        4.2802042961120605,
                        2.580029010772705
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.8166886568069458,
                        0.7380262613296509,
                        0.6798860430717468
                      ],
                      "head_grad_cos": [
                        0.3197271364394513,
                        0.36967951221961803,
                        -0.11655681892576802
                      ]
                    },
                    {
                      "affine_l2": [
                        6.043392658233643,
                        5.529719352722168,
                        4.104441165924072
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.7720867395401001,
                        0.6919094920158386,
                        0.7789772748947144
                      ],
                      "head_grad_cos": [
                        0.3006043164090666,
                        0.30013793566445124,
                        0.18082716519477204
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed2-outer7": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.8929685950279236,
                        0.500821590423584,
                        0.3194740414619446
                      ],
                      "head_grad_cos": [
                        0.35721656115376665,
                        0.4532514860565616,
                        0.3740145905994072
                      ]
                    },
                    {
                      "affine_l2": [
                        0.6590316295623779,
                        0.5194212794303894,
                        0.3494269549846649
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.98349928855896,
                        0.594589352607727,
                        0.41251716017723083
                      ],
                      "head_grad_cos": [
                        0.3000005689668843,
                        0.4561884603991193,
                        -0.09999867444505356
                      ]
                    },
                    {
                      "affine_l2": [
                        5.783632755279541,
                        4.7208967208862305,
                        2.498260974884033
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.9096762537956238,
                        0.7905778288841248,
                        0.6903627514839172
                      ],
                      "head_grad_cos": [
                        0.11275890027519775,
                        0.20219904315651707,
                        0.007460471812354554
                      ]
                    },
                    {
                      "affine_l2": [
                        7.164073467254639,
                        6.143435955047607,
                        3.8853821754455566
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.8691397309303284,
                        0.7332436442375183,
                        0.7602232694625854
                      ],
                      "head_grad_cos": [
                        0.23118426178903545,
                        0.221545061885716,
                        0.15752188934734238
                      ]
                    }
                  ],
                  "fit-P-BNCI2014001-seed2-outer8": [
                    {
                      "affine_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.9154742360115051,
                        0.5037770867347717,
                        0.3217622637748718
                      ],
                      "head_grad_cos": [
                        0.3383907253177346,
                        0.4793949034552143,
                        0.41507900841002876
                      ]
                    },
                    {
                      "affine_l2": [
                        0.8087069392204285,
                        0.616829514503479,
                        0.3059592843055725
                      ],
                      "epoch": 5,
                      "feature_rel_l2": [
                        1.092719554901123,
                        0.6509448885917664,
                        0.47291916608810425
                      ],
                      "head_grad_cos": [
                        0.19684833289688586,
                        0.4276377994267131,
                        0.0008328115228530379
                      ]
                    },
                    {
                      "affine_l2": [
                        5.78657341003418,
                        4.56166934967041,
                        2.331386089324951
                      ],
                      "epoch": 50,
                      "feature_rel_l2": [
                        1.027376413345337,
                        0.8180961608886719,
                        0.720531165599823
                      ],
                      "head_grad_cos": [
                        0.14059427342679887,
                        0.244681228684601,
                        0.0021433960069962062
                      ]
                    },
                    {
                      "affine_l2": [
                        7.3772077560424805,
                        5.9072980880737305,
                        3.7597122192382812
                      ],
                      "epoch": 100,
                      "feature_rel_l2": [
                        1.0036594867706299,
                        0.824207603931427,
                        0.7644743919372559
                      ],
                      "head_grad_cos": [
                        0.18576692437401124,
                        0.2940492255591882,
                        0.17309793973560753
                      ]
                    }
                  ],
                  "fit-R1-BNCI2014001-seed1-outer0": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    }
                  ],
                  "fit-R1-BNCI2014001-seed1-outer1": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    }
                  ],
                  "fit-R1-BNCI2014001-seed1-outer2": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    }
                  ],
                  "fit-R1-BNCI2014001-seed1-outer3": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    }
                  ],
                  "fit-R1-BNCI2014001-seed1-outer4": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    }
                  ],
                  "fit-R1-BNCI2014001-seed1-outer5": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    }
                  ],
                  "fit-R1-BNCI2014001-seed1-outer6": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    }
                  ],
                  "fit-R1-BNCI2014001-seed1-outer7": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    }
                  ],
                  "fit-R1-BNCI2014001-seed1-outer8": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    }
                  ],
                  "fit-R1-BNCI2014001-seed2-outer0": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    }
                  ],
                  "fit-R1-BNCI2014001-seed2-outer1": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    }
                  ],
                  "fit-R1-BNCI2014001-seed2-outer2": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    }
                  ],
                  "fit-R1-BNCI2014001-seed2-outer3": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    }
                  ],
                  "fit-R1-BNCI2014001-seed2-outer4": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    }
                  ],
                  "fit-R1-BNCI2014001-seed2-outer5": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    }
                  ],
                  "fit-R1-BNCI2014001-seed2-outer6": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    }
                  ],
                  "fit-R1-BNCI2014001-seed2-outer7": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    }
                  ],
                  "fit-R1-BNCI2014001-seed2-outer8": [
                    {
                      "affine_l2": [],
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    },
                    {
                      "affine_l2": [],
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "head_grad_cos": []
                    }
                  ]
                },
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "fit-C-BNCI2014001-seed1-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.080450344085694,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5270108695652175,
                        "train_loss": 4.4308374002062045,
                        "val_acc": 0.575969827586207,
                        "val_ce_original": 1.0553295373916627,
                        "val_ce_sample_weighted": 1.0585853042273685
                      },
                      "11-20": {
                        "gradient_l2": 23.57741184234619,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6297826086956522,
                        "train_loss": 3.7025043569762133,
                        "val_acc": 0.6753232758620691,
                        "val_ce_original": 0.866674033999443,
                        "val_ce_sample_weighted": 0.873620728172105
                      },
                      "21-30": {
                        "gradient_l2": 21.044421577453612,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6632608695652175,
                        "train_loss": 3.44366792728161,
                        "val_acc": 0.6996767241379309,
                        "val_ce_original": 0.8018418794870377,
                        "val_ce_sample_weighted": 0.8103601492684464
                      },
                      "81-90": {
                        "gradient_l2": 18.953331565856935,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7199728260869567,
                        "train_loss": 2.898595299802978,
                        "val_acc": 0.735021551724138,
                        "val_ce_original": 0.7261285702387493,
                        "val_ce_sample_weighted": 0.7334342088164953
                      },
                      "91-100": {
                        "gradient_l2": 19.490450191497803,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7244565217391303,
                        "train_loss": 2.8666214778505523,
                        "val_acc": 0.7313577586206896,
                        "val_ce_original": 0.7232058890660604,
                        "val_ce_sample_weighted": 0.7300744723657082
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.51187515258789,
                      "learning_rate": 0.001,
                      "train_acc": 0.7271739130434782,
                      "train_loss": 2.8567417490071265,
                      "val_acc": 0.7510775862068966,
                      "val_ce_original": 0.7025390525658926,
                      "val_ce_sample_weighted": 0.7092024355099119
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed1-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 14.704267883300782,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5452717391304348,
                        "train_loss": 4.3259082818853445,
                        "val_acc": 0.6063577586206896,
                        "val_ce_original": 1.0174234016736348,
                        "val_ce_sample_weighted": 1.0181988664742172
                      },
                      "11-20": {
                        "gradient_l2": 23.565211486816406,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6558152173913043,
                        "train_loss": 3.5374063997433103,
                        "val_acc": 0.7026939655172414,
                        "val_ce_original": 0.8186636157830556,
                        "val_ce_sample_weighted": 0.8211751440475726
                      },
                      "21-30": {
                        "gradient_l2": 22.214048194885255,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6889402173913044,
                        "train_loss": 3.255931135703777,
                        "val_acc": 0.7334051724137931,
                        "val_ce_original": 0.7506067510445912,
                        "val_ce_sample_weighted": 0.7555076042125964
                      },
                      "81-90": {
                        "gradient_l2": 18.45029420852661,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7475815217391304,
                        "train_loss": 2.7046950886989465,
                        "val_acc": 0.7686422413793104,
                        "val_ce_original": 0.6559529519081115,
                        "val_ce_sample_weighted": 0.6595015332616608
                      },
                      "91-100": {
                        "gradient_l2": 19.729963779449463,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7506793478260869,
                        "train_loss": 2.668926895692431,
                        "val_acc": 0.7646551724137931,
                        "val_ce_original": 0.6529392325878142,
                        "val_ce_sample_weighted": 0.6556516647338867
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.467803001403809,
                      "learning_rate": 0.001,
                      "train_acc": 0.7483695652173913,
                      "train_loss": 2.722859292194761,
                      "val_acc": 0.7769396551724138,
                      "val_ce_original": 0.6465268353621165,
                      "val_ce_sample_weighted": 0.6512652286167803
                    },
                    "selected_epoch": 83,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed1-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.766341876983642,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5208152173913043,
                        "train_loss": 4.467635898343448,
                        "val_acc": 0.5660560344827585,
                        "val_ce_original": 1.0741146190961202,
                        "val_ce_sample_weighted": 1.0766976124253766
                      },
                      "11-20": {
                        "gradient_l2": 18.180491256713868,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6222826086956521,
                        "train_loss": 3.749161415675591,
                        "val_acc": 0.6544181034482759,
                        "val_ce_original": 0.9016015231609344,
                        "val_ce_sample_weighted": 0.9062953653006719
                      },
                      "21-30": {
                        "gradient_l2": 23.42898645401001,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6556249999999999,
                        "train_loss": 3.507404686253646,
                        "val_acc": 0.6825431034482758,
                        "val_ce_original": 0.8422302353382112,
                        "val_ce_sample_weighted": 0.8492920612466746
                      },
                      "81-90": {
                        "gradient_l2": 18.81672410964966,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7120108695652172,
                        "train_loss": 2.97578169354077,
                        "val_acc": 0.7158405172413793,
                        "val_ce_original": 0.7659809428453446,
                        "val_ce_sample_weighted": 0.7720677156900537
                      },
                      "91-100": {
                        "gradient_l2": 20.2855016708374,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7195652173913043,
                        "train_loss": 2.9362368509687222,
                        "val_acc": 0.7139008620689655,
                        "val_ce_original": 0.7633454630772273,
                        "val_ce_sample_weighted": 0.7687965169035156
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.64737319946289,
                      "learning_rate": 0.001,
                      "train_acc": 0.7103260869565218,
                      "train_loss": 2.955232131070104,
                      "val_acc": 0.7295258620689655,
                      "val_ce_original": 0.7562426825364431,
                      "val_ce_sample_weighted": 0.7627004487761135
                    },
                    "selected_epoch": 91,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed1-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.91162748336792,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5410326086956522,
                        "train_loss": 4.352174649156373,
                        "val_acc": 0.5967672413793104,
                        "val_ce_original": 1.0304254428545634,
                        "val_ce_sample_weighted": 1.0328399214251287
                      },
                      "11-20": {
                        "gradient_l2": 19.856707763671874,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.649429347826087,
                        "train_loss": 3.5744777013515607,
                        "val_acc": 0.6915948275862069,
                        "val_ce_original": 0.8388274747133254,
                        "val_ce_sample_weighted": 0.8446391492054379
                      },
                      "21-30": {
                        "gradient_l2": 22.128835201263428,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6829891304347826,
                        "train_loss": 3.307772525425615,
                        "val_acc": 0.7140086206896552,
                        "val_ce_original": 0.7782334236303965,
                        "val_ce_sample_weighted": 0.7849125284573129
                      },
                      "81-90": {
                        "gradient_l2": 18.60850133895874,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7366304347826087,
                        "train_loss": 2.801779470361512,
                        "val_acc": 0.7507543103448275,
                        "val_ce_original": 0.6942935142914454,
                        "val_ce_sample_weighted": 0.6976285511049731
                      },
                      "91-100": {
                        "gradient_l2": 22.598871421813964,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7411956521739131,
                        "train_loss": 2.7661285293513336,
                        "val_acc": 0.7497844827586206,
                        "val_ce_original": 0.6869265604019166,
                        "val_ce_sample_weighted": 0.6904237101817954
                      }
                    },
                    "selected": {
                      "gradient_l2": 21.315441131591797,
                      "learning_rate": 0.001,
                      "train_acc": 0.7402173913043478,
                      "train_loss": 2.7531260128678947,
                      "val_acc": 0.7618534482758621,
                      "val_ce_original": 0.6815609395503998,
                      "val_ce_sample_weighted": 0.6881989754479507
                    },
                    "selected_epoch": 94,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed1-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 14.567781066894531,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5335597826086956,
                        "train_loss": 4.3749710769488885,
                        "val_acc": 0.5896551724137932,
                        "val_ce_original": 1.0382063468297322,
                        "val_ce_sample_weighted": 1.041459149738838
                      },
                      "11-20": {
                        "gradient_l2": 18.31037836074829,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6434510869565218,
                        "train_loss": 3.6068785067262326,
                        "val_acc": 0.7037715517241379,
                        "val_ce_original": 0.8383144740263623,
                        "val_ce_sample_weighted": 0.8432132114624155
                      },
                      "21-30": {
                        "gradient_l2": 19.17080421447754,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6778260869565218,
                        "train_loss": 3.343551780848667,
                        "val_acc": 0.7216594827586207,
                        "val_ce_original": 0.7779752983649572,
                        "val_ce_sample_weighted": 0.7842139385897539
                      },
                      "81-90": {
                        "gradient_l2": 21.307057571411132,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7345380434782609,
                        "train_loss": 2.799573272672193,
                        "val_acc": 0.7600215517241379,
                        "val_ce_original": 0.6751994946599007,
                        "val_ce_sample_weighted": 0.6799191451278226
                      },
                      "91-100": {
                        "gradient_l2": 19.037615394592287,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7402989130434783,
                        "train_loss": 2.7515577604030743,
                        "val_acc": 0.7622844827586207,
                        "val_ce_original": 0.6669737093647321,
                        "val_ce_sample_weighted": 0.6711908659030652
                      }
                    },
                    "selected": {
                      "gradient_l2": 28.443273544311523,
                      "learning_rate": 0.001,
                      "train_acc": 0.7459239130434783,
                      "train_loss": 2.808152237842823,
                      "val_acc": 0.7737068965517241,
                      "val_ce_original": 0.663626762231191,
                      "val_ce_sample_weighted": 0.6695469556183651
                    },
                    "selected_epoch": 88,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed1-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.419026470184326,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5386141304347827,
                        "train_loss": 4.327149021214451,
                        "val_acc": 0.5979525862068965,
                        "val_ce_original": 1.0159232449531554,
                        "val_ce_sample_weighted": 1.0189533765973717
                      },
                      "11-20": {
                        "gradient_l2": 20.93927459716797,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6543749999999999,
                        "train_loss": 3.511791803919036,
                        "val_acc": 0.7034482758620689,
                        "val_ce_original": 0.8133465913931529,
                        "val_ce_sample_weighted": 0.8182025395590685
                      },
                      "21-30": {
                        "gradient_l2": 20.518619728088378,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6868478260869566,
                        "train_loss": 3.219013781794186,
                        "val_acc": 0.7279094827586207,
                        "val_ce_original": 0.741805216272672,
                        "val_ce_sample_weighted": 0.748093565990185
                      },
                      "81-90": {
                        "gradient_l2": 23.200127124786377,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.751141304347826,
                        "train_loss": 2.646103108340296,
                        "val_acc": 0.7663793103448276,
                        "val_ce_original": 0.6392805322011312,
                        "val_ce_sample_weighted": 0.6419828983216449
                      },
                      "91-100": {
                        "gradient_l2": 18.88278684616089,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7530163043478261,
                        "train_loss": 2.6036178305231292,
                        "val_acc": 0.7730603448275862,
                        "val_ce_original": 0.6285708257555961,
                        "val_ce_sample_weighted": 0.6315721987650312
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.940630912780762,
                      "learning_rate": 0.001,
                      "train_acc": 0.7459239130434783,
                      "train_loss": 2.627466004470299,
                      "val_acc": 0.7887931034482759,
                      "val_ce_original": 0.6097125500440598,
                      "val_ce_sample_weighted": 0.6128966962469036
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed1-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.969232940673828,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5276630434782609,
                        "train_loss": 4.412143500097867,
                        "val_acc": 0.5851293103448276,
                        "val_ce_original": 1.0443165059884387,
                        "val_ce_sample_weighted": 1.049356443717562
                      },
                      "11-20": {
                        "gradient_l2": 19.662226486206055,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6365489130434783,
                        "train_loss": 3.679213245572716,
                        "val_acc": 0.6767241379310345,
                        "val_ce_original": 0.8613474599520364,
                        "val_ce_sample_weighted": 0.8682917485977042
                      },
                      "21-30": {
                        "gradient_l2": 20.22619171142578,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6665217391304348,
                        "train_loss": 3.4305672620904857,
                        "val_acc": 0.7011853448275863,
                        "val_ce_original": 0.8088704637686412,
                        "val_ce_sample_weighted": 0.8162834225029781
                      },
                      "81-90": {
                        "gradient_l2": 18.75687551498413,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7229619565217391,
                        "train_loss": 2.913633952058595,
                        "val_acc": 0.7339439655172414,
                        "val_ce_original": 0.732833010951678,
                        "val_ce_sample_weighted": 0.7379606448370835
                      },
                      "91-100": {
                        "gradient_l2": 18.97812166213989,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7244021739130435,
                        "train_loss": 2.8823229008707507,
                        "val_acc": 0.7311422413793103,
                        "val_ce_original": 0.7307601729035378,
                        "val_ce_sample_weighted": 0.7361451652543298
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.2028226852417,
                      "learning_rate": 0.001,
                      "train_acc": 0.7247282608695652,
                      "train_loss": 2.921234097974054,
                      "val_acc": 0.75,
                      "val_ce_original": 0.72290926973025,
                      "val_ce_sample_weighted": 0.7273421020343386
                    },
                    "selected_epoch": 82,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed1-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.148435592651367,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5224184782608696,
                        "train_loss": 4.46832846156482,
                        "val_acc": 0.5664870689655173,
                        "val_ce_original": 1.0753293697039288,
                        "val_ce_sample_weighted": 1.0781831356985816
                      },
                      "11-20": {
                        "gradient_l2": 20.847400283813478,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6292934782608696,
                        "train_loss": 3.7479462574268205,
                        "val_acc": 0.6623922413793104,
                        "val_ce_original": 0.9048794261614482,
                        "val_ce_sample_weighted": 0.9103202854764871
                      },
                      "21-30": {
                        "gradient_l2": 18.90170736312866,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.660054347826087,
                        "train_loss": 3.4936433718122286,
                        "val_acc": 0.6854525862068966,
                        "val_ce_original": 0.8509236033757528,
                        "val_ce_sample_weighted": 0.857110342897218
                      },
                      "81-90": {
                        "gradient_l2": 19.84052743911743,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7191032608695652,
                        "train_loss": 2.9484994279927217,
                        "val_acc": 0.7286637931034483,
                        "val_ce_original": 0.7514787264664967,
                        "val_ce_sample_weighted": 0.7571904285200712
                      },
                      "91-100": {
                        "gradient_l2": 18.068241024017333,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7277173913043478,
                        "train_loss": 2.901279536814525,
                        "val_acc": 0.7224137931034484,
                        "val_ce_original": 0.7528542413314183,
                        "val_ce_sample_weighted": 0.7590065205919332
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.72047233581543,
                      "learning_rate": 0.001,
                      "train_acc": 0.7385869565217391,
                      "train_loss": 2.9474437401212494,
                      "val_acc": 0.7446120689655172,
                      "val_ce_original": 0.7370045721530915,
                      "val_ce_sample_weighted": 0.7444273130647068
                    },
                    "selected_epoch": 82,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed1-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 20.77457962036133,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5323641304347826,
                        "train_loss": 4.388691394082431,
                        "val_acc": 0.5827586206896551,
                        "val_ce_original": 1.0392406149705251,
                        "val_ce_sample_weighted": 1.046730750799179
                      },
                      "11-20": {
                        "gradient_l2": 21.404928112030028,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6345380434782608,
                        "train_loss": 3.6694804783525137,
                        "val_acc": 0.6617456896551723,
                        "val_ce_original": 0.8814788579940795,
                        "val_ce_sample_weighted": 0.8895255810227887
                      },
                      "21-30": {
                        "gradient_l2": 19.403433895111085,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.66125,
                        "train_loss": 3.4424699026962804,
                        "val_acc": 0.6816810344827586,
                        "val_ce_original": 0.8384844372669855,
                        "val_ce_sample_weighted": 0.8479780973031603
                      },
                      "81-90": {
                        "gradient_l2": 19.79653606414795,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7214130434782609,
                        "train_loss": 2.9191104987571976,
                        "val_acc": 0.7289870689655172,
                        "val_ce_original": 0.7462276683251063,
                        "val_ce_sample_weighted": 0.7558280798895606
                      },
                      "91-100": {
                        "gradient_l2": 18.77225704193115,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7242391304347826,
                        "train_loss": 2.878703802824021,
                        "val_acc": 0.7232758620689655,
                        "val_ce_original": 0.7506780825058619,
                        "val_ce_sample_weighted": 0.7601656375260188
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.616718292236328,
                      "learning_rate": 0.001,
                      "train_acc": 0.7209239130434782,
                      "train_loss": 2.8354489022287828,
                      "val_acc": 0.740301724137931,
                      "val_ce_original": 0.7387994945049285,
                      "val_ce_sample_weighted": 0.7479462983279392
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed2-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.94095754623413,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5375271739130436,
                        "train_loss": 4.379906995954185,
                        "val_acc": 0.5614224137931034,
                        "val_ce_original": 1.0698047856489816,
                        "val_ce_sample_weighted": 1.0796339335112737
                      },
                      "11-20": {
                        "gradient_l2": 18.931418800354002,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6390217391304349,
                        "train_loss": 3.644894916435767,
                        "val_acc": 0.6476293103448276,
                        "val_ce_original": 0.8914561428626377,
                        "val_ce_sample_weighted": 0.9061395381031365
                      },
                      "21-30": {
                        "gradient_l2": 19.51945514678955,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6666032608695652,
                        "train_loss": 3.421932506972346,
                        "val_acc": 0.6762931034482759,
                        "val_ce_original": 0.838165353735288,
                        "val_ce_sample_weighted": 0.8541734402549677
                      },
                      "81-90": {
                        "gradient_l2": 17.792078018188477,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7263315217391304,
                        "train_loss": 2.8654227425312175,
                        "val_acc": 0.719396551724138,
                        "val_ce_original": 0.7494001974662146,
                        "val_ce_sample_weighted": 0.7655898453860448
                      },
                      "91-100": {
                        "gradient_l2": 20.701264953613283,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7310597826086958,
                        "train_loss": 2.8541411926006446,
                        "val_acc": 0.7223060344827585,
                        "val_ce_original": 0.7512496105829876,
                        "val_ce_sample_weighted": 0.7667464402215234
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.58879852294922,
                      "learning_rate": 0.001,
                      "train_acc": 0.7288043478260869,
                      "train_loss": 2.8143501076205024,
                      "val_acc": 0.7381465517241379,
                      "val_ce_original": 0.7336096425851186,
                      "val_ce_sample_weighted": 0.7487334537095037
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed2-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.42273416519165,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5525815217391304,
                        "train_loss": 4.254432094097138,
                        "val_acc": 0.5827586206896551,
                        "val_ce_original": 1.0312661723295846,
                        "val_ce_sample_weighted": 1.0402561635806644
                      },
                      "11-20": {
                        "gradient_l2": 20.265350914001466,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6660326086956522,
                        "train_loss": 3.445048494174562,
                        "val_acc": 0.6875,
                        "val_ce_original": 0.8343644440174103,
                        "val_ce_sample_weighted": 0.8468956201240934
                      },
                      "21-30": {
                        "gradient_l2": 18.680284786224366,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6940489130434783,
                        "train_loss": 3.1932330748130533,
                        "val_acc": 0.7078663793103448,
                        "val_ce_original": 0.7831227723757426,
                        "val_ce_sample_weighted": 0.7966633461672684
                      },
                      "81-90": {
                        "gradient_l2": 18.873800659179686,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7543749999999999,
                        "train_loss": 2.6270955435160936,
                        "val_acc": 0.7469827586206897,
                        "val_ce_original": 0.6878297181924184,
                        "val_ce_sample_weighted": 0.7033955067396164
                      },
                      "91-100": {
                        "gradient_l2": 21.198493194580077,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7575000000000001,
                        "train_loss": 2.6126654875689543,
                        "val_acc": 0.7488146551724137,
                        "val_ce_original": 0.6926861154039701,
                        "val_ce_sample_weighted": 0.7079764737651266
                      }
                    },
                    "selected": {
                      "gradient_l2": 21.520980834960938,
                      "learning_rate": 0.001,
                      "train_acc": 0.7578804347826087,
                      "train_loss": 2.5957786173656068,
                      "val_acc": 0.7607758620689655,
                      "val_ce_original": 0.6894042869408925,
                      "val_ce_sample_weighted": 0.7051661415346737
                    },
                    "selected_epoch": 100,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed2-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.772718715667725,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5213315217391304,
                        "train_loss": 4.4575023359265815,
                        "val_acc": 0.5581896551724139,
                        "val_ce_original": 1.0748059244950612,
                        "val_ce_sample_weighted": 1.0853452037120686
                      },
                      "11-20": {
                        "gradient_l2": 20.400451469421387,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6265217391304347,
                        "train_loss": 3.733915116458104,
                        "val_acc": 0.6523706896551724,
                        "val_ce_original": 0.8911717583735783,
                        "val_ce_sample_weighted": 0.9070653978092917
                      },
                      "21-30": {
                        "gradient_l2": 18.633187103271485,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6520380434782608,
                        "train_loss": 3.511886744663633,
                        "val_acc": 0.6711206896551725,
                        "val_ce_original": 0.8388154927889506,
                        "val_ce_sample_weighted": 0.8561105263644251
                      },
                      "81-90": {
                        "gradient_l2": 20.310650634765626,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.713233695652174,
                        "train_loss": 2.9871340291253454,
                        "val_acc": 0.7110991379310344,
                        "val_ce_original": 0.749302398065726,
                        "val_ce_sample_weighted": 0.7675478937810865
                      },
                      "91-100": {
                        "gradient_l2": 20.00515546798706,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7164945652173913,
                        "train_loss": 2.9642295344122527,
                        "val_acc": 0.7137931034482758,
                        "val_ce_original": 0.7483135923743248,
                        "val_ce_sample_weighted": 0.7655060395598412
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.487651824951172,
                      "learning_rate": 0.001,
                      "train_acc": 0.71875,
                      "train_loss": 2.95653326758023,
                      "val_acc": 0.7241379310344828,
                      "val_ce_original": 0.7403318305810292,
                      "val_ce_sample_weighted": 0.7564199515457811
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed2-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.952069759368896,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5492391304347827,
                        "train_loss": 4.295916159399624,
                        "val_acc": 0.5926724137931034,
                        "val_ce_original": 1.0264372944831845,
                        "val_ce_sample_weighted": 1.0362951991886926
                      },
                      "11-20": {
                        "gradient_l2": 19.36902732849121,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6596467391304348,
                        "train_loss": 3.5108498815832467,
                        "val_acc": 0.6966594827586208,
                        "val_ce_original": 0.8322881233692169,
                        "val_ce_sample_weighted": 0.8464377175117361
                      },
                      "21-30": {
                        "gradient_l2": 20.368412494659424,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6855163043478262,
                        "train_loss": 3.2839748407232348,
                        "val_acc": 0.7113146551724139,
                        "val_ce_original": 0.7835261058807373,
                        "val_ce_sample_weighted": 0.7986344886237177
                      },
                      "81-90": {
                        "gradient_l2": 19.557247161865234,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7394565217391303,
                        "train_loss": 2.7713013938788706,
                        "val_acc": 0.7456896551724138,
                        "val_ce_original": 0.6920965469876925,
                        "val_ce_sample_weighted": 0.7096012365715256
                      },
                      "91-100": {
                        "gradient_l2": 19.549327087402343,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7389945652173913,
                        "train_loss": 2.7568176146211294,
                        "val_acc": 0.7489224137931034,
                        "val_ce_original": 0.6919757974147797,
                        "val_ce_sample_weighted": 0.7090482402464439
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.993471145629883,
                      "learning_rate": 0.001,
                      "train_acc": 0.7402173913043478,
                      "train_loss": 2.7392810480347993,
                      "val_acc": 0.7586206896551724,
                      "val_ce_original": 0.6854694912830989,
                      "val_ce_sample_weighted": 0.7020395855451452
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed2-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.55004425048828,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5375815217391304,
                        "train_loss": 4.35380798496049,
                        "val_acc": 0.5683189655172413,
                        "val_ce_original": 1.0474107408523559,
                        "val_ce_sample_weighted": 1.056536427654069
                      },
                      "11-20": {
                        "gradient_l2": 18.146238136291505,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6482065217391304,
                        "train_loss": 3.581600823895684,
                        "val_acc": 0.6753232758620691,
                        "val_ce_original": 0.8546483951807022,
                        "val_ce_sample_weighted": 0.8682328011455208
                      },
                      "21-30": {
                        "gradient_l2": 19.47797918319702,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6759782608695653,
                        "train_loss": 3.334975797965609,
                        "val_acc": 0.6927801724137931,
                        "val_ce_original": 0.8004709722598393,
                        "val_ce_sample_weighted": 0.8146235594461704
                      },
                      "81-90": {
                        "gradient_l2": 19.97217426300049,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7444565217391304,
                        "train_loss": 2.7160749038745617,
                        "val_acc": 0.7507543103448275,
                        "val_ce_original": 0.6905624157190323,
                        "val_ce_sample_weighted": 0.7057113795444883
                      },
                      "91-100": {
                        "gradient_l2": 19.90676975250244,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7436956521739131,
                        "train_loss": 2.6855240538202483,
                        "val_acc": 0.7492456896551725,
                        "val_ce_original": 0.6927726422746976,
                        "val_ce_sample_weighted": 0.7074648423955359
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.107196807861328,
                      "learning_rate": 0.001,
                      "train_acc": 0.7480978260869565,
                      "train_loss": 2.7214944157107124,
                      "val_acc": 0.759698275862069,
                      "val_ce_original": 0.6966407348712286,
                      "val_ce_sample_weighted": 0.7121632052906628
                    },
                    "selected_epoch": 83,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed2-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 14.447255420684815,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.550679347826087,
                        "train_loss": 4.2679022340938975,
                        "val_acc": 0.5773706896551724,
                        "val_ce_original": 1.0278997671604158,
                        "val_ce_sample_weighted": 1.0380995565447315
                      },
                      "11-20": {
                        "gradient_l2": 19.012688732147218,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6596195652173913,
                        "train_loss": 3.4493890195057313,
                        "val_acc": 0.6831896551724138,
                        "val_ce_original": 0.8200709158182145,
                        "val_ce_sample_weighted": 0.8340769291951737
                      },
                      "21-30": {
                        "gradient_l2": 19.06303415298462,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6885597826086958,
                        "train_loss": 3.1839322690306036,
                        "val_acc": 0.7048491379310344,
                        "val_ce_original": 0.7684229787190755,
                        "val_ce_sample_weighted": 0.783340119698952
                      },
                      "81-90": {
                        "gradient_l2": 20.96253204345703,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7509782608695652,
                        "train_loss": 2.623755829704219,
                        "val_acc": 0.7477370689655172,
                        "val_ce_original": 0.6502232213815053,
                        "val_ce_sample_weighted": 0.6652062085168116
                      },
                      "91-100": {
                        "gradient_l2": 21.11942501068115,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7549456521739131,
                        "train_loss": 2.594516911999933,
                        "val_acc": 0.7519396551724138,
                        "val_ce_original": 0.6505351169904073,
                        "val_ce_sample_weighted": 0.6658226541404066
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.433941841125488,
                      "learning_rate": 0.001,
                      "train_acc": 0.7394021739130435,
                      "train_loss": 2.7113318032231826,
                      "val_acc": 0.7640086206896551,
                      "val_ce_original": 0.6488480418920517,
                      "val_ce_sample_weighted": 0.6645786859865846
                    },
                    "selected_epoch": 79,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed2-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.103053092956543,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5319836956521738,
                        "train_loss": 4.398170762226498,
                        "val_acc": 0.5630387931034483,
                        "val_ce_original": 1.0588311723868051,
                        "val_ce_sample_weighted": 1.068771976643595
                      },
                      "11-20": {
                        "gradient_l2": 17.687068367004393,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6406793478260869,
                        "train_loss": 3.6435546139190933,
                        "val_acc": 0.6627155172413792,
                        "val_ce_original": 0.8797860664129257,
                        "val_ce_sample_weighted": 0.8936002076699815
                      },
                      "21-30": {
                        "gradient_l2": 19.90796642303467,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6660054347826088,
                        "train_loss": 3.4009108822921226,
                        "val_acc": 0.6822198275862068,
                        "val_ce_original": 0.8272589562336604,
                        "val_ce_sample_weighted": 0.8428760118525604
                      },
                      "81-90": {
                        "gradient_l2": 20.371195316314697,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7258695652173912,
                        "train_loss": 2.8692383332499145,
                        "val_acc": 0.7196120689655172,
                        "val_ce_original": 0.7495102872451146,
                        "val_ce_sample_weighted": 0.7655374211483988
                      },
                      "91-100": {
                        "gradient_l2": 18.712611579895018,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7292934782608695,
                        "train_loss": 2.8397438028763085,
                        "val_acc": 0.7223060344827585,
                        "val_ce_original": 0.7462480787436168,
                        "val_ce_sample_weighted": 0.7615520196742025
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.294281005859375,
                      "learning_rate": 0.001,
                      "train_acc": 0.7288043478260869,
                      "train_loss": 2.8046161758488624,
                      "val_acc": 0.740301724137931,
                      "val_ce_original": 0.7386090377966563,
                      "val_ce_sample_weighted": 0.7536076358680067
                    },
                    "selected_epoch": 100,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed2-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.704149055480958,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5244565217391305,
                        "train_loss": 4.441686193285316,
                        "val_acc": 0.5605603448275862,
                        "val_ce_original": 1.0713766920566559,
                        "val_ce_sample_weighted": 1.0803148997241054
                      },
                      "11-20": {
                        "gradient_l2": 20.29956398010254,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.635,
                        "train_loss": 3.7026074520472827,
                        "val_acc": 0.6564655172413791,
                        "val_ce_original": 0.8968930375576021,
                        "val_ce_sample_weighted": 0.9099971590370967
                      },
                      "21-30": {
                        "gradient_l2": 19.678645515441893,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6626358695652175,
                        "train_loss": 3.454615024862618,
                        "val_acc": 0.6724137931034482,
                        "val_ce_original": 0.8515521476666132,
                        "val_ce_sample_weighted": 0.8658247582871338
                      },
                      "81-90": {
                        "gradient_l2": 20.13744411468506,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7244293478260869,
                        "train_loss": 2.9062584613931586,
                        "val_acc": 0.7242456896551726,
                        "val_ce_original": 0.7470276313026746,
                        "val_ce_sample_weighted": 0.7634557422378967
                      },
                      "91-100": {
                        "gradient_l2": 18.18513774871826,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7315217391304347,
                        "train_loss": 2.863900839049241,
                        "val_acc": 0.7246767241379309,
                        "val_ce_original": 0.744653741021951,
                        "val_ce_sample_weighted": 0.760607045118151
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.090627670288086,
                      "learning_rate": 0.001,
                      "train_acc": 0.7233695652173913,
                      "train_loss": 2.9041574001312256,
                      "val_acc": 0.7392241379310345,
                      "val_ce_original": 0.7377747535705567,
                      "val_ce_sample_weighted": 0.7533449592261479
                    },
                    "selected_epoch": 82,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed2-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.30323009490967,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5321467391304348,
                        "train_loss": 4.409280582132011,
                        "val_acc": 0.5647629310344827,
                        "val_ce_original": 1.0778672059377035,
                        "val_ce_sample_weighted": 1.078255464701817
                      },
                      "11-20": {
                        "gradient_l2": 19.182613945007326,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6365760869565218,
                        "train_loss": 3.6659661169709827,
                        "val_acc": 0.6558189655172414,
                        "val_ce_original": 0.9023145759105683,
                        "val_ce_sample_weighted": 0.9040722705166916
                      },
                      "21-30": {
                        "gradient_l2": 19.753619384765624,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6624184782608695,
                        "train_loss": 3.439162410127706,
                        "val_acc": 0.6721982758620689,
                        "val_ce_original": 0.8613450046380361,
                        "val_ce_sample_weighted": 0.8629236375463419
                      },
                      "81-90": {
                        "gradient_l2": 19.633738803863526,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7214130434782609,
                        "train_loss": 2.914428708060034,
                        "val_acc": 0.7188577586206896,
                        "val_ce_original": 0.7722433296839396,
                        "val_ce_sample_weighted": 0.7739086533414906
                      },
                      "91-100": {
                        "gradient_l2": 16.5901762008667,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7314402173913044,
                        "train_loss": 2.848024229345651,
                        "val_acc": 0.726508620689655,
                        "val_ce_original": 0.7656980673472086,
                        "val_ce_sample_weighted": 0.7678042707772091
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.55824851989746,
                      "learning_rate": 0.001,
                      "train_acc": 0.7290760869565217,
                      "train_loss": 2.842226636820826,
                      "val_acc": 0.7392241379310345,
                      "val_ce_original": 0.7589245438575745,
                      "val_ce_sample_weighted": 0.7600364746718571
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed1-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.439376258850096,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5249728260869565,
                        "train_loss": 4.427569498275888,
                        "val_acc": 0.5767241379310344,
                        "val_ce_original": 1.0530438252290089,
                        "val_ce_sample_weighted": 1.0560945677346196
                      },
                      "11-20": {
                        "gradient_l2": 25.55195560455322,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6322282608695653,
                        "train_loss": 3.6900321241082823,
                        "val_acc": 0.6700431034482759,
                        "val_ce_original": 0.8666064474980036,
                        "val_ce_sample_weighted": 0.873569039229689
                      },
                      "21-30": {
                        "gradient_l2": 20.401797580718995,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6659510869565216,
                        "train_loss": 3.432703505713364,
                        "val_acc": 0.6959051724137931,
                        "val_ce_original": 0.8071492077906928,
                        "val_ce_sample_weighted": 0.8150024735722049
                      },
                      "81-90": {
                        "gradient_l2": 18.773624897003174,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7234782608695653,
                        "train_loss": 2.8790716306916595,
                        "val_acc": 0.7350215517241379,
                        "val_ce_original": 0.7248042835791905,
                        "val_ce_sample_weighted": 0.7314316371391559
                      },
                      "91-100": {
                        "gradient_l2": 19.62686929702759,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.730625,
                        "train_loss": 2.840593427419663,
                        "val_acc": 0.7294181034482758,
                        "val_ce_original": 0.7241454335053762,
                        "val_ce_sample_weighted": 0.7301105588674546
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.173696517944336,
                      "learning_rate": 0.001,
                      "train_acc": 0.7263586956521739,
                      "train_loss": 2.847916442772438,
                      "val_acc": 0.75,
                      "val_ce_original": 0.7043655753135681,
                      "val_ce_sample_weighted": 0.7107016649739496
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed1-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.159073638916016,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5458695652173914,
                        "train_loss": 4.31477063400992,
                        "val_acc": 0.6103448275862069,
                        "val_ce_original": 1.0138624656200408,
                        "val_ce_sample_weighted": 1.0143848369861472
                      },
                      "11-20": {
                        "gradient_l2": 24.02959852218628,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6575815217391303,
                        "train_loss": 3.526820166357633,
                        "val_acc": 0.7054956896551724,
                        "val_ce_original": 0.8173211852709452,
                        "val_ce_sample_weighted": 0.8197144444646508
                      },
                      "21-30": {
                        "gradient_l2": 22.147341918945312,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6912771739130434,
                        "train_loss": 3.242769425490807,
                        "val_acc": 0.7308189655172413,
                        "val_ce_original": 0.7495982760190963,
                        "val_ce_sample_weighted": 0.754525808219252
                      },
                      "81-90": {
                        "gradient_l2": 19.086048126220703,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7496195652173914,
                        "train_loss": 2.688805748059832,
                        "val_acc": 0.7723060344827586,
                        "val_ce_original": 0.6518859416246415,
                        "val_ce_sample_weighted": 0.65534176949797
                      },
                      "91-100": {
                        "gradient_l2": 20.65990924835205,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7531521739130435,
                        "train_loss": 2.6506369627755264,
                        "val_acc": 0.7681034482758621,
                        "val_ce_original": 0.6478971600532533,
                        "val_ce_sample_weighted": 0.6506776717202417
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.775054931640625,
                      "learning_rate": 0.001,
                      "train_acc": 0.7489130434782608,
                      "train_loss": 2.720526534935524,
                      "val_acc": 0.78125,
                      "val_ce_original": 0.6432300746440888,
                      "val_ce_sample_weighted": 0.6479204379279038
                    },
                    "selected_epoch": 83,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed1-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.14744939804077,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5210869565217392,
                        "train_loss": 4.461454731431501,
                        "val_acc": 0.5681034482758622,
                        "val_ce_original": 1.0692806911468506,
                        "val_ce_sample_weighted": 1.0715234614651779
                      },
                      "11-20": {
                        "gradient_l2": 18.45737934112549,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.622961956521739,
                        "train_loss": 3.741508731759828,
                        "val_acc": 0.6544181034482759,
                        "val_ce_original": 0.8990409678220749,
                        "val_ce_sample_weighted": 0.9037141736211446
                      },
                      "21-30": {
                        "gradient_l2": 22.650311088562013,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6551902173913042,
                        "train_loss": 3.50227412026504,
                        "val_acc": 0.6807112068965516,
                        "val_ce_original": 0.8456953040758769,
                        "val_ce_sample_weighted": 0.8521154596887784
                      },
                      "81-90": {
                        "gradient_l2": 19.181182956695558,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7133967391304349,
                        "train_loss": 2.9684610009193415,
                        "val_acc": 0.7164870689655173,
                        "val_ce_original": 0.7652144875129065,
                        "val_ce_sample_weighted": 0.7712198897682387
                      },
                      "91-100": {
                        "gradient_l2": 21.31940975189209,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7214402173913044,
                        "train_loss": 2.922629631387776,
                        "val_acc": 0.7128232758620688,
                        "val_ce_original": 0.7619070253769556,
                        "val_ce_sample_weighted": 0.7674656584345062
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.53342628479004,
                      "learning_rate": 0.001,
                      "train_acc": 0.7176630434782608,
                      "train_loss": 2.9381472899996,
                      "val_acc": 0.728448275862069,
                      "val_ce_original": 0.756331185499827,
                      "val_ce_sample_weighted": 0.7625689917597277
                    },
                    "selected_epoch": 91,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed1-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.719087505340577,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.54125,
                        "train_loss": 4.350972641336507,
                        "val_acc": 0.5985991379310345,
                        "val_ce_original": 1.0273075195153554,
                        "val_ce_sample_weighted": 1.0304104093847601
                      },
                      "11-20": {
                        "gradient_l2": 20.49235372543335,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6491847826086956,
                        "train_loss": 3.5736994842003127,
                        "val_acc": 0.6928879310344829,
                        "val_ce_original": 0.837590559522311,
                        "val_ce_sample_weighted": 0.8429467624631422
                      },
                      "21-30": {
                        "gradient_l2": 21.76847267150879,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6846739130434782,
                        "train_loss": 3.3058378400473756,
                        "val_acc": 0.7136853448275862,
                        "val_ce_original": 0.776578592658043,
                        "val_ce_sample_weighted": 0.7836814710806157
                      },
                      "81-90": {
                        "gradient_l2": 19.225565052032472,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7389130434782609,
                        "train_loss": 2.78678642018088,
                        "val_acc": 0.7511853448275863,
                        "val_ce_original": 0.6880056276917459,
                        "val_ce_sample_weighted": 0.6921044506903352
                      },
                      "91-100": {
                        "gradient_l2": 20.63782548904419,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7440489130434782,
                        "train_loss": 2.744543379956278,
                        "val_acc": 0.7497844827586208,
                        "val_ce_original": 0.6792749333381652,
                        "val_ce_sample_weighted": 0.6834342460180151
                      }
                    },
                    "selected": {
                      "gradient_l2": 22.283218383789062,
                      "learning_rate": 0.001,
                      "train_acc": 0.7453804347826087,
                      "train_loss": 2.7866943499137617,
                      "val_acc": 0.7672413793103449,
                      "val_ce_original": 0.6804768681526184,
                      "val_ce_sample_weighted": 0.6845609401834423
                    },
                    "selected_epoch": 88,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed1-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 14.55279016494751,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5307065217391304,
                        "train_loss": 4.384025557287808,
                        "val_acc": 0.590625,
                        "val_ce_original": 1.0372079249223072,
                        "val_ce_sample_weighted": 1.0405245515806922
                      },
                      "11-20": {
                        "gradient_l2": 18.60584440231323,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6424456521739131,
                        "train_loss": 3.6165749307336483,
                        "val_acc": 0.7024784482758621,
                        "val_ce_original": 0.841129046479861,
                        "val_ce_sample_weighted": 0.8461544719235651
                      },
                      "21-30": {
                        "gradient_l2": 19.171112537384033,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6794565217391304,
                        "train_loss": 3.3387397560580028,
                        "val_acc": 0.7223060344827587,
                        "val_ce_original": 0.7775060387452444,
                        "val_ce_sample_weighted": 0.7836943657233798
                      },
                      "81-90": {
                        "gradient_l2": 21.209322452545166,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7351358695652175,
                        "train_loss": 2.7734178771232734,
                        "val_acc": 0.7573275862068964,
                        "val_ce_original": 0.6798766850431759,
                        "val_ce_sample_weighted": 0.6837597345483715
                      },
                      "91-100": {
                        "gradient_l2": 18.373446559906007,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7408152173913044,
                        "train_loss": 2.734011630148723,
                        "val_acc": 0.7604525862068966,
                        "val_ce_original": 0.6742035062114399,
                        "val_ce_sample_weighted": 0.6775665590475345
                      }
                    },
                    "selected": {
                      "gradient_l2": 28.456745147705078,
                      "learning_rate": 0.001,
                      "train_acc": 0.748641304347826,
                      "train_loss": 2.766202137388032,
                      "val_acc": 0.7726293103448276,
                      "val_ce_original": 0.6695195853710174,
                      "val_ce_sample_weighted": 0.674119770526886
                    },
                    "selected_epoch": 88,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed1-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.769015216827393,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5389130434782607,
                        "train_loss": 4.313352886150623,
                        "val_acc": 0.6036637931034482,
                        "val_ce_original": 1.0138533663749696,
                        "val_ce_sample_weighted": 1.0169202426384234
                      },
                      "11-20": {
                        "gradient_l2": 20.58451728820801,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6560597826086957,
                        "train_loss": 3.4908451409175476,
                        "val_acc": 0.7049568965517241,
                        "val_ce_original": 0.8078863946596782,
                        "val_ce_sample_weighted": 0.8127672008399307
                      },
                      "21-30": {
                        "gradient_l2": 22.59047374725342,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6916304347826087,
                        "train_loss": 3.1927724550510277,
                        "val_acc": 0.7303879310344827,
                        "val_ce_original": 0.7357649995883306,
                        "val_ce_sample_weighted": 0.7422708596648842
                      },
                      "81-90": {
                        "gradient_l2": 21.972203063964844,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7527173913043479,
                        "train_loss": 2.6500074394818007,
                        "val_acc": 0.7671336206896552,
                        "val_ce_original": 0.6374070479472478,
                        "val_ce_sample_weighted": 0.6407332696791352
                      },
                      "91-100": {
                        "gradient_l2": 19.31361722946167,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7518749999999998,
                        "train_loss": 2.6084948913804418,
                        "val_acc": 0.7673491379310345,
                        "val_ce_original": 0.633643673757712,
                        "val_ce_sample_weighted": 0.636707145900562
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.736552238464355,
                      "learning_rate": 0.001,
                      "train_acc": 0.7464673913043478,
                      "train_loss": 2.6238911480739198,
                      "val_acc": 0.7855603448275862,
                      "val_ce_original": 0.6153907010952632,
                      "val_ce_sample_weighted": 0.6182757749639708
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed1-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.95760498046875,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.527961956521739,
                        "train_loss": 4.408481758216332,
                        "val_acc": 0.5834051724137931,
                        "val_ce_original": 1.0457046572367352,
                        "val_ce_sample_weighted": 1.0503868137967998
                      },
                      "11-20": {
                        "gradient_l2": 20.185167407989503,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6392663043478262,
                        "train_loss": 3.666379938454464,
                        "val_acc": 0.6775862068965517,
                        "val_ce_original": 0.8582510322332382,
                        "val_ce_sample_weighted": 0.865230537077476
                      },
                      "21-30": {
                        "gradient_l2": 19.57104320526123,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6683695652173914,
                        "train_loss": 3.407388902121576,
                        "val_acc": 0.6964439655172413,
                        "val_ce_original": 0.8084955670436222,
                        "val_ce_sample_weighted": 0.8158022681186938
                      },
                      "81-90": {
                        "gradient_l2": 20.73658905029297,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7212771739130435,
                        "train_loss": 2.8978846157419267,
                        "val_acc": 0.7357758620689655,
                        "val_ce_original": 0.7301522341370583,
                        "val_ce_sample_weighted": 0.7362816716062611
                      },
                      "91-100": {
                        "gradient_l2": 19.305145168304442,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.728179347826087,
                        "train_loss": 2.8570926238750585,
                        "val_acc": 0.7336206896551725,
                        "val_ce_original": 0.7257135289907455,
                        "val_ce_sample_weighted": 0.732166967412521
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.679445266723633,
                      "learning_rate": 0.001,
                      "train_acc": 0.7168478260869565,
                      "train_loss": 2.884161316115281,
                      "val_acc": 0.7510775862068966,
                      "val_ce_original": 0.7175977925459543,
                      "val_ce_sample_weighted": 0.7237756334502121
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed1-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.345886039733887,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5198097826086957,
                        "train_loss": 4.464644398771482,
                        "val_acc": 0.5686422413793104,
                        "val_ce_original": 1.0735561406612395,
                        "val_ce_sample_weighted": 1.0760823144994933
                      },
                      "11-20": {
                        "gradient_l2": 21.23694725036621,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6301086956521739,
                        "train_loss": 3.7450907287926505,
                        "val_acc": 0.6586206896551723,
                        "val_ce_original": 0.904764565229416,
                        "val_ce_sample_weighted": 0.9107719943441193
                      },
                      "21-30": {
                        "gradient_l2": 18.55222330093384,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6602173913043478,
                        "train_loss": 3.4873306134651445,
                        "val_acc": 0.6866379310344828,
                        "val_ce_original": 0.847988652586937,
                        "val_ce_sample_weighted": 0.8546353035959704
                      },
                      "81-90": {
                        "gradient_l2": 20.589208126068115,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7212500000000001,
                        "train_loss": 2.921636798464019,
                        "val_acc": 0.7297413793103449,
                        "val_ce_original": 0.7465382232268651,
                        "val_ce_sample_weighted": 0.7534161358044065
                      },
                      "91-100": {
                        "gradient_l2": 18.33663625717163,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7270652173913044,
                        "train_loss": 2.877617415271957,
                        "val_acc": 0.7287715517241379,
                        "val_ce_original": 0.7484045944611232,
                        "val_ce_sample_weighted": 0.7554808281618973
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.188592910766602,
                      "learning_rate": 0.001,
                      "train_acc": 0.7336956521739131,
                      "train_loss": 2.9385269387014983,
                      "val_acc": 0.75,
                      "val_ce_original": 0.7309015810489654,
                      "val_ce_sample_weighted": 0.7393647411773945
                    },
                    "selected_epoch": 82,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed1-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 19.849675273895265,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5328532608695651,
                        "train_loss": 4.392775412263542,
                        "val_acc": 0.5807112068965518,
                        "val_ce_original": 1.0425896430015564,
                        "val_ce_sample_weighted": 1.0494809588481642
                      },
                      "11-20": {
                        "gradient_l2": 21.43490629196167,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6327173913043478,
                        "train_loss": 3.6668216947851513,
                        "val_acc": 0.6598060344827587,
                        "val_ce_original": 0.8828535590569178,
                        "val_ce_sample_weighted": 0.8910132603398685
                      },
                      "21-30": {
                        "gradient_l2": 20.265134716033934,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6620923913043479,
                        "train_loss": 3.4392996635930286,
                        "val_acc": 0.680926724137931,
                        "val_ce_original": 0.8386457008123397,
                        "val_ce_sample_weighted": 0.8474999257202807
                      },
                      "81-90": {
                        "gradient_l2": 19.417534732818602,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7217119565217391,
                        "train_loss": 2.903339083852439,
                        "val_acc": 0.7283405172413793,
                        "val_ce_original": 0.7435875006516774,
                        "val_ce_sample_weighted": 0.7532261203075278
                      },
                      "91-100": {
                        "gradient_l2": 18.753716659545898,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7259510869565218,
                        "train_loss": 2.863903521463789,
                        "val_acc": 0.7223060344827587,
                        "val_ce_original": 0.7503902371724447,
                        "val_ce_sample_weighted": 0.7603220167858847
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.007883071899414,
                      "learning_rate": 0.001,
                      "train_acc": 0.7252717391304347,
                      "train_loss": 2.831584638562696,
                      "val_acc": 0.7381465517241379,
                      "val_ce_original": 0.734891410668691,
                      "val_ce_sample_weighted": 0.7446815402343355
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed2-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.820856094360352,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5349999999999999,
                        "train_loss": 4.380694834939364,
                        "val_acc": 0.5587284482758621,
                        "val_ce_original": 1.0718776873747509,
                        "val_ce_sample_weighted": 1.0818213179193694
                      },
                      "11-20": {
                        "gradient_l2": 20.02545099258423,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6409239130434783,
                        "train_loss": 3.6371237952133706,
                        "val_acc": 0.6511853448275862,
                        "val_ce_original": 0.8871850446859997,
                        "val_ce_sample_weighted": 0.9016661648092599
                      },
                      "21-30": {
                        "gradient_l2": 19.186606788635252,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6701358695652174,
                        "train_loss": 3.3933675091842126,
                        "val_acc": 0.6772629310344828,
                        "val_ce_original": 0.8345030520359675,
                        "val_ce_sample_weighted": 0.8505363280403202
                      },
                      "81-90": {
                        "gradient_l2": 17.650343322753905,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7277717391304348,
                        "train_loss": 2.847998202874743,
                        "val_acc": 0.727155172413793,
                        "val_ce_original": 0.7440817944208781,
                        "val_ce_sample_weighted": 0.7603061146777252
                      },
                      "91-100": {
                        "gradient_l2": 20.718564414978026,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7341847826086957,
                        "train_loss": 2.829768762711821,
                        "val_acc": 0.7279094827586207,
                        "val_ce_original": 0.7428748133778573,
                        "val_ce_sample_weighted": 0.7582493168012849
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.877187728881836,
                      "learning_rate": 0.001,
                      "train_acc": 0.7388586956521739,
                      "train_loss": 2.786955311380584,
                      "val_acc": 0.7478448275862069,
                      "val_ce_original": 0.7119480033715566,
                      "val_ce_sample_weighted": 0.7263710848216353
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed2-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.200901794433594,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5524184782608695,
                        "train_loss": 4.253611845805727,
                        "val_acc": 0.5857758620689656,
                        "val_ce_original": 1.0305929946899415,
                        "val_ce_sample_weighted": 1.0396954382288046
                      },
                      "11-20": {
                        "gradient_l2": 21.101835346221925,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6670108695652175,
                        "train_loss": 3.434499933390782,
                        "val_acc": 0.6856681034482758,
                        "val_ce_original": 0.8304208616415659,
                        "val_ce_sample_weighted": 0.8429033511671526
                      },
                      "21-30": {
                        "gradient_l2": 19.113105487823486,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6967391304347827,
                        "train_loss": 3.185833161452721,
                        "val_acc": 0.7067887931034483,
                        "val_ce_original": 0.7836968499422075,
                        "val_ce_sample_weighted": 0.797415171512242
                      },
                      "81-90": {
                        "gradient_l2": 18.284142398834227,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7537499999999999,
                        "train_loss": 2.6187658003691974,
                        "val_acc": 0.7447198275862068,
                        "val_ce_original": 0.6886258629957835,
                        "val_ce_sample_weighted": 0.7038928962987044
                      },
                      "91-100": {
                        "gradient_l2": 20.079626655578615,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.758125,
                        "train_loss": 2.606999714004582,
                        "val_acc": 0.7504310344827587,
                        "val_ce_original": 0.6891270146767299,
                        "val_ce_sample_weighted": 0.7038086099871274
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.19379234313965,
                      "learning_rate": 0.001,
                      "train_acc": 0.7470108695652173,
                      "train_loss": 2.720360377739216,
                      "val_acc": 0.7640086206896551,
                      "val_ce_original": 0.6882613897323608,
                      "val_ce_sample_weighted": 0.703019146261544
                    },
                    "selected_epoch": 72,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed2-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.601705265045165,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5210326086956523,
                        "train_loss": 4.454100049775223,
                        "val_acc": 0.5568965517241379,
                        "val_ce_original": 1.0735209862391155,
                        "val_ce_sample_weighted": 1.0839559199481177
                      },
                      "11-20": {
                        "gradient_l2": 20.133098602294922,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6286413043478261,
                        "train_loss": 3.721061640361259,
                        "val_acc": 0.6526939655172412,
                        "val_ce_original": 0.8886139605442682,
                        "val_ce_sample_weighted": 0.9048445359386246
                      },
                      "21-30": {
                        "gradient_l2": 19.020266342163087,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6560869565217391,
                        "train_loss": 3.497030754747062,
                        "val_acc": 0.6739224137931034,
                        "val_ce_original": 0.838381323814392,
                        "val_ce_sample_weighted": 0.8554708108819764
                      },
                      "81-90": {
                        "gradient_l2": 19.433716773986816,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7145380434782609,
                        "train_loss": 2.9590311660848814,
                        "val_acc": 0.7127155172413794,
                        "val_ce_original": 0.747721473276615,
                        "val_ce_sample_weighted": 0.7660388041673036
                      },
                      "91-100": {
                        "gradient_l2": 20.55891342163086,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7182065217391305,
                        "train_loss": 2.9344542293713007,
                        "val_acc": 0.7117456896551724,
                        "val_ce_original": 0.747053502102693,
                        "val_ce_sample_weighted": 0.7642685362491115
                      }
                    },
                    "selected": {
                      "gradient_l2": 21.043941497802734,
                      "learning_rate": 0.001,
                      "train_acc": 0.7125,
                      "train_loss": 2.9941502727311233,
                      "val_acc": 0.7295258620689655,
                      "val_ce_original": 0.748322586218516,
                      "val_ce_sample_weighted": 0.7661095950110205
                    },
                    "selected_epoch": 80,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed2-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.511272144317626,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5493750000000001,
                        "train_loss": 4.29605288998834,
                        "val_acc": 0.590948275862069,
                        "val_ce_original": 1.0275447422266006,
                        "val_ce_sample_weighted": 1.0373991679528665
                      },
                      "11-20": {
                        "gradient_l2": 20.030520153045654,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6594021739130433,
                        "train_loss": 3.5008875809866806,
                        "val_acc": 0.6953663793103447,
                        "val_ce_original": 0.8282470174630483,
                        "val_ce_sample_weighted": 0.8422337564928778
                      },
                      "21-30": {
                        "gradient_l2": 20.22439661026001,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.685054347826087,
                        "train_loss": 3.262612374897661,
                        "val_acc": 0.7150862068965518,
                        "val_ce_original": 0.776398429274559,
                        "val_ce_sample_weighted": 0.7915174481169931
                      },
                      "81-90": {
                        "gradient_l2": 19.661823654174803,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7415217391304347,
                        "train_loss": 2.7509383236539775,
                        "val_acc": 0.7414870689655173,
                        "val_ce_original": 0.6959621751308441,
                        "val_ce_sample_weighted": 0.7136002499481727
                      },
                      "91-100": {
                        "gradient_l2": 20.392051696777344,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7425,
                        "train_loss": 2.744423702461966,
                        "val_acc": 0.7448275862068966,
                        "val_ce_original": 0.6983005746205648,
                        "val_ce_sample_weighted": 0.7154224332036643
                      }
                    },
                    "selected": {
                      "gradient_l2": 22.186731338500977,
                      "learning_rate": 0.001,
                      "train_acc": 0.7459239130434783,
                      "train_loss": 2.734180645696048,
                      "val_acc": 0.7586206896551724,
                      "val_ce_original": 0.6895075966914495,
                      "val_ce_sample_weighted": 0.706329907322752
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed2-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.4493896484375,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5366304347826086,
                        "train_loss": 4.350966714579483,
                        "val_acc": 0.572198275862069,
                        "val_ce_original": 1.0438157204786938,
                        "val_ce_sample_weighted": 1.05312339375759
                      },
                      "11-20": {
                        "gradient_l2": 19.678058528900145,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6505434782608697,
                        "train_loss": 3.568623621710416,
                        "val_acc": 0.6764008620689654,
                        "val_ce_original": 0.8501225874821345,
                        "val_ce_sample_weighted": 0.8640562658679898
                      },
                      "21-30": {
                        "gradient_l2": 19.82275447845459,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.679891304347826,
                        "train_loss": 3.3016261219978333,
                        "val_acc": 0.7011853448275862,
                        "val_ce_original": 0.7908960320552191,
                        "val_ce_sample_weighted": 0.8055827703969232
                      },
                      "81-90": {
                        "gradient_l2": 20.269171047210694,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7446467391304348,
                        "train_loss": 2.706024113400229,
                        "val_acc": 0.7483836206896552,
                        "val_ce_original": 0.6922408784429233,
                        "val_ce_sample_weighted": 0.7079539243003418
                      },
                      "91-100": {
                        "gradient_l2": 20.528099822998048,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7472010869565218,
                        "train_loss": 2.6815588531822994,
                        "val_acc": 0.7432112068965517,
                        "val_ce_original": 0.6956687126557032,
                        "val_ce_sample_weighted": 0.711192330820807
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.995508193969727,
                      "learning_rate": 0.001,
                      "train_acc": 0.7429347826086956,
                      "train_loss": 2.6961747654553117,
                      "val_acc": 0.759698275862069,
                      "val_ce_original": 0.6742011080185573,
                      "val_ce_sample_weighted": 0.689174043207333
                    },
                    "selected_epoch": 84,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed2-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.900613403320312,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.550163043478261,
                        "train_loss": 4.253414391649181,
                        "val_acc": 0.5812499999999999,
                        "val_ce_original": 1.0249303555488587,
                        "val_ce_sample_weighted": 1.0352141337148075
                      },
                      "11-20": {
                        "gradient_l2": 19.437259483337403,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6616032608695651,
                        "train_loss": 3.4319881776283525,
                        "val_acc": 0.6830818965517241,
                        "val_ce_original": 0.8208856447537739,
                        "val_ce_sample_weighted": 0.8348366091991293
                      },
                      "21-30": {
                        "gradient_l2": 19.21423978805542,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.688288043478261,
                        "train_loss": 3.1782714523118116,
                        "val_acc": 0.704956896551724,
                        "val_ce_original": 0.7705318049589793,
                        "val_ce_sample_weighted": 0.7855626696142657
                      },
                      "81-90": {
                        "gradient_l2": 21.682721614837646,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7526358695652174,
                        "train_loss": 2.6097836482113808,
                        "val_acc": 0.7495689655172414,
                        "val_ce_original": 0.6536177226901054,
                        "val_ce_sample_weighted": 0.6679034923171174
                      },
                      "91-100": {
                        "gradient_l2": 21.4417724609375,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7580434782608696,
                        "train_loss": 2.5795794838461386,
                        "val_acc": 0.7511853448275863,
                        "val_ce_original": 0.6541599836945534,
                        "val_ce_sample_weighted": 0.6682240714800768
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.95574951171875,
                      "learning_rate": 0.001,
                      "train_acc": 0.7600543478260869,
                      "train_loss": 2.6244184004849402,
                      "val_acc": 0.7672413793103449,
                      "val_ce_original": 0.6493646333614985,
                      "val_ce_sample_weighted": 0.6633843425019034
                    },
                    "selected_epoch": 86,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed2-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.351984786987305,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5331521739130435,
                        "train_loss": 4.397987515761935,
                        "val_acc": 0.5688577586206897,
                        "val_ce_original": 1.0578111052513122,
                        "val_ce_sample_weighted": 1.067878896614601
                      },
                      "11-20": {
                        "gradient_l2": 18.24846019744873,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6392663043478259,
                        "train_loss": 3.6422404926398713,
                        "val_acc": 0.6598060344827587,
                        "val_ce_original": 0.8803320211172103,
                        "val_ce_sample_weighted": 0.8940807865611438
                      },
                      "21-30": {
                        "gradient_l2": 19.592990493774415,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6674728260869565,
                        "train_loss": 3.3923597533127356,
                        "val_acc": 0.6813577586206897,
                        "val_ce_original": 0.8271322063604989,
                        "val_ce_sample_weighted": 0.8425002887331206
                      },
                      "81-90": {
                        "gradient_l2": 20.701430988311767,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7302445652173913,
                        "train_loss": 2.84065191046945,
                        "val_acc": 0.7227370689655171,
                        "val_ce_original": 0.7459138072530428,
                        "val_ce_sample_weighted": 0.7623237216780925
                      },
                      "91-100": {
                        "gradient_l2": 19.64324712753296,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.733125,
                        "train_loss": 2.8138532778312415,
                        "val_acc": 0.7232758620689654,
                        "val_ce_original": 0.7420102617144585,
                        "val_ce_sample_weighted": 0.7574151214340638
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.424474716186523,
                      "learning_rate": 0.001,
                      "train_acc": 0.7241847826086957,
                      "train_loss": 2.852720359276081,
                      "val_acc": 0.7370689655172413,
                      "val_ce_original": 0.7461081167062124,
                      "val_ce_sample_weighted": 0.7611851661369718
                    },
                    "selected_epoch": 88,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed2-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.432743644714357,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5234510869565219,
                        "train_loss": 4.440847845324154,
                        "val_acc": 0.5578663793103449,
                        "val_ce_original": 1.070325272480647,
                        "val_ce_sample_weighted": 1.079220516928311
                      },
                      "11-20": {
                        "gradient_l2": 20.884516525268555,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6355163043478262,
                        "train_loss": 3.6992309697743115,
                        "val_acc": 0.6589439655172413,
                        "val_ce_original": 0.8925718762477238,
                        "val_ce_sample_weighted": 0.9052730750420999
                      },
                      "21-30": {
                        "gradient_l2": 19.50145330429077,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6612228260869565,
                        "train_loss": 3.4504392870541274,
                        "val_acc": 0.6732758620689656,
                        "val_ce_original": 0.8485427858432134,
                        "val_ce_sample_weighted": 0.8625670368301457
                      },
                      "81-90": {
                        "gradient_l2": 20.728583812713623,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7266304347826087,
                        "train_loss": 2.8901077056753226,
                        "val_acc": 0.7257543103448275,
                        "val_ce_original": 0.744260799686114,
                        "val_ce_sample_weighted": 0.7602845513615115
                      },
                      "91-100": {
                        "gradient_l2": 18.53348617553711,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7325543478260871,
                        "train_loss": 2.8500059312787553,
                        "val_acc": 0.7258620689655173,
                        "val_ce_original": 0.7431460259358088,
                        "val_ce_sample_weighted": 0.7587763417383722
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.117713928222656,
                      "learning_rate": 0.001,
                      "train_acc": 0.7358695652173913,
                      "train_loss": 2.843912696016246,
                      "val_acc": 0.7381465517241379,
                      "val_ce_original": 0.742453952630361,
                      "val_ce_sample_weighted": 0.7585287320202795
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed2-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.654541015625,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5313858695652173,
                        "train_loss": 4.405964368376238,
                        "val_acc": 0.5685344827586207,
                        "val_ce_original": 1.0772041161855062,
                        "val_ce_sample_weighted": 1.0774843976415438
                      },
                      "11-20": {
                        "gradient_l2": 18.57734613418579,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.639375,
                        "train_loss": 3.6427506685256956,
                        "val_acc": 0.6549568965517242,
                        "val_ce_original": 0.8986872295538584,
                        "val_ce_sample_weighted": 0.9009231281691583
                      },
                      "21-30": {
                        "gradient_l2": 19.333753871917725,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6681250000000001,
                        "train_loss": 3.398875239799762,
                        "val_acc": 0.6776939655172414,
                        "val_ce_original": 0.8509055264790852,
                        "val_ce_sample_weighted": 0.8530308460367136
                      },
                      "81-90": {
                        "gradient_l2": 21.122542476654054,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7231521739130435,
                        "train_loss": 2.8814274142528404,
                        "val_acc": 0.7247844827586207,
                        "val_ce_original": 0.7668698694308599,
                        "val_ce_sample_weighted": 0.7686889611441513
                      },
                      "91-100": {
                        "gradient_l2": 17.500525569915773,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.730570652173913,
                        "train_loss": 2.8223786064263043,
                        "val_acc": 0.728125,
                        "val_ce_original": 0.7592862464984258,
                        "val_ce_sample_weighted": 0.760693482283888
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.658687591552734,
                      "learning_rate": 0.001,
                      "train_acc": 0.7317934782608696,
                      "train_loss": 2.819379584542636,
                      "val_acc": 0.7370689655172413,
                      "val_ce_original": 0.7533391098181407,
                      "val_ce_sample_weighted": 0.754469238478562
                    },
                    "selected_epoch": 100,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed1-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.304441499710084,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4883695652173913,
                        "train_loss": 4.767362034320832,
                        "val_acc": 0.5573275862068965,
                        "val_ce_original": 1.1067917410532633,
                        "val_ce_sample_weighted": 1.1106511849781562
                      },
                      "11-20": {
                        "gradient_l2": 13.804491996765137,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5952989130434782,
                        "train_loss": 4.102505610318019,
                        "val_acc": 0.6496767241379311,
                        "val_ce_original": 0.9198217060168584,
                        "val_ce_sample_weighted": 0.9257428732411613
                      },
                      "21-30": {
                        "gradient_l2": 14.036188697814941,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6278804347826087,
                        "train_loss": 3.8441152227335964,
                        "val_acc": 0.6771551724137931,
                        "val_ce_original": 0.8494928669929503,
                        "val_ce_sample_weighted": 0.856350818379172
                      },
                      "81-90": {
                        "gradient_l2": 14.393084526062012,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.688070652173913,
                        "train_loss": 3.3701739759280764,
                        "val_acc": 0.7269396551724138,
                        "val_ce_original": 0.7472098900874455,
                        "val_ce_sample_weighted": 0.7521220344921639
                      },
                      "91-100": {
                        "gradient_l2": 14.179559898376464,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6938315217391304,
                        "train_loss": 3.3345292140697618,
                        "val_acc": 0.7353448275862069,
                        "val_ce_original": 0.7386525199810665,
                        "val_ce_sample_weighted": 0.7428005074632578
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.279144287109375,
                      "learning_rate": 0.001,
                      "train_acc": 0.689945652173913,
                      "train_loss": 3.3104627995655456,
                      "val_acc": 0.7510775862068966,
                      "val_ce_original": 0.7258827308813731,
                      "val_ce_sample_weighted": 0.7309328687602076
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed1-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.538419771194459,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.509483695652174,
                        "train_loss": 4.628739974416535,
                        "val_acc": 0.5900862068965516,
                        "val_ce_original": 1.072511795759201,
                        "val_ce_sample_weighted": 1.0759636297308164
                      },
                      "11-20": {
                        "gradient_l2": 16.13209295272827,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6200271739130435,
                        "train_loss": 3.9442400808992053,
                        "val_acc": 0.6873922413793102,
                        "val_ce_original": 0.8782241704066595,
                        "val_ce_sample_weighted": 0.8814100621075467
                      },
                      "21-30": {
                        "gradient_l2": 14.269695568084718,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6569021739130434,
                        "train_loss": 3.675081019565977,
                        "val_acc": 0.7149784482758621,
                        "val_ce_original": 0.8033485599358878,
                        "val_ce_sample_weighted": 0.8075027513092963
                      },
                      "81-90": {
                        "gradient_l2": 15.43308048248291,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.723233695652174,
                        "train_loss": 3.1344430590498034,
                        "val_acc": 0.7698275862068966,
                        "val_ce_original": 0.6902137321233749,
                        "val_ce_sample_weighted": 0.6914951441616848
                      },
                      "91-100": {
                        "gradient_l2": 17.316542148590088,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7307336956521739,
                        "train_loss": 3.092529640526607,
                        "val_acc": 0.7745689655172414,
                        "val_ce_original": 0.6787682427962622,
                        "val_ce_sample_weighted": 0.6792996665527081
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.096397399902344,
                      "learning_rate": 0.001,
                      "train_acc": 0.7228260869565217,
                      "train_loss": 3.1822744854565324,
                      "val_acc": 0.7866379310344828,
                      "val_ce_original": 0.6710770845413208,
                      "val_ce_sample_weighted": 0.6729429631397642
                    },
                    "selected_epoch": 76,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed1-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.70903401374817,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.47874999999999995,
                        "train_loss": 4.79988442906018,
                        "val_acc": 0.5465517241379312,
                        "val_ce_original": 1.1223768345514933,
                        "val_ce_sample_weighted": 1.1266772810755104
                      },
                      "11-20": {
                        "gradient_l2": 12.164794731140137,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5803532608695652,
                        "train_loss": 4.188983457663964,
                        "val_acc": 0.6405172413793102,
                        "val_ce_original": 0.9509692440430323,
                        "val_ce_sample_weighted": 0.9566135104360252
                      },
                      "21-30": {
                        "gradient_l2": 12.893706130981446,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6123369565217391,
                        "train_loss": 3.950037146847823,
                        "val_acc": 0.6673491379310345,
                        "val_ce_original": 0.8843097658952077,
                        "val_ce_sample_weighted": 0.8910905558487464
                      },
                      "81-90": {
                        "gradient_l2": 15.341094207763671,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6810326086956522,
                        "train_loss": 3.4380691035040494,
                        "val_acc": 0.7279094827586207,
                        "val_ce_original": 0.763098248243332,
                        "val_ce_sample_weighted": 0.768568637864343
                      },
                      "91-100": {
                        "gradient_l2": 15.716556644439697,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.681983695652174,
                        "train_loss": 3.406714334570128,
                        "val_acc": 0.7309267241379309,
                        "val_ce_original": 0.7577698391675949,
                        "val_ce_sample_weighted": 0.7632581647100121
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.562305450439453,
                      "learning_rate": 0.001,
                      "train_acc": 0.6725543478260869,
                      "train_loss": 3.486497163772583,
                      "val_acc": 0.7435344827586207,
                      "val_ce_original": 0.7557483692963918,
                      "val_ce_sample_weighted": 0.7631499006830412
                    },
                    "selected_epoch": 78,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed1-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.743820285797119,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4996195652173913,
                        "train_loss": 4.679010885337303,
                        "val_acc": 0.5646551724137931,
                        "val_ce_original": 1.0912147057056427,
                        "val_ce_sample_weighted": 1.0949489971687054
                      },
                      "11-20": {
                        "gradient_l2": 14.014958667755128,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6145108695652174,
                        "train_loss": 3.981483797780398,
                        "val_acc": 0.6765086206896551,
                        "val_ce_original": 0.8874589278300602,
                        "val_ce_sample_weighted": 0.8921923300315594
                      },
                      "21-30": {
                        "gradient_l2": 14.088390350341797,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.649375,
                        "train_loss": 3.719830145095957,
                        "val_acc": 0.7012931034482759,
                        "val_ce_original": 0.815727709333102,
                        "val_ce_sample_weighted": 0.8206734129067126
                      },
                      "81-90": {
                        "gradient_l2": 16.47636823654175,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.705461956521739,
                        "train_loss": 3.227234347113247,
                        "val_acc": 0.7493534482758621,
                        "val_ce_original": 0.7082426579793294,
                        "val_ce_sample_weighted": 0.7100930479066127
                      },
                      "91-100": {
                        "gradient_l2": 16.748563385009767,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7107065217391304,
                        "train_loss": 3.1883358375779514,
                        "val_acc": 0.7558189655172414,
                        "val_ce_original": 0.6997852971156439,
                        "val_ce_sample_weighted": 0.7015269854973102
                      }
                    },
                    "selected": {
                      "gradient_l2": 26.578922271728516,
                      "learning_rate": 0.001,
                      "train_acc": 0.7146739130434783,
                      "train_loss": 3.174340737277064,
                      "val_acc": 0.7650862068965517,
                      "val_ce_original": 0.7035662432511648,
                      "val_ce_sample_weighted": 0.7063176714140793
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed1-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.52531566619873,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4982608695652174,
                        "train_loss": 4.641491483819896,
                        "val_acc": 0.5600215517241379,
                        "val_ce_original": 1.0883162498474122,
                        "val_ce_sample_weighted": 1.09096133338994
                      },
                      "11-20": {
                        "gradient_l2": 12.730497264862061,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6082880434782609,
                        "train_loss": 3.9769557015649206,
                        "val_acc": 0.666271551724138,
                        "val_ce_original": 0.898623701930046,
                        "val_ce_sample_weighted": 0.9024385402942526
                      },
                      "21-30": {
                        "gradient_l2": 12.098119735717773,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6444565217391304,
                        "train_loss": 3.7227162011738484,
                        "val_acc": 0.6950431034482758,
                        "val_ce_original": 0.8318583506345749,
           
```
