# State 阅读分段 44

完整脱敏文件：`ai4s/programs/mvcnet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`db2dfa1378078f9dcf39c50493f137fc6647613552c933a5163cde6a3645ff96`。UTF-8 字节范围：[21500000, 22000000) / 31639365。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
  "1-10": {
                        "gradient_l2": 10.436024141311645,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4963858695652174,
                        "train_loss": 4.645158231258393,
                        "val_acc": 0.5475215517241379,
                        "val_ce_original": 1.0868445038795471,
                        "val_ce_sample_weighted": 1.097214285875189
                      },
                      "11-20": {
                        "gradient_l2": 14.13129014968872,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6129619565217391,
                        "train_loss": 3.9322062081304097,
                        "val_acc": 0.6546336206896551,
                        "val_ce_original": 0.887736900448799,
                        "val_ce_sample_weighted": 0.9002692998483262
                      },
                      "21-30": {
                        "gradient_l2": 15.454834747314454,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6483423913043478,
                        "train_loss": 3.6884515314266593,
                        "val_acc": 0.6925646551724138,
                        "val_ce_original": 0.8197171600659688,
                        "val_ce_sample_weighted": 0.8322414942856492
                      },
                      "81-90": {
                        "gradient_l2": 17.531058406829835,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7164130434782608,
                        "train_loss": 3.102234212694497,
                        "val_acc": 0.7440732758620691,
                        "val_ce_original": 0.6967892092466353,
                        "val_ce_sample_weighted": 0.7098671824767672
                      },
                      "91-100": {
                        "gradient_l2": 15.94559154510498,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7187228260869565,
                        "train_loss": 3.0574013685357984,
                        "val_acc": 0.7459051724137931,
                        "val_ce_original": 0.6916780378421148,
                        "val_ce_sample_weighted": 0.7043436945512377
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.608854293823242,
                      "learning_rate": 0.001,
                      "train_acc": 0.7067934782608696,
                      "train_loss": 3.0894149213001647,
                      "val_acc": 0.7575431034482759,
                      "val_ce_original": 0.679036674896876,
                      "val_ce_sample_weighted": 0.6905826494611543
                    },
                    "selected_epoch": 99,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-T-BNCI2014001-seed10-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.12079496383667,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4919836956521739,
                        "train_loss": 4.639940760053436,
                        "val_acc": 0.5432112068965517,
                        "val_ce_original": 1.0924019145965576,
                        "val_ce_sample_weighted": 1.10196021240333
                      },
                      "11-20": {
                        "gradient_l2": 13.223721885681153,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6075000000000002,
                        "train_loss": 3.9279190104583206,
                        "val_acc": 0.6396551724137931,
                        "val_ce_original": 0.9120892212788265,
                        "val_ce_sample_weighted": 0.9235709235585968
                      },
                      "21-30": {
                        "gradient_l2": 15.39590835571289,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6418478260869565,
                        "train_loss": 3.6612546850895056,
                        "val_acc": 0.6809267241379311,
                        "val_ce_original": 0.8330390751361845,
                        "val_ce_sample_weighted": 0.8461687015048389
                      },
                      "81-90": {
                        "gradient_l2": 20.669638442993165,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7174184782608695,
                        "train_loss": 3.0579239101245483,
                        "val_acc": 0.7413793103448276,
                        "val_ce_original": 0.6968338721990586,
                        "val_ce_sample_weighted": 0.7095915585756302
                      },
                      "91-100": {
                        "gradient_l2": 16.828222370147706,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7210869565217392,
                        "train_loss": 3.0057484392462106,
                        "val_acc": 0.7429956896551724,
                        "val_ce_original": 0.689854109287262,
                        "val_ce_sample_weighted": 0.7022699106356194
                      }
                    },
                    "selected": {
                      "gradient_l2": 36.881046295166016,
                      "learning_rate": 0.001,
                      "train_acc": 0.7070652173913043,
                      "train_loss": 3.1101268817638528,
                      "val_acc": 0.7543103448275862,
                      "val_ce_original": 0.6875430246194204,
                      "val_ce_sample_weighted": 0.7020137227814773
                    },
                    "selected_epoch": 85,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-T-BNCI2014001-seed10-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.884398317337036,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.49866847826086946,
                        "train_loss": 4.625007453869129,
                        "val_acc": 0.556573275862069,
                        "val_ce_original": 1.0751516596476238,
                        "val_ce_sample_weighted": 1.0847756030230686
                      },
                      "11-20": {
                        "gradient_l2": 14.450296688079835,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6266576086956521,
                        "train_loss": 3.8292856668603834,
                        "val_acc": 0.6735991379310344,
                        "val_ce_original": 0.849513662258784,
                        "val_ce_sample_weighted": 0.8619887964478854
                      },
                      "21-30": {
                        "gradient_l2": 16.922703361511232,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.661875,
                        "train_loss": 3.5318752058621117,
                        "val_acc": 0.6980603448275863,
                        "val_ce_original": 0.7760521749655406,
                        "val_ce_sample_weighted": 0.7893585630531967
                      },
                      "81-90": {
                        "gradient_l2": 19.99513235092163,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7298913043478261,
                        "train_loss": 2.9270363610366292,
                        "val_acc": 0.75,
                        "val_ce_original": 0.6449826558430989,
                        "val_ce_sample_weighted": 0.6584675702555425
                      },
                      "91-100": {
                        "gradient_l2": 17.226994705200195,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.735,
                        "train_loss": 2.8825114494767683,
                        "val_acc": 0.749353448275862,
                        "val_ce_original": 0.6439576401313146,
                        "val_ce_sample_weighted": 0.657626792377439
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.248027801513672,
                      "learning_rate": 0.001,
                      "train_acc": 0.7372282608695652,
                      "train_loss": 2.907231162334311,
                      "val_acc": 0.7629310344827587,
                      "val_ce_original": 0.6426984608173371,
                      "val_ce_sample_weighted": 0.6574147600552132
                    },
                    "selected_epoch": 94,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-T-BNCI2014001-seed10-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.51929497718811,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4818478260869565,
                        "train_loss": 4.674360408043039,
                        "val_acc": 0.5285560344827586,
                        "val_ce_original": 1.11252587556839,
                        "val_ce_sample_weighted": 1.1209117852408312
                      },
                      "11-20": {
                        "gradient_l2": 11.983481311798096,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5899728260869564,
                        "train_loss": 4.043903906592008,
                        "val_acc": 0.6290948275862068,
                        "val_ce_original": 0.9451383312543233,
                        "val_ce_sample_weighted": 0.9562983175803875
                      },
                      "21-30": {
                        "gradient_l2": 13.696043014526367,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6294293478260871,
                        "train_loss": 3.772797776501754,
                        "val_acc": 0.6480603448275863,
                        "val_ce_original": 0.8785537823041281,
                        "val_ce_sample_weighted": 0.8922621694104425
                      },
                      "81-90": {
                        "gradient_l2": 17.594381237030028,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6959510869565217,
                        "train_loss": 3.22414527186032,
                        "val_acc": 0.721875,
                        "val_ce_original": 0.7317762679855028,
                        "val_ce_sample_weighted": 0.746431414474701
                      },
                      "91-100": {
                        "gradient_l2": 14.861381816864014,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7030978260869565,
                        "train_loss": 3.1700540460389233,
                        "val_acc": 0.728125,
                        "val_ce_original": 0.7246847760677337,
                        "val_ce_sample_weighted": 0.7387307538040753
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.34248161315918,
                      "learning_rate": 0.001,
                      "train_acc": 0.7,
                      "train_loss": 3.1779128354171227,
                      "val_acc": 0.7349137931034483,
                      "val_ce_original": 0.7226280311743418,
                      "val_ce_sample_weighted": 0.7358126033996714
                    },
                    "selected_epoch": 94,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-T-BNCI2014001-seed10-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.291816759109498,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.46883152173913045,
                        "train_loss": 4.829057097434998,
                        "val_acc": 0.5176724137931034,
                        "val_ce_original": 1.1393718826770782,
                        "val_ce_sample_weighted": 1.1488851987082385
                      },
                      "11-20": {
                        "gradient_l2": 12.753856372833251,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5804347826086957,
                        "train_loss": 4.199051956472725,
                        "val_acc": 0.6302801724137932,
                        "val_ce_original": 0.9570456930001576,
                        "val_ce_sample_weighted": 0.9701988088673559
                      },
                      "21-30": {
                        "gradient_l2": 13.875017452239991,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6211684782608695,
                        "train_loss": 3.883901609634531,
                        "val_acc": 0.6705818965517242,
                        "val_ce_original": 0.8731140573819479,
                        "val_ce_sample_weighted": 0.8884072811439119
                      },
                      "81-90": {
                        "gradient_l2": 19.24925079345703,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6990217391304347,
                        "train_loss": 3.233552027159724,
                        "val_acc": 0.726831896551724,
                        "val_ce_original": 0.7289867961406709,
                        "val_ce_sample_weighted": 0.7449254677213472
                      },
                      "91-100": {
                        "gradient_l2": 15.872508907318116,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7052989130434784,
                        "train_loss": 3.188208493282055,
                        "val_acc": 0.7323275862068965,
                        "val_ce_original": 0.7197510586182276,
                        "val_ce_sample_weighted": 0.7349512930574088
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.319997787475586,
                      "learning_rate": 0.001,
                      "train_acc": 0.6942934782608695,
                      "train_loss": 3.2331880947639204,
                      "val_acc": 0.7392241379310345,
                      "val_ce_original": 0.7142145872116089,
                      "val_ce_sample_weighted": 0.7297349561905039
                    },
                    "selected_epoch": 82,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-T-BNCI2014001-seed10-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.26562762260437,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4773369565217392,
                        "train_loss": 4.811126661711726,
                        "val_acc": 0.5280172413793103,
                        "val_ce_original": 1.1341812483469647,
                        "val_ce_sample_weighted": 1.1426164499644575
                      },
                      "11-20": {
                        "gradient_l2": 13.497407245635987,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5946195652173912,
                        "train_loss": 4.116727118656553,
                        "val_acc": 0.6352370689655172,
                        "val_ce_original": 0.9403003720442454,
                        "val_ce_sample_weighted": 0.952031591637381
                      },
                      "21-30": {
                        "gradient_l2": 14.062416172027588,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6244021739130435,
                        "train_loss": 3.835062844999905,
                        "val_acc": 0.660021551724138,
                        "val_ce_original": 0.8864515916506448,
                        "val_ce_sample_weighted": 0.8970158546135343
                      },
                      "81-90": {
                        "gradient_l2": 17.200035095214844,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7062228260869565,
                        "train_loss": 3.21811345527912,
                        "val_acc": 0.7231681034482758,
                        "val_ce_original": 0.7447575990358988,
                        "val_ce_sample_weighted": 0.755190829984073
                      },
                      "91-100": {
                        "gradient_l2": 15.275427913665771,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7049728260869565,
                        "train_loss": 3.2025245555515944,
                        "val_acc": 0.7245689655172414,
                        "val_ce_original": 0.7358476614952087,
                        "val_ce_sample_weighted": 0.7457952941286152
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.53620433807373,
                      "learning_rate": 0.001,
                      "train_acc": 0.7029891304347826,
                      "train_loss": 3.1501081483117463,
                      "val_acc": 0.7327586206896551,
                      "val_ce_original": 0.7198212007681529,
                      "val_ce_sample_weighted": 0.7301792646276539
                    },
                    "selected_epoch": 100,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-T-BNCI2014001-seed11-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.715108394622803,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.48307065217391304,
                        "train_loss": 4.751557409352269,
                        "val_acc": 0.5526939655172414,
                        "val_ce_original": 1.114263683160146,
                        "val_ce_sample_weighted": 1.1242123104374984
                      },
                      "11-20": {
                        "gradient_l2": 14.014613723754882,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6010326086956521,
                        "train_loss": 4.049852243374135,
                        "val_acc": 0.6523706896551724,
                        "val_ce_original": 0.9143930554389954,
                        "val_ce_sample_weighted": 0.9267634231468727
                      },
                      "21-30": {
                        "gradient_l2": 15.444181823730469,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.633804347826087,
                        "train_loss": 3.7681197474742754,
                        "val_acc": 0.684698275862069,
                        "val_ce_original": 0.8406223438183467,
                        "val_ce_sample_weighted": 0.8520447856393354
                      },
                      "81-90": {
                        "gradient_l2": 15.30555076599121,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.700625,
                        "train_loss": 3.2041041277605915,
                        "val_acc": 0.7318965517241379,
                        "val_ce_original": 0.7274787322680156,
                        "val_ce_sample_weighted": 0.7372049321388376
                      },
                      "91-100": {
                        "gradient_l2": 15.98185167312622,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7059510869565218,
                        "train_loss": 3.1503484236782997,
                        "val_acc": 0.7363146551724138,
                        "val_ce_original": 0.7135115216175716,
                        "val_ce_sample_weighted": 0.722788433679219
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.879718780517578,
                      "learning_rate": 0.001,
                      "train_acc": 0.710054347826087,
                      "train_loss": 3.241518135728507,
                      "val_acc": 0.7553879310344828,
                      "val_ce_original": 0.7126178681850434,
                      "val_ce_sample_weighted": 0.7214956530209246
                    },
                    "selected_epoch": 83,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-T-BNCI2014001-seed11-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.877390384674072,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5062228260869566,
                        "train_loss": 4.620357433269764,
                        "val_acc": 0.5837284482758621,
                        "val_ce_original": 1.0779432340463004,
                        "val_ce_sample_weighted": 1.0863386641288626
                      },
                      "11-20": {
                        "gradient_l2": 13.706709671020509,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6264130434782609,
                        "train_loss": 3.8500776895161337,
                        "val_acc": 0.6835129310344826,
                        "val_ce_original": 0.8604659549395242,
                        "val_ce_sample_weighted": 0.8717525036170566
                      },
                      "21-30": {
                        "gradient_l2": 15.786467266082763,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6628260869565217,
                        "train_loss": 3.54907276589295,
                        "val_acc": 0.7158405172413793,
                        "val_ce_original": 0.7850086148579917,
                        "val_ce_sample_weighted": 0.7950323436794611
                      },
                      "81-90": {
                        "gradient_l2": 16.09817180633545,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7335869565217392,
                        "train_loss": 2.930434912237628,
                        "val_acc": 0.7641163793103449,
                        "val_ce_original": 0.658577284614245,
                        "val_ce_sample_weighted": 0.6653706818819046
                      },
                      "91-100": {
                        "gradient_l2": 16.567452812194823,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7387228260869565,
                        "train_loss": 2.8909657815407064,
                        "val_acc": 0.7704741379310345,
                        "val_ce_original": 0.64825324177742,
                        "val_ce_sample_weighted": 0.6551799695039617
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.495243072509766,
                      "learning_rate": 0.001,
                      "train_acc": 0.7350543478260869,
                      "train_loss": 2.945975657167106,
                      "val_acc": 0.7790948275862069,
                      "val_ce_original": 0.6601835668087006,
                      "val_ce_sample_weighted": 0.6667383724245531
                    },
                    "selected_epoch": 80,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-T-BNCI2014001-seed11-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.518478298187256,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4614673913043479,
                        "train_loss": 4.8509208079042105,
                        "val_acc": 0.5155172413793103,
                        "val_ce_original": 1.1527189048131308,
                        "val_ce_sample_weighted": 1.1612604977755712
                      },
                      "11-20": {
                        "gradient_l2": 13.526397895812988,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5761956521739131,
                        "train_loss": 4.194836028690996,
                        "val_acc": 0.6182112068965517,
                        "val_ce_original": 0.9670664048194885,
                        "val_ce_sample_weighted": 0.9789041017663891
                      },
                      "21-30": {
                        "gradient_l2": 16.04868879318237,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6151630434782609,
                        "train_loss": 3.8879855653335307,
                        "val_acc": 0.6625000000000001,
                        "val_ce_original": 0.8906714328130088,
                        "val_ce_sample_weighted": 0.9022496731116855
                      },
                      "81-90": {
                        "gradient_l2": 15.147618865966797,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6942934782608695,
                        "train_loss": 3.263285520570031,
                        "val_acc": 0.7161637931034484,
                        "val_ce_original": 0.7422025122245153,
                        "val_ce_sample_weighted": 0.7544975672302575
                      },
                      "91-100": {
                        "gradient_l2": 14.665360832214356,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6994021739130434,
                        "train_loss": 3.2053757540110888,
                        "val_acc": 0.725646551724138,
                        "val_ce_original": 0.7334849186738333,
                        "val_ce_sample_weighted": 0.7458843895073596
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.692041397094727,
                      "learning_rate": 0.001,
                      "train_acc": 0.7013586956521739,
                      "train_loss": 3.208418529609154,
                      "val_acc": 0.7413793103448276,
                      "val_ce_original": 0.7250719090302785,
                      "val_ce_sample_weighted": 0.7349843084812164
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-T-BNCI2014001-seed11-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.281177997589111,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.49203804347826086,
                        "train_loss": 4.672029898906576,
                        "val_acc": 0.5502155172413793,
                        "val_ce_original": 1.1040759070714317,
                        "val_ce_sample_weighted": 1.112234463157325
                      },
                      "11-20": {
                        "gradient_l2": 14.707197666168213,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.609891304347826,
                        "train_loss": 3.9370765533940544,
                        "val_acc": 0.6523706896551725,
                        "val_ce_original": 0.9032412779331207,
                        "val_ce_sample_weighted": 0.9140988471179172
                      },
                      "21-30": {
                        "gradient_l2": 15.84366807937622,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.646820652173913,
                        "train_loss": 3.637269005282172,
                        "val_acc": 0.6870689655172414,
                        "val_ce_original": 0.8313640065987906,
                        "val_ce_sample_weighted": 0.8406385534796221
                      },
                      "81-90": {
                        "gradient_l2": 16.1473726272583,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7163586956521739,
                        "train_loss": 3.070927189136374,
                        "val_acc": 0.7453663793103449,
                        "val_ce_original": 0.7066108963886897,
                        "val_ce_sample_weighted": 0.7135928644188521
                      },
                      "91-100": {
                        "gradient_l2": 15.91477108001709,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7207065217391304,
                        "train_loss": 3.012154120412366,
                        "val_acc": 0.7580818965517241,
                        "val_ce_original": 0.6876418441534042,
                        "val_ce_sample_weighted": 0.6941765723557307
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.285192489624023,
                      "learning_rate": 0.001,
                      "train_acc": 0.7198369565217392,
                      "train_loss": 3.0108017387061285,
                      "val_acc": 0.771551724137931,
                      "val_ce_original": 0.682507973909378,
                      "val_ce_sample_weighted": 0.6895148178626751
                    },
                    "selected_epoch": 97,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-T-BNCI2014001-seed11-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.517206048965454,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4967391304347826,
                        "train_loss": 4.637297202800883,
                        "val_acc": 0.5572198275862069,
                        "val_ce_original": 1.09559361298879,
                        "val_ce_sample_weighted": 1.1044829389144635
                      },
                      "11-20": {
                        "gradient_l2": 14.792547702789307,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6145108695652174,
                        "train_loss": 3.8977234503318527,
                        "val_acc": 0.6488146551724139,
                        "val_ce_original": 0.9066708350181578,
                        "val_ce_sample_weighted": 0.9190294574046955
                      },
                      "21-30": {
                        "gradient_l2": 15.107662105560303,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6498369565217392,
                        "train_loss": 3.6226374498729044,
                        "val_acc": 0.6772629310344828,
                        "val_ce_original": 0.8403004276752473,
                        "val_ce_sample_weighted": 0.8519435262885586
                      },
                      "81-90": {
                        "gradient_l2": 15.074417400360108,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7183152173913043,
                        "train_loss": 3.039526742902295,
                        "val_acc": 0.7337284482758621,
                        "val_ce_original": 0.7068568734327954,
                        "val_ce_sample_weighted": 0.7170976978951487
                      },
                      "91-100": {
                        "gradient_l2": 15.253929901123048,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7228804347826087,
                        "train_loss": 2.9772284400874174,
                        "val_acc": 0.7447198275862068,
                        "val_ce_original": 0.6888170591990154,
                        "val_ce_sample_weighted": 0.6984508002626486
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.087085723876953,
                      "learning_rate": 0.001,
                      "train_acc": 0.7282608695652174,
                      "train_loss": 2.974287822328765,
                      "val_acc": 0.7586206896551724,
                      "val_ce_original": 0.6817303498586019,
                      "val_ce_sample_weighted": 0.6919356635932264
                    },
                    "selected_epoch": 97,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-T-BNCI2014001-seed11-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.535145616531372,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4964130434782608,
                        "train_loss": 4.641734688035373,
                        "val_acc": 0.5704741379310344,
                        "val_ce_original": 1.0840650645891823,
                        "val_ce_sample_weighted": 1.0933528464415976
                      },
                      "11-20": {
                        "gradient_l2": 17.922050571441652,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6198913043478259,
                        "train_loss": 3.841734809711062,
                        "val_acc": 0.6859913793103447,
                        "val_ce_original": 0.8573047518730164,
                        "val_ce_sample_weighted": 0.8682312321046304
                      },
                      "21-30": {
                        "gradient_l2": 18.136977672576904,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6630163043478261,
                        "train_loss": 3.5132801820491926,
                        "val_acc": 0.7106681034482759,
                        "val_ce_original": 0.7815832191705704,
                        "val_ce_sample_weighted": 0.7908410087741655
                      },
                      "81-90": {
                        "gradient_l2": 16.131717681884766,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7307336956521739,
                        "train_loss": 2.921150180800208,
                        "val_acc": 0.7631465517241379,
                        "val_ce_original": 0.6515221623579661,
                        "val_ce_sample_weighted": 0.6594782444937476
                      },
                      "91-100": {
                        "gradient_l2": 17.14111156463623,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7364402173913043,
                        "train_loss": 2.874006867408753,
                        "val_acc": 0.7650862068965518,
                        "val_ce_original": 0.6434588760137558,
                        "val_ce_sample_weighted": 0.6510228580441968
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.312796592712402,
                      "learning_rate": 0.001,
                      "train_acc": 0.7358695652173913,
                      "train_loss": 2.8485506197501875,
                      "val_acc": 0.78125,
                      "val_ce_original": 0.6257042129834492,
                      "val_ce_sample_weighted": 0.6336045789307562
                    },
                    "selected_epoch": 94,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-T-BNCI2014001-seed11-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.806565475463866,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4856249999999999,
                        "train_loss": 4.686490114392905,
                        "val_acc": 0.5426724137931035,
                        "val_ce_original": 1.1067236383756,
                        "val_ce_sample_weighted": 1.1160708602132472
                      },
                      "11-20": {
                        "gradient_l2": 14.929984664916992,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6008695652173912,
                        "train_loss": 4.004640385200237,
                        "val_acc": 0.6360991379310346,
                        "val_ce_original": 0.9302223910888037,
                        "val_ce_sample_weighted": 0.942602808002768
                      },
                      "21-30": {
                        "gradient_l2": 13.96846513748169,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6371195652173913,
                        "train_loss": 3.7233697648706103,
                        "val_acc": 0.6648706896551724,
                        "val_ce_original": 0.8628431669871013,
                        "val_ce_sample_weighted": 0.8754377535704908
                      },
                      "81-90": {
                        "gradient_l2": 14.830496406555175,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7057880434782609,
                        "train_loss": 3.149648217086134,
                        "val_acc": 0.725,
                        "val_ce_original": 0.7263158545891444,
                        "val_ce_sample_weighted": 0.7388076335191727
                      },
                      "91-100": {
                        "gradient_l2": 15.458037757873536,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7100271739130435,
                        "train_loss": 3.1228888926834903,
                        "val_acc": 0.7353448275862069,
                        "val_ce_original": 0.7176644849777222,
                        "val_ce_sample_weighted": 0.7290975528544393
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.530305862426758,
                      "learning_rate": 0.001,
                      "train_acc": 0.7059782608695652,
                      "train_loss": 3.1523254246547303,
                      "val_acc": 0.7467672413793104,
                      "val_ce_original": 0.7098640322685241,
                      "val_ce_sample_weighted": 0.7218113428559797
                    },
                    "selected_epoch": 91,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-T-BNCI2014001-seed11-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.06637601852417,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.47054347826086956,
                        "train_loss": 4.80769271603946,
                        "val_acc": 0.5209051724137931,
                        "val_ce_original": 1.1422236688931782,
                        "val_ce_sample_weighted": 1.1507832759413223
                      },
                      "11-20": {
                        "gradient_l2": 14.877192878723145,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5865760869565217,
                        "train_loss": 4.147961347678612,
                        "val_acc": 0.6331896551724138,
                        "val_ce_original": 0.9557778278986613,
                        "val_ce_sample_weighted": 0.9672302176212442
                      },
                      "21-30": {
                        "gradient_l2": 16.186236667633057,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.630733695652174,
                        "train_loss": 3.8291755885913448,
                        "val_acc": 0.6713362068965517,
                        "val_ce_original": 0.8720257397492727,
                        "val_ce_sample_weighted": 0.883018791881101
                      },
                      "81-90": {
                        "gradient_l2": 15.17242660522461,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7046195652173913,
                        "train_loss": 3.22430568810167,
                        "val_acc": 0.7331896551724137,
                        "val_ce_original": 0.7225341093540192,
                        "val_ce_sample_weighted": 0.7357679156393842
                      },
                      "91-100": {
                        "gradient_l2": 16.324866485595702,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.706195652173913,
                        "train_loss": 3.1884217545903963,
                        "val_acc": 0.7432112068965517,
                        "val_ce_original": 0.7138346374034882,
                        "val_ce_sample_weighted": 0.7261230613650946
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.655673027038574,
                      "learning_rate": 0.001,
                      "train_acc": 0.7073369565217391,
                      "train_loss": 3.1671383668636452,
                      "val_acc": 0.7586206896551724,
                      "val_ce_original": 0.7022069354852041,
                      "val_ce_sample_weighted": 0.7129072475022283
                    },
                    "selected_epoch": 88,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-T-BNCI2014001-seed11-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.433039474487305,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.48350543478260877,
                        "train_loss": 4.777583569904854,
                        "val_acc": 0.5405172413793102,
                        "val_ce_original": 1.1247631164391836,
                        "val_ce_sample_weighted": 1.1286205881628495
                      },
                      "11-20": {
                        "gradient_l2": 15.991780948638915,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5941576086956522,
                        "train_loss": 4.108301367841918,
                        "val_acc": 0.6431034482758621,
                        "val_ce_original": 0.9384853398799896,
                        "val_ce_sample_weighted": 0.9449533705053659
                      },
                      "21-30": {
                        "gradient_l2": 17.057463264465333,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6269836956521738,
                        "train_loss": 3.8190171973458646,
                        "val_acc": 0.6778017241379309,
                        "val_ce_original": 0.8634713308016458,
                        "val_ce_sample_weighted": 0.870326601020221
                      },
                      "81-90": {
                        "gradient_l2": 16.714030933380126,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7039673913043478,
                        "train_loss": 3.189244267447241,
                        "val_acc": 0.7282327586206897,
                        "val_ce_original": 0.7359475417931874,
                        "val_ce_sample_weighted": 0.7418044579440151
                      },
                      "91-100": {
                        "gradient_l2": 15.555528450012208,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7095108695652174,
                        "train_loss": 3.1429465071908362,
                        "val_acc": 0.7357758620689656,
                        "val_ce_original": 0.727580798069636,
                        "val_ce_sample_weighted": 0.732582185391722
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.08182716369629,
                      "learning_rate": 0.001,
                      "train_acc": 0.70625,
                      "train_loss": 3.162301240296199,
                      "val_acc": 0.7467672413793104,
                      "val_ce_original": 0.7224754174550374,
                      "val_ce_sample_weighted": 0.7268073291614138
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  }
                }
              },
              "disposition": "STOP_NO_WHOLE_UTILITY",
              "fold_metrics": {
                "seed10-outer0": {
                  "C": {
                    "brier": 0.4644846261948674,
                    "confusion": [
                      [
                        100,
                        19,
                        14,
                        11
                      ],
                      [
                        37,
                        90,
                        7,
                        10
                      ],
                      [
                        10,
                        7,
                        94,
                        33
                      ],
                      [
                        8,
                        1,
                        33,
                        102
                      ]
                    ],
                    "correct": 386,
                    "counts": [
                      155,
                      117,
                      148,
                      156
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.7777777777777777,
                      "cross_errors_saved": -68,
                      "feet_tongue_direct": 72.91666666666667,
                      "foot_tongue_auc": 79.8659336419753,
                      "group_accuracy": 88.19444444444444,
                      "group_errors": 68,
                      "hand_auc": 84.5871913580247,
                      "hand_pred_pct": 47.22222222222222,
                      "hand_to_other": 42,
                      "left_hits": 100,
                      "nll_group": 0.3152805376253437,
                      "nll_within": 0.5263959901597863,
                      "other_to_hand": 26,
                      "right_hits": 90,
                      "true_hand_direct": 75.34722222222223,
                      "within_auc": 82.2265625,
                      "within_blocked": 41,
                      "within_correct": 427,
                      "within_errors_saved": -122
                    },
                    "macro_f1_pct": 67.05967774805958,
                    "minimum_count_errors": 27,
                    "nll": 0.84167652778513,
                    "pairwise_auc": {
                      "0-1": 0.8458719135802469,
                      "0-2": 0.945264274691358,
                      "0-3": 0.9364872685185185,
                      "1-2": 0.9744888117283951,
                      "1-3": 0.9801311728395061,
                      "2-3": 0.7986593364197531
                    },
                    "recall_pct": {
                      "0": 69.44444444444444,
                      "1": 62.5,
                      "2": 65.27777777777777,
                      "3": 70.83333333333333
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.48474040855530437,
                    "confusion": [
                      [
                        98,
                        20,
                        17,
                        9
                      ],
                      [
                        47,
                        77,
                        12,
                        8
                      ],
                      [
                        9,
                        7,
                        102,
                        26
                      ],
                      [
                        16,
                        1,
                        37,
                        90
                      ]
                    ],
                    "correct": 367,
                    "counts": [
                      170,
                      105,
                      168,
                      133
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.2569444444444446,
                      "cross_errors_saved": -79,
                      "feet_tongue_direct": 73.95833333333333,
                      "foot_tongue_auc": 80.40605709876543,
                      "group_accuracy": 86.28472222222223,
                      "group_errors": 79,
                      "hand_auc": 82.92824074074075,
                      "hand_pred_pct": 47.74305555555556,
                      "hand_to_other": 46,
                      "left_hits": 98,
                      "nll_group": 0.331957745804077,
                      "nll_within": 0.5473576237021008,
                      "other_to_hand": 33,
                      "right_hits": 77,
                      "true_hand_direct": 70.83333333333333,
                      "within_auc": 81.66714891975309,
                      "within_blocked": 50,
                      "within_correct": 417,
                      "within_errors_saved": -130
                    },
                    "macro_f1_pct": 63.65858414173429,
                    "minimum_count_errors": 50,
                    "nll": 0.8793153695061778,
                    "pairwise_auc": {
                      "0-1": 0.8292824074074074,
                      "0-2": 0.9444926697530864,
                      "0-3": 0.9230324074074074,
                      "1-2": 0.9655671296296297,
                      "1-3": 0.9720775462962963,
                      "2-3": 0.8040605709876543
                    },
                    "recall_pct": {
                      "0": 68.05555555555556,
                      "1": 53.47222222222222,
                      "2": 70.83333333333333,
                      "3": 62.5
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.45688706928091577,
                    "confusion": [
                      [
                        122,
                        7,
                        9,
                        6
                      ],
                      [
                        50,
                        84,
                        7,
                        3
                      ],
                      [
                        9,
                        7,
                        98,
                        30
                      ],
                      [
                        17,
                        1,
                        32,
                        94
                      ]
                    ],
                    "correct": 398,
                    "counts": [
                      198,
                      99,
                      146,
                      133
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.5625,
                      "cross_errors_saved": -59,
                      "feet_tongue_direct": 75.34722222222223,
                      "foot_tongue_auc": 81.59239969135803,
                      "group_accuracy": 89.75694444444444,
                      "group_errors": 59,
                      "hand_auc": 89.36149691358025,
                      "hand_pred_pct": 51.5625,
                      "hand_to_other": 25,
                      "left_hits": 122,
                      "nll_group": 0.3344323621657048,
                      "nll_within": 0.5051572444694714,
                      "other_to_hand": 34,
                      "right_hits": 84,
                      "true_hand_direct": 78.47222222222223,
                      "within_auc": 85.47694830246914,
                      "within_blocked": 45,
                      "within_correct": 443,
                      "within_errors_saved": -119
                    },
                    "macro_f1_pct": 68.98426867663416,
                    "minimum_count_errors": 56,
                    "nll": 0.8395896066351762,
                    "pairwise_auc": {
                      "0-1": 0.8936149691358025,
                      "0-2": 0.9651813271604939,
                      "0-3": 0.9385609567901234,
                      "1-2": 0.9645061728395061,
                      "1-3": 0.9812885802469136,
                      "2-3": 0.8159239969135802
                    },
                    "recall_pct": {
                      "0": 84.72222222222223,
                      "1": 58.333333333333336,
                      "2": 68.05555555555556,
                      "3": 65.27777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R": {
                    "brier": 0.4714619959815839,
                    "confusion": [
                      [
                        90,
                        21,
                        23,
                        10
                      ],
                      [
                        41,
                        83,
                        13,
                        7
                      ],
                      [
                        7,
                        8,
                        101,
                        28
                      ],
                      [
                        8,
                        0,
                        38,
                        98
                      ]
                    ],
                    "correct": 372,
                    "counts": [
                      146,
                      112,
                      175,
                      143
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.208333333333333,
                      "cross_errors_saved": -76,
                      "feet_tongue_direct": 73.95833333333333,
                      "foot_tongue_auc": 81.8238811728395,
                      "group_accuracy": 86.80555555555556,
                      "group_errors": 76,
                      "hand_auc": 83.67573302469135,
                      "hand_pred_pct": 44.791666666666664,
                      "hand_to_other": 53,
                      "left_hits": 90,
                      "nll_group": 0.32453463425911844,
                      "nll_within": 0.5432789390518936,
                      "other_to_hand": 23,
                      "right_hits": 83,
                      "true_hand_direct": 71.875,
                      "within_auc": 82.74980709876543,
                      "within_blocked": 48,
                      "within_correct": 420,
                      "within_errors_saved": -128
                    },
                    "macro_f1_pct": 64.63207061415245,
                    "minimum_count_errors": 33,
                    "nll": 0.8678135733110122,
                    "pairwise_auc": {
                      "0-1": 0.8367573302469136,
                      "0-2": 0.9537519290123457,
                      "0-3": 0.9503761574074074,
                      "1-2": 0.96484375,
                      "1-3": 0.974585262345679,
                      "2-3": 0.8182388117283951
                    },
                    "recall_pct": {
                      "0": 62.5,
                      "1": 57.638888888888886,
                      "2": 70.13888888888889,
                      "3": 68.05555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "T": {
                    "brier": 0.4622029900274782,
                    "confusion": [
                      [
                        111,
                        15,
                        16,
                        2
                      ],
                      [
                        40,
                        92,
                        12,
                        0
                      ],
                      [
                        8,
                        5,
                        106,
                        25
                      ],
                      [
                        17,
                        3,
                        47,
                        77
                      ]
                    ],
                    "correct": 386,
                    "counts": [
                      176,
                      115,
                      181,
                      104
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.5208333333333334,
                      "cross_errors_saved": -63,
                      "feet_tongue_direct": 70.83333333333333,
                      "foot_tongue_auc": 78.76639660493827,
                      "group_accuracy": 89.0625,
                      "group_errors": 63,
                      "hand_auc": 90.30671296296296,
                      "hand_pred_pct": 50.520833333333336,
                      "hand_to_other": 30,
                      "left_hits": 111,
                      "nll_group": 0.3304218515259473,
                      "nll_within": 0.4982697157066603,
                      "other_to_hand": 33,
                      "right_hits": 92,
                      "true_hand_direct": 78.81944444444444,
                      "within_auc": 84.53655478395062,
                      "within_blocked": 45,
                      "within_correct": 431,
                      "within_errors_saved": -127
                    },
                    "macro_f1_pct": 66.93625361669717,
                    "minimum_count_errors": 69,
                    "nll": 0.8286915672326074,
                    "pairwise_auc": {
                      "0-1": 0.9030671296296297,
                      "0-2": 0.9620466820987654,
                      "0-3": 0.9329668209876543,
                      "1-2": 0.9637827932098766,
                      "1-3": 0.9897280092592593,
                      "2-3": 0.7876639660493827
                    },
                    "recall_pct": {
                      "0": 77.08333333333333,
                      "1": 63.888888888888886,
                      "2": 73.61111111111111,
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
                "seed10-outer1": {
                  "C": {
                    "brier": 0.6663908907800905,
                    "confusion": [
                      [
                        31,
                        21,
                        59,
                        33
                      ],
                      [
                        9,
                        57,
                        45,
                        33
                      ],
                      [
                        7,
                        15,
                        99,
                        23
                      ],
                      [
                        8,
                        25,
                        30,
                        81
                      ]
                    ],
                    "correct": 268,
                    "counts": [
                      55,
                      118,
                      233,
                      170
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 19.96527777777778,
                      "cross_errors_saved": -225,
                      "feet_tongue_direct": 73.95833333333333,
                      "foot_tongue_auc": 82.79320987654322,
                      "group_accuracy": 60.9375,
                      "group_errors": 225,
                      "hand_auc": 74.89872685185185,
                      "hand_pred_pct": 30.03472222222222,
                      "hand_to_other": 170,
                      "left_hits": 31,
                      "nll_group": 0.682205578452418,
                      "nll_within": 0.5716956882397534,
                      "other_to_hand": 55,
                      "right_hits": 57,
                      "true_hand_direct": 68.40277777777777,
                      "within_auc": 78.84596836419753,
                      "within_blocked": 142,
                      "within_correct": 410,
                      "within_errors_saved": -83
                    },
                    "macro_f1_pct": 44.694869965813524,
                    "minimum_count_errors": 115,
                    "nll": 1.2539012666921712,
                    "pairwise_auc": {
                      "0-1": 0.7489872685185185,
                      "0-2": 0.7510127314814815,
                      "0-3": 0.7726658950617284,
                      "1-2": 0.7814911265432098,
                      "1-3": 0.7367862654320988,
                      "2-3": 0.8279320987654321
                    },
                    "recall_pct": {
                      "0": 21.52777777777778,
                      "1": 39.583333333333336,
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
                  "M4": {
                    "brier": 0.6722342332650751,
                    "confusion": [
                      [
                        34,
                        29,
                        52,
                        29
                      ],
                      [
                        14,
                        62,
                        41,
                        27
                      ],
                      [
                        4,
                        16,
                        100,
                        24
                      ],
                      [
                        6,
                        36,
                        32,
                        70
                      ]
                    ],
                    "correct": 266,
                    "counts": [
                      58,
                      143,
                      225,
                      150
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 15.104166666666666,
                      "cross_errors_saved": -211,
                      "feet_tongue_direct": 72.91666666666667,
                      "foot_tongue_auc": 81.4573688271605,
                      "group_accuracy": 63.36805555555556,
                      "group_errors": 211,
                      "hand_auc": 71.04552469135803,
                      "hand_pred_pct": 34.895833333333336,
                      "hand_to_other": 149,
                      "left_hits": 34,
                      "nll_group": 0.6661031641117443,
                      "nll_within": 0.6029284908561379,
                      "other_to_hand": 62,
                      "right_hits": 62,
                      "true_hand_direct": 64.58333333333333,
                      "within_auc": 76.25144675925925,
                      "within_blocked": 130,
                      "within_correct": 396,
                      "within_errors_saved": -99
                    },
                    "macro_f1_pct": 44.67213271849834,
                    "minimum_count_errors": 87,
                    "nll": 1.2690316549678822,
                    "pairwise_auc": {
                      "0-1": 0.7104552469135802,
                      "0-2": 0.7443094135802469,
                      "0-3": 0.7452739197530864,
                      "1-2": 0.7980806327160493,
                      "1-3": 0.7272858796296297,
                      "2-3": 0.8145736882716049
                    },
                    "recall_pct": {
                      "0": 23.61111111111111,
                      "1": 43.05555555555556,
                      "2": 69.44444444444444,
                      "3": 48.611111111111114
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.7046082869258085,
                    "confusion": [
                      [
                        23,
                        17,
                        79,
                        25
                      ],
                      [
                        4,
                        39,
                        61,
                        40
                      ],
                      [
                        6,
                        6,
                        103,
                        29
                      ],
                      [
                        15,
                        29,
                        24,
                        76
                      ]
                    ],
                    "correct": 241,
                    "counts": [
                      48,
                      91,
                      267,
                      170
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 25.868055555555557,
                      "cross_errors_saved": -261,
                      "feet_tongue_direct": 73.95833333333333,
                      "foot_tongue_auc": 81.04745370370371,
                      "group_accuracy": 54.6875,
                      "group_errors": 261,
                      "hand_auc": 75.4050925925926,
                      "hand_pred_pct": 24.131944444444443,
                      "hand_to_other": 205,
                      "left_hits": 23,
                      "nll_group": 0.7370916989169086,
                      "nll_within": 0.5789896825780936,
                      "other_to_hand": 56,
                      "right_hits": 39,
                      "true_hand_direct": 67.36111111111111,
                      "within_auc": 78.22627314814815,
                      "within_blocked": 166,
                      "within_correct": 407,
                      "within_errors_saved": -74
                    },
                    "macro_f1_pct": 38.91978012708848,
                    "minimum_count_errors": 149,
                    "nll": 1.3160813814950023,
                    "pairwise_auc": {
                      "0-1": 0.7540509259259259,
                      "0-2": 0.7033179012345679,
                      "0-3": 0.6642554012345679,
                      "1-2": 0.7584394290123457,
                      "1-3": 0.7024498456790124,
                      "2-3": 0.8104745370370371
                    },
                    "recall_pct": {
                      "0": 15.972222222222221,
                      "1": 27.083333333333332,
                      "2": 71.52777777777777,
                      "3": 52.77777777777778
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R": {
                    "brier": 0.6656096706085499,
                    "confusion": [
                      [
                        30,
                        22,
                        63,
                        29
                      ],
                      [
                        10,
                        54,
                        49,
                        31
                      ],
                      [
                        5,
                        16,
                        99,
                        24
                      ],
                      [
                        6,
                        30,
                        25,
                        83
                      ]
                    ],
                    "correct": 266,
                    "counts": [
                      51,
                      122,
                      236,
                      167
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 19.96527777777778,
                      "cross_errors_saved": -229,
                      "feet_tongue_direct": 74.65277777777777,
                      "foot_tongue_auc": 83.54070216049382,
                      "group_accuracy": 60.24305555555556,
                      "group_errors": 229,
                      "hand_auc": 72.8491512345679,
                      "hand_pred_pct": 30.03472222222222,
                      "hand_to_other": 172,
                      "left_hits": 30,
                      "nll_group": 0.6803762008571937,
                      "nll_within": 0.5690936470530962,
                      "other_to_hand": 57,
                      "right_hits": 54,
                      "true_hand_direct": 65.625,
                      "within_auc": 78.19492669753086,
                      "within_blocked": 138,
                      "within_correct": 404,
                      "within_errors_saved": -81
                    },
                    "macro_f1_pct": 44.21305086857634,
                    "minimum_count_errors": 115,
                    "nll": 1.24946984791029,
                    "pairwise_auc": {
                      "0-1": 0.728491512345679,
                      "0-2": 0.7335069444444444,
                      "0-3": 0.759741512345679,
                      "1-2": 0.7855902777777778,
                      "1-3": 0.7411747685185185,
                      "2-3": 0.8354070216049383
                    },
                    "recall_pct": {
                      "0": 20.833333333333332,
                      "1": 37.5,
                      "2": 68.75,
                      "3": 57.638888888888886
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "T": {
                    "brier": 0.7114850128907406,
                    "confusion": [
                      [
                        24,
                        19,
                        78,
                        23
                      ],
                      [
                        5,
                        45,
                        66,
                        28
                      ],
                      [
                        6,
                        11,
                        102,
                        25
                      ],
                      [
                        10,
                        32,
                        39,
                        63
                      ]
                    ],
                    "correct": 234,
                    "counts": [
                      45,
                      107,
                      285,
                      139
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 23.61111111111111,
                      "cross_errors_saved": -254,
                      "feet_tongue_direct": 68.05555555555556,
                      "foot_tongue_auc": 79.81770833333333,
                      "group_accuracy": 55.90277777777778,
                      "group_errors": 254,
                      "hand_auc": 72.52121913580247,
                      "hand_pred_pct": 26.38888888888889,
                      "hand_to_other": 195,
                      "left_hits": 24,
                      "nll_group": 0.7370408857157977,
                      "nll_within": 0.5963708386840099,
                      "other_to_hand": 59,
                      "right_hits": 45,
                      "true_hand_direct": 67.36111111111111,
                      "within_auc": 76.1694637345679,
                      "within_blocked": 156,
                      "within_correct": 390,
                      "within_errors_saved": -88
                    },
                    "macro_f1_pct": 38.332203713083025,
                    "minimum_count_errors": 141,
                    "nll": 1.3334117243998076,
                    "pairwise_auc": {
                      "0-1": 0.7252121913580247,
                      "0-2": 0.7269965277777778,
                      "0-3": 0.6970968364197531,
                      "1-2": 0.7600790895061729,
                      "1-3": 0.6766975308641975,
                      "2-3": 0.7981770833333334
                    },
                    "recall_pct": {
                      "0": 16.666666666666668,
                      "1": 31.25,
                      "2": 70.83333333333333,
                      "3": 43.75
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed10-outer2": {
                  "C": {
                    "brier": 0.344664445436264,
                    "confusion": [
                      [
                        119,
                        7,
                        7,
                        11
                      ],
                      [
                        30,
                        91,
                        17,
                        6
                      ],
                      [
                        11,
                        6,
                        115,
                        12
                      ],
                      [
                        8,
                        7,
                        10,
                        119
                      ]
                    ],
                    "correct": 444,
                    "counts": [
                      168,
                      111,
                      149,
                      148
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.5625,
                      "cross_errors_saved": -73,
                      "feet_tongue_direct": 89.93055555555556,
                      "foot_tongue_auc": 96.45543981481481,
                      "group_accuracy": 87.32638888888889,
                      "group_errors": 73,
                      "hand_auc": 93.57638888888889,
                      "hand_pred_pct": 48.4375,
                      "hand_to_other": 41,
                      "left_hits": 119,
                      "nll_group": 0.3443213485642313,
                      "nll_within": 0.30915750378333295,
                      "other_to_hand": 32,
                      "right_hits": 91,
                      "true_hand_direct": 84.72222222222223,
                      "within_auc": 95.01591435185185,
                      "within_blocked": 59,
                      "within_correct": 503,
                      "within_errors_saved": -59
                    },
                    "macro_f1_pct": 76.9149357830215,
                    "minimum_count_errors": 33,
                    "nll": 0.6534788523475643,
                    "pairwise_auc": {
                      "0-1": 0.9357638888888888,
                      "0-2": 0.9758873456790124,
                      "0-3": 0.9720293209876543,
                      "1-2": 0.9683159722222222,
                      "1-3": 0.9671585648148148,
                      "2-3": 0.9645543981481481
                    },
                    "recall_pct": {
                      "0": 82.63888888888889,
                      "1": 63.19444444444444,
                      "2": 79.86111111111111,
                      "3": 82.63888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.3266714797873609,
                    "confusion": [
                      [
                        118,
                        9,
                        7,
                        10
                      ],
                      [
                        24,
                        100,
                        13,
                        7
                      ],
                      [
                        11,
                        6,
                        117,
                        10
                      ],
                      [
                        6,
                        8,
                        11,
                        119
                      ]
                    ],
                    "correct": 454,
                    "counts": [
                      159,
                      123,
                      148,
                      146
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.0416666666666667,
                      "cross_errors_saved": -68,
                      "feet_tongue_direct": 90.97222222222223,
                      "foot_tongue_auc": 96.92804783950618,
                      "group_accuracy": 88.19444444444444,
                      "group_errors": 68,
                      "hand_auc": 94.5457175925926,
                      "hand_pred_pct": 48.958333333333336,
                      "hand_to_other": 37,
                      "left_hits": 118,
                      "nll_group": 0.33725787006112024,
                      "nll_within": 0.2880811699488417,
                      "other_to_hand": 31,
                      "right_hits": 100,
                      "true_hand_direct": 85.76388888888889,
                      "within_auc": 95.73688271604938,
                      "within_blocked": 55,
                      "within_correct": 509,
                      "within_errors_saved": -54
                    },
                    "macro_f1_pct": 78.75002690967192,
                    "minimum_count_errors": 21,
                    "nll": 0.6253390400099619,
                    "pairwise_auc": {
                      "0-1": 0.9454571759259259,
                      "0-2": 0.9762249228395061,
                      "0-3": 0.9731385030864198,
                      "1-2": 0.9766589506172839,
                      "1-3": 0.9742476851851852,
                      "2-3": 0.9692804783950617
                    },
                    "recall_pct": {
                      "0": 81.94444444444444,
                      "1": 69.44444444444444,
                      "2": 81.25,
                      "3": 82.63888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.332197669449343,
                    "confusion": [
                      [
                        125,
                        8,
                        8,
                        3
                      ],
                      [
                        24,
                        107,
                        10,
                        3
                      ],
                      [
                        15,
                        3,
                        120,
                        6
                      ],
                      [
                        14,
                        6,
                        12,
                        112
                      ]
                    ],
                    "correct": 464,
                    "counts": [
                      178,
                      124,
                      150,
                      124
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.4305555555555554,
                      "cross_errors_saved": -62,
                      "feet_tongue_direct": 89.23611111111111,
                      "foot_tongue_auc": 96.46508487654322,
                      "group_accuracy": 89.23611111111111,
                      "group_errors": 62,
                      "hand_auc": 96.62905092592592,
                      "hand_pred_pct": 52.43055555555556,
                      "hand_to_other": 24,
                      "left_hits": 125,
                      "nll_group": 0.3412855035516982,
                      "nll_within": 0.2967798058977081,
                      "other_to_hand": 38,
                      "right_hits": 107,
                      "true_hand_direct": 86.80555555555556,
                      "within_auc": 96.54706790123457,
                      "within_blocked": 43,
                      "within_correct": 507,
                      "within_errors_saved": -50
                    },
                    "macro_f1_pct": 80.67631010872876,
                    "minimum_count_errors": 40,
                    "nll": 0.6380653094494062,
                    "pairwise_auc": {
                      "0-1": 0.9662905092592593,
                      "0-2": 0.9725597993827161,
                      "0-3": 0.9601658950617284,
                      "1-2": 0.9887635030864198,
                      "1-3": 0.9810474537037037,
                      "2-3": 0.9646508487654321
                    },
                    "recall_pct": {
                      "0": 86.80555555555556,
                      "1": 74.30555555555556,
                      "2": 83.33333333333333,
                      "3": 77.77777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R": {
                    "brier": 0.3016341951634291,
                    "confusion": [
                      [
                        126,
                        6,
                        5,
                        7
                      ],
                      [
                        18,
                        113,
                        11,
                        2
                      ],
                      [
                        16,
                        5,
                        115,
                        8
                      ],
                      [
                        7,
                        7,
                        10,
                        120
                      ]
                    ],
                    "correct": 474,
                    "counts": [
                      167,
                      131,
                      141,
                      137
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.7361111111111112,
                      "cross_errors_saved": -60,
                      "feet_tongue_direct": 92.01388888888889,
                      "foot_tongue_auc": 97.29938271604938,
                      "group_accuracy": 89.58333333333333,
                      "group_errors": 60,
                      "hand_auc": 96.4795524691358,
                      "hand_pred_pct": 51.736111111111114,
                      "hand_to_other": 25,
                      "left_hits": 126,
                      "nll_group": 0.32103177607282324,
                      "nll_within": 0.2635020778834147,
                      "other_to_hand": 35,
                      "right_hits": 113,
                      "true_hand_direct": 89.23611111111111,
                      "within_auc": 96.8894675925926,
                      "within_blocked": 48,
                      "within_correct": 522,
                      "within_errors_saved": -42
                    },
                    "macro_f1_pct": 82.33044103589366,
                    "minimum_count_errors": 23,
                    "nll": 0.5845338539562381,
                    "pairwise_auc": {
                      "0-1": 0.964795524691358,
                      "0-2": 0.9795042438271605,
                      "0-3": 0.9791666666666666,
                      "1-2": 0.9808545524691358,
                      "1-3": 0.9827835648148148,
                      "2-3": 0.9729938271604939
                    },
                    "recall_pct": {
                      "0": 87.5,
                      "1": 78.47222222222223,
                      "2": 79.86111111111111,
                      "3": 83.33333333333333
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "T": {
                    "brier": 0.3270723805503936,
                    "confusion": [
                      [
                        117,
                        8,
                        8,
                        11
                      ],
                      [
                        24,
                        100,
                        12,
                        8
                      ],
                      [
                        10,
                        4,
                        121,
                        9
                      ],
                      [
                        7,
                        6,
                        13,
                        118
                      ]
                    ],
                    "correct": 456,
                    "counts": [
                      158,
                      118,
                      154,
                      146
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.0833333333333335,
                      "cross_errors_saved": -66,
                      "feet_tongue_direct": 89.93055555555556,
                      "foot_tongue_auc": 96.88464506172839,
                      "group_accuracy": 88.54166666666667,
                      "group_errors": 66,
                      "hand_auc": 94.82542438271605,
                      "hand_pred_pct": 47.916666666666664,
                      "hand_to_other": 39,
                      "left_hits": 117,
                      "nll_group": 0.34348567607333336,
                      "nll_within": 0.29168962195023407,
                      "other_to_hand": 27,
                      "right_hits": 100,
                      "true_hand_direct": 86.45833333333333,
                      "within_auc": 95.85503472222223,
                      "within_blocked": 52,
                      "within_correct": 508,
                      "within_errors_saved": -54
                    },
                    "macro_f1_pct": 79.10167140182686,
                    "minimum_count_errors": 26,
                    "nll": 0.6351752980235674,
                    "pairwise_auc": {
                      "0-1": 0.9482542438271605,
                      "0-2": 0.9692804783950617,
                      "0-3": 0.9656153549382716,
                      "1-2": 0.986304012345679,
                      "1-3": 0.9674961419753086,
                      "2-3": 0.9688464506172839
                    },
                    "recall_pct": {
                      "0": 81.25,
                      "1": 69.44444444444444,
                      "2": 84.02777777777777,
                      "3": 81.94444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed10-outer3": {
                  "C": {
                    "brier": 0.6121678563747572,
                    "confusion": [
                      [
                        43,
                        48,
                        49,
                        4
                      ],
                      [
                        10,
                        102,
                        28,
                        4
                      ],
                      [
                        7,
                        39,
                        91,
                        7
                      ],
                      [
                        3,
                        53,
                        36,
                        52
                      ]
                    ],
                    "correct": 288,
                    "counts": [
                      63,
                      242,
                      204,
                      67
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.951388888888889,
                      "cross_errors_saved": -187,
                      "feet_tongue_direct": 74.30555555555556,
                      "foot_tongue_auc": 86.79108796296296,
                      "group_accuracy": 67.53472222222223,
                      "group_errors": 187,
                      "hand_auc": 81.93479938271605,
                      "hand_pred_pct": 52.951388888888886,
                      "hand_to_other": 85,
                      "left_hits": 43,
                      "nll_group": 0.5590434485631,
                      "nll_within": 0.5580888611978064,
                      "other_to_hand": 102,
                      "right_hits": 102,
                      "true_hand_direct": 68.75,
                      "within_auc": 84.3629436728395,
                      "within_blocked": 124,
                      "within_correct": 412,
                      "within_errors_saved": -101
                    },
                    "macro_f1_pct": 48.99589618830706,
                    "minimum_count_errors": 158,
                    "nll": 1.1171323097609063,
                    "pairwise_auc": {
                      "0-1": 0.8193479938271605,
                      "0-2": 0.8174189814814815,
                      "0-3": 0.916039737654321,
                      "1-2": 0.8400366512345679,
                      "1-3": 0.8753375771604939,
                      "2-3": 0.8679108796296297
                    },
                    "recall_pct": {
                      "0": 29.86111111111111,
                      "1": 70.83333333333333,
                      "2": 63.19444444444444,
                      "3": 36.111111111111114
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.5963581174836377,
                    "confusion": [
                      [
                        65,
                        36,
                        39,
                        4
                      ],
                      [
                        13,
                        101,
                        27,
                        3
                      ],
                      [
                        13,
                        40,
                        83,
                        8
                      ],
                      [
                        8,
                        51,
                        34,
                        51
                      ]
                    ],
                    "correct": 300,
                    "counts": [
                      99,
                      228,
                      183,
                      66
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 6.770833333333333,
                      "cross_errors_saved": -185,
                      "feet_tongue_direct": 73.95833333333333,
                      "foot_tongue_auc": 85.98572530864197,
                      "group_accuracy": 67.88194444444444,
                      "group_errors": 185,
                      "hand_auc": 83.32368827160494,
                      "hand_pred_pct": 56.770833333333336,
                      "hand_to_other": 73,
                      "left_hits": 65,
                      "nll_group": 0.5629536827273076,
                      "nll_within": 0.5250870640115051,
                      "other_to_hand": 112,
                      "right_hits": 101,
                      "true_hand_direct": 73.26388888888889,
                      "within_auc": 84.65470679012346,
                      "within_blocked": 124,
                      "within_correct": 424,
                      "within_errors_saved": -91
                    },
                    "macro_f1_pct": 51.78374305524021,
                    "minimum_count_errors": 123,
                    "nll": 1.0880407467388125,
                    "pairwise_auc": {
                      "0-1": 0.8332368827160493,
                      "0-2": 0.8081597222222222,
                      "0-3": 0.914110725308642,
                      "1-2": 0.8318865740740741,
                      "1-3": 0.8800154320987654,
                      "2-3": 0.8598572530864198
                    },
                    "recall_pct": {
                      "0": 45.138888888888886,
                      "1": 70.13888888888889,
                      "2": 57.638888888888886,
                      "3": 35.416666666666664
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.6122980786619491,
                    "confusion": [
                      [
                        36,
                        44,
                        55,
                        9
                      ],
                      [
                        5,
                        105,
                        27,
                        7
                      ],
                      [
                        12,
                        26,
                        89,
                        17
                      ],
                      [
                        4,
                        39,
                        32,
                        69
                      ]
                    ],
                    "correct": 299,
                    "counts": [
                      57,
                      214,
                      203,
                      102
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.951388888888889,
                      "cross_errors_saved": -179,
                      "feet_tongue_direct": 74.65277777777777,
                      "foot_tongue_auc": 83.56481481481481,
                      "group_accuracy": 68.92361111111111,
                      "group_errors": 179,
                      "hand_auc": 83.15972222222223,
                      "hand_pred_pct": 47.048611111111114,
                      "hand_to_other": 98,
                      "left_hits": 36,
                      "nll_group": 0.5741322545115446,
                      "nll_within": 0.5499691543661158,
                      "other_to_hand": 81,
                      "right_hits": 105,
                      "true_hand_direct": 68.75,
                      "within_auc": 83.36226851851852,
                      "within_blocked": 114,
                      "within_correct": 413,
                      "within_errors_saved": -98
                    },
                    "macro_f1_pct": 50.46862608656859,
                    "minimum_count_errors": 129,
                    "nll": 1.1241014088776606,
                    "pairwise_auc": {
                      "0-1": 0.8315972222222222,
                      "0-2": 0.7705439814814815,
                      "0-3": 0.9027295524691358,
                      "1-2": 0.8417245370370371,
                      "1-3": 0.8947241512345679,
                      "2-3": 0.8356481481481481
                    },
                    "recall_pct": {
                      "0": 25.0,
                      "1": 72.91666666666667,
                      "2": 61.80555555555556,
                      "3": 47.916666666666664
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R": {
                    "brier": 0.6004150668396617,
                    "confusion": [
                      [
                        51,
                        30,
                        59,
                        4
                      ],
                      [
                        11,
                        88,
                        39,
                        6
                      ],
                      [
                        8,
                        26,
                        103,
                        7
                      ],
                      [
                        5,
                        35,
                        41,
                        63
                      ]
                    ],
                    "correct": 305,
                    "counts": [
                      75,
                      179,
                      242,
                      80
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.902777777777778,
                      "cross_errors_saved": -182,
                      "feet_tongue_direct": 76.04166666666667,
                      "foot_tongue_auc": 86.95505401234568,
                      "group_accuracy": 68.40277777777777,
                      "group_errors": 182,
                      "hand_auc": 84.59683641975309,
                      "hand_pred_pct": 44.09722222222222,
                      "hand_to_other": 108,
                      "left_hits": 51,
                      "nll_group": 0.5700596803516349,
                      "nll_within": 0.5140384957340213,
                      "other_to_hand": 74,
                      "right_hits": 88,
                      "true_hand_direct": 74.30555555555556,
                      "within_auc": 85.77594521604938,
                      "within_blocked": 128,
                      "within_correct": 433,
                      "within_errors_saved": -89
                    },
                    "macro_f1_pct": 52.67059555002728,
                    "minimum_count_errors": 133,
                    "nll": 1.0840981760856563,
                    "pairwise_auc": {
                      "0-1": 0.8459683641975309,
                      "0-2": 0.8147665895061729,
                      "0-3": 0.9302179783950617,
                      "1-2": 0.8151041666666666,
                      "1-3": 0.8767361111111112,
                      "2-3": 0.8695505401234568
                    },
                    "recall_pct": {
                      "0": 35.416666666666664,
                      "1": 61.111111111111114,
                      "2": 71.52777777777777,
                      "3": 43.75
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "T": {
                    "brier": 0.6148904112514559,
                    "confusion": [
                      [
                        38,
                        39,
                        57,
                        10
                      ],
                      [
                        6,
                        107,
                        28,
                        3
                      ],
                      [
                        7,
                        35,
                        89,
                        13
                      ],
                      [
                        4,
                        46,
                        32,
                        62
                      ]
                    ],
                    "correct": 296,
                    "counts": [
                      55,
                      227,
                      206,
                      88
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.0416666666666667,
                      "cross_errors_saved": -190,
                      "feet_tongue_direct": 75.0,
                      "foot_tongue_auc": 84.73186728395062,
                      "group_accuracy": 67.01388888888889,
                      "group_errors": 190,
                      "hand_auc": 84.93923611111111,
                      "hand_pred_pct": 48.958333333333336,
                      "hand_to_other": 98,
                      "left_hits": 38,
                      "nll_group": 0.5801046263813581,
                      "nll_within": 0.5538862743208764,
                      "other_to_hand": 92,
                      "right_hits": 107,
                      "true_hand_direct": 69.79166666666667,
                      "within_auc": 84.83555169753086,
                      "within_blocked": 121,
                      "within_correct": 417,
                      "within_errors_saved": -90
                    },
                    "macro_f1_pct": 50.044578548472444,
                    "minimum_count_errors": 145,
                    "nll": 1.1339909007022344,
                    "pairwise_auc": {
                      "0-1": 0.8493923611111112,
                      "0-2": 0.7614776234567902,
                      "0-3": 0.8956404320987654,
                      "1-2": 0.8428337191358025,
                      "1-3": 0.8953993055555556,
                      "2-3": 0.8473186728395061
                    },
                    "recall_pct": {
                      "0": 26.38888888888889,
                      "1": 74.30555555555556,
                      "2": 61.80555555555556,
                      "3": 43.05555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed10-outer4": {
                  "C": {
                    "brier": 0.6327921483141786,
                    "confusion": [
                      [
                        133,
                        10,
                        0,
                        1
                      ],
                      [
                        18,
                        124,
                        0,
                        2
                      ],
                      [
                        63,
                        54,
                        26,
                        1
                      ],
                      [
                        67,
                        66,
                        0,
                        11
                      ]
                    ],
                    "correct": 294,
                    "counts": [
                      281,
                      254,
                      26,
                      15
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 42.88194444444444,
                      "cross_errors_saved": -253,
                      "feet_tongue_direct": 81.59722222222223,
                      "foot_tongue_auc": 90.39834104938272,
                      "group_accuracy": 56.076388888888886,
                      "group_errors": 253,
                      "hand_auc": 94.37692901234568,
                      "hand_pred_pct": 92.88194444444444,
                      "hand_to_other": 3,
                      "left_hits": 133,
                      "nll_group": 0.8105530918928218,
                      "nll_within": 0.39732388383973505,
                      "other_to_hand": 250,
                      "right_hits": 124,
                      "true_hand_direct": 89.93055555555556,
                      "within_auc": 92.3876350308642,
                      "within_blocked": 200,
                      "within_correct": 494,
                      "within_errors_saved": -29
                    },
                    "macro_f1_pct": 42.33112659115035,
                    "minimum_count_errors": 247,
                    "nll": 1.207876975732557,
                    "pairwise_auc": {
                      "0-1": 0.9437692901234568,
                      "0-2": 0.9251543209876543,
                      "0-3": 0.8297646604938271,
                      "1-2": 0.9185956790123457,
                      "1-3": 0.8106192129629629,
                      "2-3": 0.9039834104938271
                    },
                    "recall_pct": {
                      "0": 92.36111111111111,
                      "1": 86.11111111111111,
                      "2": 18.055555555555557,
                      "3": 7.638888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.6400538316636464,
                    "confusion": [
                      [
                        130,
                        11,
                        1,
                        2
                      ],
                      [
                        25,
                        116,
                        0,
                        3
                      ],
                      [
                        73,
                        46,
                        24,
                        1
                      ],
                      [
                        74,
                        62,
                        0,
                        8
                      ]
                    ],
                    "correct": 278,
                    "counts": [
                      302,
                      235,
                      25,
                      14
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 43.229166666666664,
                      "cross_errors_saved": -261,
                      "feet_tongue_direct": 82.98611111111111,
                      "foot_tongue_auc": 91.34355709876543,
                      "group_accuracy": 54.6875,
                      "group_errors": 261,
                      "hand_auc": 93.32079475308642,
                      "hand_pred_pct": 93.22916666666667,
                      "hand_to_other": 6,
                      "left_hits": 130,
                      "nll_group": 0.8310689458955761,
                      "nll_within": 0.39750188996419844,
                      "other_to_hand": 255,
                      "right_hits": 116,
                      "true_hand_direct": 87.15277777777777,
                      "within_auc": 92.33217592592592,
                      "within_blocked": 212,
                      "within_correct": 490,
                      "within_errors_saved": -37
                    },
                    "macro_f1_pct": 39.5096583961424,
                    "minimum_count_errors": 249,
                    "nll": 1.2285708358597747,
                    "pairwise_auc": {
                      "0-1": 0.9332079475308642,
                      "0-2": 0.919897762345679,
                      "0-3": 0.8282696759259259,
                      "1-2": 0.9176311728395061,
                      "1-3": 0.7957658179012346,
                      "2-3": 0.9134355709876543
                    },
                    "recall_pct": {
                      "0": 90.27777777777777,
                      "1": 80.55555555555556,
                      "2": 16.666666666666668,
                      "3": 5.555555555555555
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.7433747854674654,
                    "confusion": [
                      [
                        142,
                        2,
                        0,
                        0
                      ],
                      [
                        57,
                        87,
                        0,
                        0
                      ],
                      [
                        105,
                        25,
                        14,
                        0
                      ],
                      [
                        126,
                        18,
                        0,
                        0
                      ]
                    ],
                    "correct": 243,
                    "counts": [
                      430,
                      132,
                      14,
                      0
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 47.56944444444444,
                      "cross_errors_saved": -274,
                      "feet_tongue_direct": 73.95833333333333,
                      "foot_tongue_auc": 91.0300925925926,
                      "group_accuracy": 52.43055555555556,
                      "group_errors": 274,
                      "hand_auc": 94.65663580246914,
                      "hand_pred_pct": 97.56944444444444,
                      "hand_to_other": 0,
                      "left_hits": 142,
                      "nll_group": 0.9786233036819093,
                      "nll_within": 0.4829212819221867,
                      "other_to_hand": 274,
                      "right_hits": 87,
                      "true_hand_direct": 79.51388888888889,
                      "within_auc": 92.84336419753086,
                      "within_blocked": 199,
                      "within_correct": 442,
                      "within_errors_saved": -59
                    },
                    "macro_f1_pct": 32.560587291146916,
                    "minimum_count_errors": 286,
                    "nll": 1.461544585604096,
                    "pairwise_auc": {
                      "0-1": 0.9465663580246914,
                      "0-2": 0.9288194444444444,
                      "0-3": 0.8113908179012346,
                      "1-2": 0.9057677469135802,
                      "1-3": 0.8054591049382716,
                      "2-3": 0.9103009259259259
                    },
                    "recall_pct": {
                      "0": 98.61111111111111,
                      "1": 60.416666666666664,
                      "2": 9.722222222222221,
                      "3": 0.0
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R": {
                    "brier": 0.6805934678084381,
                    "confusion": [
                      [
                        136,
                        8,
                        0,
                        0
                      ],
                      [
                        31,
                        111,
                        0,
                        2
                      ],
                      [
                        84,
                        46,
                        12,
                        2
                      ],
                      [
                        95,
                        42,
                        0,
                        7
                      ]
                    ],
                    "correct": 266,
                    "counts": [
                      346,
                      207,
                      12,
                      11
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 46.00694444444444,
                      "cross_errors_saved": -269,
                      "feet_tongue_direct": 82.29166666666667,
                      "foot_tongue_auc": 90.50443672839506,
                      "group_accuracy": 53.298611111111114,
                      "group_errors": 269,
                      "hand_auc": 94.7434413580247,
                      "hand_pred_pct": 96.00694444444444,
                      "hand_to_other": 2,
                      "left_hits": 136,
                      "nll_group": 0.9041978166527973,
                      "nll_within": 0.4062388523967081,
                      "other_to_hand": 267,
                      "right_hits": 111,
                      "true_hand_direct": 86.11111111111111,
                      "within_auc": 92.62393904320987,
                      "within_blocked": 219,
                      "within_correct": 485,
                      "within_errors_saved": -41
                    },
                    "macro_f1_pct": 35.79373519465685,
                    "minimum_count_errors": 265,
                    "nll": 1.3104366690495053,
                    "pairwise_auc": {
                      "0-1": 0.9474344135802469,
                      "0-2": 0.9239486882716049,
                      "0-3": 0.8169849537037037,
                      "1-2": 0.8952546296296297,
                      "1-3": 0.7858796296296297,
                      "2-3": 0.9050443672839507
                    },
                    "recall_pct": {
                      "0": 94.44444444444444,
                      "1": 77.08333333333333,
                      "2": 8.333333333333334,
                      "3": 4.861111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "T": {
                    "brier": 0.7171033908034086,
                    "confusion": [
                      [
                        139,
                        5,
                        0,
                        0
                      ],
                      [
                        57,
                        86,
                        1,
                        0
                      ],
                      [
                        114,
                        12,
                        18,
                        0
                      ],
                      [
                        126,
                        18,
                        0,
                        0
                      ]
                    ],
                    "correct": 243,
                    "counts": [
                      436,
                      121,
                      19,
                      0
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 46.701388888888886,
                      "cross_errors_saved": -271,
                      "feet_tongue_direct": 76.38888888888889,
                      "foot_tongue_auc": 91.44483024691358,
                      "group_accuracy": 52.951388888888886,
                      "group_errors": 271,
                      "hand_auc": 94.19367283950618,
                      "hand_pred_pct": 96.70138888888889,
                      "hand_to_other": 1,
                      "left_hits": 139,
                      "nll_group": 0.8930954370043457,
                      "nll_within": 0.46757982652187263,
                      "other_to_hand": 270,
                      "right_hits": 86,
                      "true_hand_direct": 78.47222222222223,
                      "within_auc": 92.81925154320987,
                      "within_blocked": 203,
                      "within_correct": 446,
                      "within_errors_saved": -62
                    },
                    "macro_f1_pct": 33.73064610766732,
                    "minimum_count_errors": 292,
                    "nll": 1.3606752635262183,
                    "pairwise_auc": {
                      "0-1": 0.9419367283950617,
                      "0-2": 0.9149787808641975,
                      "0-3": 0.7855420524691358,
                      "1-2": 0.9165219907407407,
                      "1-3": 0.8423996913580247,
                      "2-3": 0.9144483024691358
                    },
                    "recall_pct": {
                      "0": 96.52777777777777,
                      "1": 59.72222222222222,
                      "2": 12.5,
                      "3": 0.0
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed10-outer5": {
                  "C": {
                    "brier": 0.8448652255213706,
                    "confusion": [
                      [
                        36,
                        8,
                        40,
                        60
                      ],
                      [
                        7,
                        24,
                        52,
                        61
                      ],
                      [
                        2,
                        3,
                        95,
                        44
                      ],
                      [
                        9,
                        3,
                        28,
                        104
                      ]
                    ],
                    "correct": 259,
                    "counts": [
                      54,
                      38,
                      215,
                      269
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 34.02777777777778,
                      "cross_errors_saved": -230,
                      "feet_tongue_direct": 73.26388888888889,
                      "foot_tongue_auc": 78.97376543209876,
                      "group_accuracy": 60.06944444444444,
                      "group_errors": 230,
                      "hand_auc": 86.05806327160494,
                      "hand_pred_pct": 15.972222222222221,
                      "hand_to_other": 213,
                      "left_hits": 36,
                      "nll_group": 1.4963081351871201,
                      "nll_within": 0.6954587334887928,
                      "other_to_hand": 17,
                      "right_hits": 24,
                      "true_hand_direct": 79.16666666666667,
                      "within_auc": 82.51591435185185,
                      "within_blocked": 180,
                      "within_correct": 439,
                      "within_errors_saved": -87
                    },
                    "macro_f1_pct": 41.50631248738043,
                    "minimum_count_errors": 196,
                    "nll": 2.1917668686759133,
                    "pairwise_auc": {
                      "0-1": 0.8605806327160493,
                      "0-2": 0.8630401234567902,
                      "0-3": 0.8274016203703703,
                      "1-2": 0.8125,
                      "1-3": 0.7934992283950617,
                      "2-3": 0.7897376543209876
                    },
                    "recall_pct": {
                      "0": 25.0,
                      "1": 16.666666666666668,
                      "2": 65.97222222222223,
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
                    "brier": 0.8515009269101063,
                    "confusion": [
                      [
                        38,
                        7,
                        47,
                        52
                      ],
                      [
                        8,
                        19,
                        62,
                        55
                      ],
                      [
                        3,
                        2,
                        103,
                        36
                      ],
                      [
                        9,
                        2,
                        38,
                        95
                      ]
                    ],
                    "correct": 255,
                    "counts": [
                      58,
                      30,
                      250,
                      238
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 34.72222222222222,
                      "cross_errors_saved": -232,
                      "feet_tongue_direct": 73.26388888888889,
                      "foot_tongue_auc": 79.37403549382717,
                      "group_accuracy": 59.72222222222222,
                      "group_errors": 232,
                      "hand_auc": 85.31057098765432,
                      "hand_pred_pct": 15.277777777777779,
                      "hand_to_other": 216,
                      "left_hits": 38,
                      "nll_group": 1.504422244581087,
                      "nll_within": 0.6942221344982473,
                      "other_to_hand": 16,
                      "right_hits": 19,
                      "true_hand_direct": 79.16666666666667,
                      "within_auc": 82.34230324074075,
                      "within_blocked": 184,
                      "within_correct": 439,
                      "within_errors_saved": -89
                    },
                    "macro_f1_pct": 40.37133167267164,
                    "minimum_count_errors": 200,
                    "nll": 2.198644379079335,
                    "pairwise_auc": {
                      "0-1": 0.8531057098765432,
                      "0-2": 0.8625578703703703,
                      "0-3": 0.8299093364197531,
                      "1-2": 0.8137538580246914,
                      "1-3": 0.7893518518518519,
                      "2-3": 0.7937403549382716
                    },
                    "recall_pct": {
                      "0": 26.38888888888889,
                      "1": 13.194444444444445,
                      "2": 71.52777777777777,
                      "3": 65.97222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.8716374400725034,
                    "confusion": [
                      [
                        19,
                        8,
                        58,
                        59
                      ],
                      [
                        5,
                        16,
                        67,
                        56
                      ],
                      [
                        3,
                        2,
                        104,
                        35
                      ],
                      [
                        4,
                        2,
                        45,
                        93
                      ]
                    ],
                    "correct": 232,
                    "counts": [
                      31,
                      28,
                      274,
                      243
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 39.75694444444444,
                      "cross_errors_saved": -251,
                      "feet_tongue_direct": 69.79166666666667,
                      "foot_tongue_auc": 76.33101851851852,
                      "group_accuracy": 56.423611111111114,
                      "group_errors": 251,
                      "hand_auc": 87.21547067901234,
                      "hand_pred_pct": 10.243055555555555,
                      "hand_to_other": 240,
                      "left_hits": 19,
                      "nll_group": 1.5552136661457518,
                      "nll_within": 0.6442660550198133,
                      "other_to_hand": 11,
                      "right_hits": 16,
                      "true_hand_direct": 77.43055555555556,
                      "within_auc": 81.77324459876543,
                      "within_blocked": 192,
                      "within_correct": 424,
                      "within_errors_saved": -93
                    },
                    "macro_f1_pct": 34.5354294827979,
                    "minimum_count_errors": 229,
                    "nll": 2.199479721165565,
                    "pairwise_auc": {
                      "0-1": 0.8721547067901234,
                      "0-2": 0.8899016203703703,
                      "0-3": 0.8368055555555556,
                      "1-2": 0.8528645833333334,
                      "1-3": 0.8041570216049383,
                      "2-3": 0.7633101851851852
                    },
                    "recall_pct": {
                      "0": 13.194444444444445,
                      "1": 11.11111111111111,
                      "2": 72.22222222222223,
                      "3": 64.58333333333333
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R": {
                    "brier": 0.8666404745382201,
                    "confusion": [
                      [
                        31,
                        7,
                        44,
                        62
                      ],
                      [
                        5,
                        19,
                        53,
                        67
                      ],
                      [
                        4,
                        1,
                        89,
                        50
                      ],
                      [
                        7,
                        2,
                        29,
                        106
                      ]
                    ],
                    "correct": 245,
                    "counts": [
                      47,
                      29,
                      215,
                      285
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 36.80555555555556,
                      "cross_errors_saved": -240,
                      "feet_tongue_direct": 71.18055555555556,
                      "foot_tongue_auc": 78.97858796296296,
                      "group_accuracy": 58.333333333333336,
                      "group_errors": 240,
                      "hand_auc": 87.18171296296296,
                      "hand_pred_pct": 13.194444444444445,
                      "hand_to_other": 226,
                      "left_hits": 31,
                      "nll_group": 1.5358604757420058,
                      "nll_within": 0.6813961987112946,
                      "other_to_hand": 14,
                      "right_hits": 19,
                      "true_hand_direct": 78.47222222222223,
                      "within_auc": 83.08015046296296,
                      "within_blocked": 186,
                      "within_correct": 431,
                      "within_errors_saved": -91
                    },
                    "macro_f1_pct": 38.356368255641904,
                    "minimum_count_errors": 212,
                    "nll": 2.2172566744533007,
                    "pairwise_auc": {
                      "0-1": 0.8718171296296297,
                      "0-2": 0.8747588734567902,
                      "0-3": 0.8428819444444444,
                      "1-2": 0.8194444444444444,
                      "1-3": 0.8057966820987654,
                      "2-3": 0.7897858796296297
                    },
                    "recall_pct": {
                      "0": 21.52777777777778,
                      "1": 13.194444444444445,
                      "2": 61.80555555555556,
                      "3": 73.61111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "T": {
                    "brier": 0.9059614243942088,
                    "confusion": [
                      [
                        19,
                        4,
                        52,
                        69
                      ],
                      [
                        4,
                        12,
                        53,
                        75
                      ],
                      [
                        3,
                        2,
                        94,
                        45
                      ],
                      [
                        7,
                        1,
                        30,
                        106
                      ]
                    ],
                    "correct": 231,
                    "counts": [
                      33,
                      19,
                      229,
                      295
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 40.97222222222222,
                      "cross_errors_saved": -262,
                      "feet_tongue_direct": 70.83333333333333,
                      "foot_tongue_auc": 77.71026234567901,
                      "group_accuracy": 54.513888888888886,
                      "group_errors": 262,
                      "hand_auc": 85.40219907407408,
                      "hand_pred_pct": 9.027777777777779,
                      "hand_to_other": 249,
                      "left_hits": 19,
                      "nll_group": 1.8849937879978687,
                      "nll_within": 0.668044708223712,
                      "other_to_hand": 13,
                      "right_hits": 12,
                      "true_hand_direct": 77.77777777777777,
                      "within_auc": 81.55623070987654,
                      "within_blocked": 197,
                      "within_correct": 428,
                      "within_errors_saved": -83
                    },
                    "macro_f1_pct": 33.721642365036175,
                    "minimum_count_errors": 236,
                    "nll": 2.55303849622158,
                    "pairwise_auc": {
                      "0-1": 0.8540219907407407,
                      "0-2": 0.8899980709876543,
                      "0-3": 0.8317418981481481,
                      "1-2": 0.822289737654321,
                      "1-3": 0.7826967592592593,
                      "2-3": 0.7771026234567902
                    },
                    "recall_pct": {
                      "0": 13.194444444444445,
                      "1": 8.333333333333334,
                      "2": 65.27777777777777,
                      "3": 73.61111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed10-outer6": {
                  "C": {
                    "brier": 0.45948261021766057,
                    "confusion": [
                      [
                        124,
                        5,
                        10,
                        5
                      ],
                      [
                        20,
                        100,
                        7,
                        17
                      ],
                      [
                        39,
                        24,
                        77,
                        4
                      ],
                      [
                        28,
                        21,
                        11,
                        84
                      ]
                    ],
                    "correct": 385,
                    "counts": [
                      211,
                      150,
                      105,
                      110
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 12.67361111111111,
                      "cross_errors_saved": -151,
                      "feet_tongue_direct": 85.41666666666667,
                      "foot_tongue_auc": 94.70486111111111,
                      "group_accuracy": 73.78472222222223,
                      "group_errors": 151,
                      "hand_auc": 95.62596450617283,
                      "hand_pred_pct": 62.673611111111114,
                      "hand_to_other": 39,
                      "left_hits": 124,
                      "nll_group": 0.5346792485812926,
                      "nll_within": 0.3181648147115444,
                      "other_to_hand": 112,
                      "right_hits": 100,
                      "true_hand_direct": 88.54166666666667,
                      "within_auc": 95.16541280864197,
                      "within_blocked": 116,
                      "within_correct": 501,
                      "within_errors_saved": -40
                    },
                    "macro_f1_pct": 66.46887191390718,
                    "minimum_count_errors": 73,
                    "nll": 0.8528440632928371,
                    "pairwise_auc": {
                      "0-1": 0.9562596450617284,
                      "0-2": 0.8966049382716049,
                      "0-3": 0.9286747685185185,
                      "1-2": 0.923852237654321,
                      "1-3": 0.8816068672839507,
                      "2-3": 0.9470486111111112
                    },
                    "recall_pct": {
                      "0": 86.11111111111111,
                      "1": 69.44444444444444,
                      "2": 53.47222222222222,
                      "3": 58.333333333333336
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.4583454472173669,
                    "confusion": [
                      [
                        120,
                        8,
                        9,
                        7
                      ],
                      [
                        14,
                        108,
                        5,
                        17
                      ],
                      [
                        36,
                        27,
                        75,
                        6
                      ],
                      [
                        25,
                        24,
                        4,
                        91
                      ]
                    ],
                    "correct": 394,
                    "counts": [
                      195,
                      167,
                      93,
                      121
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 12.847222222222221,
                      "cross_errors_saved": -150,
                      "feet_tongue_direct": 86.80555555555556,
                      "foot_tongue_auc": 94.64699074074075,
                      "group_accuracy": 73.95833333333333,
                      "group_errors": 150,
                      "hand_auc": 94.65181327160494,
                      "hand_pred_pct": 62.84722222222222,
                      "hand_to_other": 38,
                      "left_hits": 120,
                      "nll_group": 0.5345229398227982,
                      "nll_within": 0.3243347711162491,
                      "other_to_hand": 112,
                      "right_hits": 108,
                      "true_hand_direct": 89.23611111111111,
                      "within_auc": 94.64940200617283,
                      "within_blocked": 113,
                      "within_correct": 507,
                      "within_errors_saved": -32
                    },
                    "macro_f1_pct": 68.05505522657603,
                    "minimum_count_errors": 74,
                    "nll": 0.8588577109390473,
                    "pairwise_auc": {
                      "0-1": 0.9465181327160493,
                      "0-2": 0.8956886574074074,
                      "0-3": 0.9232253086419753,
                      "1-2": 0.9234664351851852,
                      "1-3": 0.8777006172839507,
                      "2-3": 0.9464699074074074
                    },
                    "recall_pct": {
                      "0": 83.33333333333333,
                      "1": 75.0,
                      "2": 52.083333333333336,
                      "3": 63.19444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.5332167803423232,
                    "confusion": [
                      [
                        124,
                        11,
                        7,
                        2
                      ],
                      [
                        25,
                        112,
                        3,
                        4
                      ],
                      [
                        58,
                        29,
                        56,
                        1
                      ],
                      [
                        52,
                        29,
                        8,
                        55
                      ]
                    ],
                    "correct": 347,
                    "counts": [
                      259,
                      181,
                      74,
                      62
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 26.38888888888889,
                      "cross_errors_saved": -184,
                      "feet_tongue_direct": 85.06944444444444,
                      "foot_tongue_auc": 93.20505401234568,
                      "group_accuracy": 68.05555555555556,
                      "group_errors": 184,
                      "hand_auc": 94.65181327160494,
                      "hand_pred_pct": 76.38888888888889,
                      "hand_to_other": 16,
                      "left_hits": 124,
                      "nll_group": 0.6252994414794555,
                      "nll_within": 0.367331750777099,
                      "other_to_hand": 168,
                      "right_hits": 112,
                      "true_hand_direct": 86.80555555555556,
                      "within_auc": 93.9284336419753,
                      "within_blocked": 148,
                      "within_correct": 495,
                      "within_errors_saved": -45
                    },
                    "macro_f1_pct": 58.808935875739124,
                    "minimum_count_errors": 152,
                    "nll": 0.9926311922565545,
                    "pairwise_auc": {
                      "0-1": 0.9465181327160493,
                      "0-2": 0.8423996913580247,
                      "0-3": 0.9006076388888888,
                      "1-2": 0.8810281635802469,
                      "1-3": 0.9105902777777778,
                      "2-3": 0.9320505401234568
                    },
                    "recall_pct": {
                      "0": 86.11111111111111,
                      "1": 77.77777777777777,
                      "2": 38.888888888888886,
                      "3": 38.19444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R": {
                    "brier": 0.46528697919045775,
                    "confusion": [
                      [
                        127,
                        6,
                        8,
                        3
                      ],
                      [
                        25,
                        102,
                        6,
                        11
                      ],
                      [
                        41,
                        16,
                        82,
                        5
                      ],
                      [
                        41,
                        24,
                        9,
                        70
                      ]
                    ],
                    "correct": 381,
                    "counts": [
                      234,
                      148,
                      105,
                      89
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 16.319444444444443,
                      "cross_errors_saved": -150,
                      "feet_tongue_direct": 84.72222222222223,
                      "foot_tongue_auc": 93.90432098765432,
                      "group_accuracy": 73.95833333333333,
                      "group_errors": 150,
                      "hand_auc": 96.43132716049382,
                      "hand_pred_pct": 66.31944444444444,
                      "hand_to_other": 28,
                      "left_hits": 127,
                      "nll_group": 0.543741569605383,
                      "nll_within": 0.32332170885363226,
                      "other_to_hand": 122,
                      "right_hits": 102,
                      "true_hand_direct": 87.15277777777777,
                      "within_auc": 95.16782407407408,
                      "within_blocked": 114,
                      "within_correct": 495,
                      "within_errors_saved": -45
                    },
                    "macro_f1_pct": 65.75201790488241,
                    "minimum_count_errors": 94,
                    "nll": 0.8670632784590152,
                    "pairwise_auc": {
                      "0-1": 0.9643132716049383,
                      "0-2": 0.8973283179012346,
                      "0-3": 0.9317611882716049,
                      "1-2": 0.9337384259259259,
                      "1-3": 0.9057195216049383,
                      "2-3": 0.9390432098765432
                    },
                    "recall_pct": {
                      "0": 88.19444444444444,
                      "1": 70.83333333333333,
                      "2": 56.94444444444444,
                      "3": 48.611111111111114
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "T": {
                    "brier": 0.49279641437373933,
                    "confusion": [
                      [
                        111,
                        19,
                        10,
                        4
                      ],
                      [
                        10,
                        126,
                        6,
                        2
                      ],
                      [
                        43,
                        28,
                        70,
                        3
                      ],
                      [
                        31,
                        31,
                        11,
                        71
                      ]
                    ],
                    "correct": 378,
                    "counts": [
                      195,
                      204,
                      97,
                      80
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 19.270833333333332,
                      "cross_errors_saved": -155,
                      "feet_tongue_direct": 84.375,
                      "foot_tongue_auc": 93.9429012345679,
                      "group_accuracy": 73.09027777777777,
                      "group_errors": 155,
                      "hand_auc": 93.31597222222223,
                      "hand_pred_pct": 69.27083333333333,
                      "hand_to_other": 22,
                      "left_hits": 111,
                      "nll_group": 0.5528525852270126,
                      "nll_within": 0.36278751735362685,
                      "other_to_hand": 133,
                      "right_hits": 126,
                      "true_hand_direct": 87.15277777777777,
                      "within_auc": 93.62943672839506,
                      "within_blocked": 116,
                      "within_correct": 494,
                      "within_errors_saved": -43
                    },
                    "macro_f1_pct": 64.84616555426905,
                    "minimum_count_errors": 111,
                    "nll": 0.9156401025806394,
                    "pairwise_auc": {
                      "0-1": 0.9331597222222222,
                      "0-2": 0.8615451388888888,
                      "0-3": 0.9087094907407407,
                      "1-2": 0.9118441358024691,
                      "1-3": 0.9326774691358025,
                      "2-3": 0.939429012345679
                    },
                    "recall_pct": {
                      "0": 77.08333333333333,
                      "1": 87.5,
                      "2": 48.611111111111114,
                      "3": 49.30555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed10-outer7": {
                  "C": {
                    "brier": 0.39664999760909603,
                    "confusion": [
                      [
                        99,
                        11,
                        12,
                        22
                      ],
                      [
                        2,
                        118,
                        7,
                        17
                      ],
                      [
                        7,
                        34,
                        74,
                        29
                      ],
                      [
                        2,
                        9,
                        10,
                        123
                      ]
                    ],
                    "correct": 414,
                    "counts": [
                      110,
                      172,
                      103,
                      191
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.0416666666666667,
                      "cross_errors_saved": -110,
                      "feet_tongue_direct": 82.98611111111111,
                      "foot_tongue_auc": 93.47029320987654,
                      "group_accuracy": 80.90277777777777,
                      "group_errors": 110,
                      "hand_auc": 97.94560185185185,
                      "hand_pred_pct": 48.958333333333336,
                      "hand_to_other": 58,
                      "left_hits": 99,
                      "nll_group": 0.4283149477042606,
                      "nll_within": 0.3144748193675585,
                      "other_to_hand": 52,
                      "right_hits": 118,
                      "true_hand_direct": 90.625,
                      "within_auc": 95.7079475308642,
                      "within_blocked": 86,
                      "within_correct": 500,
                      "within_errors_saved": -52
                    },
                    "macro_f1_pct": 71.49704109257145,
                    "minimum_count_errors": 75,
                    "nll": 0.7427897670718191,
                    "pairwise_auc": {
                      "0-1": 0.9794560185185185,
                      "0-2": 0.9274691358024691,
                      "0-3": 0.9727527006172839,
                      "1-2": 0.9293499228395061,
                      "1-3": 0.9555362654320988,
                      "2-3": 0.9347029320987654
                    },
                    "recall_pct": {
                      "0": 68.75,
                      "1": 81.94444444444444,
                      "2": 51.388888888888886,
                      "3": 85.41666666666667
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.3956334720044784,
                    "confusion": [
                      [
                        86,
                        9,
                        27,
                        22
                      ],
                      [
                        2,
                        113,
                        9,
                        20
                      ],
                      [
                        6,
                        31,
                        83,
                        24
                      ],
                      [
                        0,
                        10,
                        12,
                        122
                      ]
                    ],
                    "correct": 404,
                    "counts": [
                      94,
                      163,
                      131,
                      188
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.381944444444445,
                      "cross_errors_saved": -125,
                      "feet_tongue_direct": 85.76388888888889,
                      "foot_tongue_auc": 93.44135802469135,
                      "group_accuracy": 78.29861111111111,
                      "group_errors": 125,
                      "hand_auc": 97.6707175925926,
                      "hand_pred_pct": 44.61805555555556,
                      "hand_to_other": 78,
                      "left_hits": 86,
                      "nll_group": 0.44351671653811287,
                      "nll_within": 0.3093907922528849,
                      "other_to_hand": 47,
                      "right_hits": 113,
                      "true_hand_direct": 89.58333333333333,
                      "within_auc": 95.55603780864197,
                      "within_blocked": 101,
                      "within_correct": 505,
                      "within_errors_saved": -47
                    },
                    "macro_f1_pct": 69.93553875235727,
                    "minimum_count_errors": 63,
                    "nll": 0.7529075087909978,
                    "pairwise_auc": {
                      "0-1": 0.9767071759259259,
                      "0-2": 0.9245273919753086,
                      "0-3": 0.97265625,
                      "1-2": 0.9246238425925926,
                      "1-3": 0.9496527777777778,
                      "2-3": 0.9344135802469136
                    },
                    "recall_pct": {
                      "0": 59.72222222222222,
                      "1": 78.47222222222223,
                      "2": 57.638888888888886,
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
                    "brier": 0.3927409220613176,
                    "confusion": [
                      [
                        92,
                        11,
                        16,
                        25
                      ],
                      [
                        0,
                        119,
                        4,
                        21
                      ],
                      [
                        3,
                        38,
                        78,
                        25
                      ],
                      [
                        0,
                        10,
                        6,
                        128
                      ]
                    ],
                    "correct": 417,
                    "counts": [
                      95,
                      178,
                      104,
                      199
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.6041666666666665,
                      "cross_errors_saved": -117,
                      "feet_tongue_direct": 85.76388888888889,
                      "foot_tongue_auc": 94.28530092592592,
                      "group_accuracy": 79.6875,
                      "group_errors": 117,
                      "hand_auc": 98.10956790123457,
                      "hand_pred_pct": 47.395833333333336,
                      "hand_to_other": 66,
                      "left_hits": 92,
                      "nll_group": 0.4388388216656682,
                      "nll_within": 0.2992286783834992,
                      "other_to_hand": 51,
                      "right_hits": 119,
                      "true_hand_direct": 90.625,
                      "within_auc": 96.19743441358025,
                      "within_blocked": 91,
                      "within_correct": 508,
                      "within_errors_saved": -42
                    },
                    "macro_f1_pct": 72.10982137414419,
                    "minimum_count_errors": 89,
                    "nll": 0.7380675000491674,
                    "pairwise_auc": {
                      "0-1": 0.9810956790123457,
                      "0-2": 0.9298321759259259,
                      "0-3": 0.9723186728395061,
                      "1-2": 0.9360532407407407,
                      "1-3": 0.9608410493827161,
                      "2-3": 0.9428530092592593
                    },
                    "recall_pct": {
                      "0": 63.888888888888886,
                      "1": 82.63888888888889,
                      "2": 54.166666666666664,
                      "3": 88.88888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R": {
                    "brier": 0.40472503578342844,
                    "confusion": [
                      [
                        92,
                        10,
                        15,
                        27
                      ],
                      [
                        1,
                        111,
                        10,
                        22
                      ],
                      [
                        8,
                        34,
                        78,
                        24
                      ],
                      [
                        1,
                        9,
                        10,
                        124
                      ]
                    ],
                    "correct": 405,
                    "counts": [
                      102,
                      164,
                      113,
                      197
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.8194444444444446,
                      "cross_errors_saved": -126,
                      "feet_tongue_direct": 83.68055555555556,
                      "foot_tongue_auc": 92.15374228395062,
                      "group_accuracy": 78.125,
                      "group_errors": 126,
                      "hand_auc": 97.50192901234568,
                      "hand_pred_pct": 46.18055555555556,
                      "hand_to_other": 74,
                      "left_hits": 92,
                      "nll_group": 0.4344078333775176,
                      "nll_within": 0.3181379960143911,
                      "other_to_hand": 52,
                      "right_hits": 111,
                      "true_hand_direct": 90.97222222222223,
                      "within_auc": 94.82783564814815,
                      "within_blocked": 98,
                      "within_correct": 503,
                      "within_errors_saved": -45
                    },
                    "macro_f1_pct": 70.07558296943321,
                    "minimum_count_errors": 73,
                    "nll": 0.7525458293919086,
                    "pairwise_auc": {
                      "0-1": 0.9750192901234568,
                      "0-2": 0.9261188271604939,
                      "0-3": 0.9746817129629629,
                      "1-2": 0.9146412037037037,
                      "1-3": 0.9562596450617284,
                      "2-3": 0.9215374228395061
                    },
                    "recall_pct": {
                      "0": 63.888888888888886,
                      "1": 77.08333333333333,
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
                  "T": {
                    "brier": 0.375389083923784,
                    "confusion": [
                      [
                        107,
                        9,
                        13,
                        15
                      ],
                      [
                        1,
                        127,
                        3,
                        13
                      ],
                      [
                        12,
                        43,
                        69,
                        20
                      ],
                      [
                        2,
                        19,
                        6,
                        117
                      ]
                    ],
                    "correct": 420,
                    "counts": [
                      122,
                      198,
                      91,
                      165
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.555555555555555,
                      "cross_errors_saved": -120,
                      "feet_tongue_direct": 86.80555555555556,
                      "foot_tongue_auc": 94.90258487654322,
                      "group_accuracy": 79.16666666666667,
                      "group_errors": 120,
                      "hand_auc": 97.95524691358025,
                      "hand_pred_pct": 55.55555555555556,
                      "hand_to_other": 44,
                      "left_hits": 107,
                      "nll_group": 0.4332424515989906,
                      "nll_within": 0.2830168136072223,
                      "other_to_hand": 76,
                      "right_hits": 127,
                      "true_hand_direct": 92.36111111111111,
                      "within_auc": 96.42891589506173,
                      "within_blocked": 96,
                      "within_correct": 516,
                      "within_errors_saved": -36
                    },
                    "macro_f1_pct": 72.29292331565676,
                    "minimum_count_errors": 75,
                    "nll": 0.716259265206213,
                    "pairwise_auc": {
                      "0-1": 0.9795524691358025,
                      "0-2": 0.9149787808641975,
                      "0-3": 0.9729938271604939,
                      "1-2": 0.9508101851851852,
                      "1-3": 0.9510513117283951,
                      "2-3": 0.9490258487654321
                    },
                    "recall_pct": {
                      "0": 74.30555555555556,
                      "1": 88.19444444444444,
                      "2": 47.916666666666664,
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
                "seed10-outer8": {
                  "C": {
                    "brier": 0.5667964673015132,
                    "confusion": [
                      [
                        84,
                        52,
                        6,
                        2
                      ],
                      [
                        2,
                        86,
                        30,
                        26
                      ],
                      [
                        7,
                        26,
                        69,
                        42
                      ],
                      [
                        3,
                        2,
                        17,
                        122
                      ]
                    ],
                    "correct": 361,
                    "counts": [
                      96,
                      166,
                      122,
                      192
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.513888888888889,
                      "cross_errors_saved": -102,
                      "feet_tongue_direct": 75.69444444444444,
                      "foot_tongue_auc": 85.45524691358025,
                      "group_accuracy": 82.29166666666667,
                      "group_errors": 102,
                      "hand_auc": 90.72145061728395,
                      "hand_pred_pct": 45.486111111111114,
                      "hand_to_other": 64,
                      "left_hits": 84,
                      "nll_group": 0.6037154665460098,
                      "nll_within": 0.6045071103218953,
                      "other_to_hand": 38,
                      "right_hits": 86,
                      "true_hand_direct": 77.08333333333333,
                      "within_auc": 88.0883487654321,
                      "within_blocked": 79,
                      "within_correct": 440,
                      "within_errors_saved": -113
                    },
                    "macro_f1_pct": 62.495654458727465,
                    "minimum_count_errors": 70,
                    "nll": 1.208222576867905,
                    "pairwise_auc": {
                      "0-1": 0.9072145061728395,
                      "0-2": 0.9554398148148148,
                      "0-3": 0.9977334104938271,
                      "1-2": 0.7917631172839507,
                      "1-3": 0.941358024691358,
                      "2-3": 0.8545524691358025
                    },
                    "recall_pct": {
                      "0": 58.333333333333336,
                      "1": 59.72222222222222,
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
                    "brier": 0.5453439065820991,
                    "confusion": [
                      [
                        92,
                        46,
                        5,
                        1
                      ],
                      [
                        2,
                        85,
                        46,
                        11
                      ],
                      [
                        12,
                        28,
                        79,
                        25
                      ],
                      [
                        5,
                        5,
                        31,
                        103
                      ]
                    ],
                    "correct": 359,
                    "counts": [
                      111,
                      164,
                      161,
                      140
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.2569444444444446,
                      "cross_errors_saved": -113,
                      "feet_tongue_direct": 75.34722222222223,
                      "foot_tongue_auc": 85.40702160493827,
                      "group_accuracy": 80.38194444444444,
                      "group_errors": 113,
                      "hand_auc": 90.87094907407408,
                      "hand_pred_pct": 47.74305555555556,
                      "hand_to_other": 63,
                      "left_hits": 92,
                      "nll_group": 0.5963296321180968,
                      "nll_within": 0.5636500233430733,
                      "other_to_hand": 50,
                      "right_hits": 85,
                      "true_hand_direct": 78.81944444444444,
                      "within_auc": 88.13898533950618,
                      "within_blocked": 85,
                      "within_correct": 444,
                      "within_errors_saved": -104
                    },
                    "macro_f1_pct": 62.92253947400837,
                    "minimum_count_errors": 37,
                    "nll": 1.1599796554611699,
                    "pairwise_auc": {
                      "0-1": 0.9087094907407407,
                      "0-2": 0.9613715277777778,
                      "0-3": 0.9958043981481481,
                      "1-2": 0.794945987654321,
                      "1-3": 0.9405864197530864,
                      "2-3": 0.8540702160493827
                    },
                    "recall_pct": {
                      "0": 63.888888888888886,
                      "1": 59.02777777777778,
                      "2": 54.861111111111114,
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
                    "brier": 0.5046557537706717,
                    "confusion": [
                      [
                        99,
                        40,
                        4,
                        1
                      ],
                      [
                        3,
                        83,
                        41,
                        17
                      ],
                      [
                        11,
                        24,
                        87,
                        22
                      ],
                      [
                        5,
                        2,
                        21,
                        116
                      ]
                    ],
                    "correct": 385,
                    "counts": [
                      118,
                      149,
                      153,
                      156
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.6458333333333335,
                      "cross_errors_saved": -105,
                      "feet_tongue_direct": 82.98611111111111,
                      "foot_tongue_auc": 88.69116512345678,
                      "group_accuracy": 81.77083333333333,
                      "group_errors": 105,
                      "hand_auc": 90.84683641975309,
                      "hand_pred_pct": 46.354166666666664,
                      "hand_to_other": 63,
                      "left_hits": 99,
                      "nll_group": 0.6057727271073019,
                      "nll_within": 0.5230184280948692,
                      "other_to_hand": 42,
                      "right_hits": 83,
                      "true_hand_direct": 79.86111111111111,
                      "within_auc": 89.76900077160494,
                      "within_blocked": 84,
                      "within_correct": 469,
                      "within_errors_saved": -86
                    },
                    "macro_f1_pct": 67.03675027638761,
                    "minimum_count_errors": 26,
                    "nll": 1.1287911552021712,
                    "pairwise_auc": {
                      "0-1": 0.9084683641975309,
                      "0-2": 0.9714023919753086,
                      "0-3": 0.996141975308642,
                      "1-2": 0.830102237654321,
                      "1-3": 0.9432388117283951,
                      "2-3": 0.8869116512345679
                    },
                    "recall_pct": {
                      "0": 68.75,
                      "1": 57.638888888888886,
                      "2": 60.416666666666664,
                      "3": 80.55555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R": {
                    "brier": 0.5580458441222163,
                    "confusion": [
                      [
                        90,
                        44,
                        9,
                        1
                      ],
                      [
                        3,
                        81,
                        36,
                        24
                      ],
                      [
                        9,
                        25,
                        75,
                        35
                      ],
                      [
                        3,
                        2,
                        27,
                        112
                      ]
                    ],
                    "correct": 358,
                    "counts": [
                      105,
                      152,
                      147,
                      172
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.381944444444445,
                      "cross_errors_saved": -109,
                      "feet_tongue_direct": 74.65277777777777,
                      "foot_tongue_auc": 85.83140432098766,
                      "group_accuracy": 81.07638888888889,
                      "group_errors": 109,
                      "hand_auc": 91.0300925925926,
                      "hand_pred_pct": 44.61805555555556,
                      "hand_to_other": 70,
                      "left_hits": 90,
                      "nll_group": 0.6394095985899636,
                      "nll_within": 0.5795984180898937,
                      "other_to_hand": 39,
                      "right_hits": 81,
                      "true_hand_direct": 78.81944444444444,
                      "within_auc": 88.43074845679013,
                      "within_blocked": 84,
                      "within_correct": 442,
                      "within_errors_saved": -109
                    },
                    "macro_f1_pct": 62.36283851454504,
                    "minimum_count_errors": 39,
                    "nll": 1.2190080166798571,
                    "pairwise_auc": {
                      "0-1": 0.9103009259259259,
                      "0-2": 0.9617573302469136,
                      "0-3": 0.9977334104938271,
                      "1-2": 0.7971643518518519,
                      "1-3": 0.9437210648148148,
                      "2-3": 0.8583140432098766
                    },
                    "recall_pct": {
                      "0": 62.5,
                      "1": 56.25,
                      "2": 52.083333333333336,
                      "3": 77.77777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "T": {
                    "brier": 0.516834817162183,
                    "confusion": [
                      [
                        91,
                        48,
                        4,
                        1
                      ],
                      [
                        2,
                        91,
                        31,
                        20
                      ],
                      [
                        14,
                        23,
                        81,
                        26
                      ],
                      [
                        5,
                        2,
                        18,
                        119
                      ]
                    ],
                    "correct": 382,
                    "counts": [
                      112,
                      164,
                      134,
                      166
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.0833333333333335,
                      "cross_errors_saved": -100,
                      "feet_tongue_direct": 81.94444444444444,
                      "foot_tongue_auc": 89.47241512345678,
                      "group_accuracy": 82.63888888888889,
                      "group_errors": 100,
                      "hand_auc": 89.6604938271605,
                      "hand_pred_pct": 47.916666666666664,
                      "hand_to_other": 56,
                      "left_hits": 91,
                      "nll_group": 0.6284020594503168,
                      "nll_within": 0.5839408489975653,
                      "other_to_hand": 44,
                      "right_hits": 91,
                      "true_hand_direct": 77.08333333333333,
                      "within_auc": 89.56645447530865,
                      "within_blocked": 76,
                      "within_correct": 458,
                      "within_errors_saved": -94
                    },
                    "macro_f1_pct": 66.30805848356505,
                    "minimum_count_errors": 42,
                    "nll": 1.212342908447882,
                    "pairwise_auc": {
                      "0-1": 0.8966049382716049,
                      "0-2": 0.9722704475308642,
                      "0-3": 0.996141975308642,
                      "1-2": 0.8306327160493827,
                      "1-3": 0.9365354938271605,
                      "2-3": 0.8947241512345679
                    },
                    "recall_pct": {
                      "0": 63.19444444444444,
                      "1": 63.19444444444444,
                      "2": 56.25,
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
                "seed11-outer0": {
                  "C": {
                    "brier": 0.5021594468450759,
                    "confusion": [
                      [
                        94,
                        16,
                        27,
                        7
                      ],
                      [
                        33,
                        94,
                        14,
                        3
                      ],
                      [
                        7,
                        7,
                        106,
                        24
                      ],
                      [
                        13,
                        2,
                        54,
                        75
                      ]
                    ],
                    "correct": 369,
                    "counts": [
                      147,
                      119,
                      201,
                      109
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.8194444444444446,
                      "cross_errors_saved": -80,
                      "feet_tongue_direct": 70.48611111111111,
                      "foot_tongue_auc": 78.04301697530865,
                      "group_accuracy": 86.11111111111111,
                      "group_errors": 80,
                      "hand_auc": 84.40875771604938,
                      "hand_pred_pct": 46.18055555555556,
                      "hand_to_other": 51,
                      "left_hits": 94,
                      "nll_group": 0.3299203633580758,
                      "nll_within": 0.568959852975013,
                      "other_to_hand": 29,
                      "right_hits": 94,
                      "true_hand_direct": 76.04166666666667,
                      "within_auc": 81.22588734567901,
                      "within_blocked": 53,
                      "within_correct": 422,
                      "within_errors_saved": -127
                    },
                    "macro_f1_pct": 64.20637841053247,
                    "minimum_count_errors": 60,
                    "nll": 0.8988802163330887,
                    "pairwise_auc": {
                      "0-1": 0.8440875771604939,
                      "0-2": 0.9439621913580247,
                      "0-3": 0.9370659722222222,
                      "1-2": 0.9583333333333334,
                      "1-3": 0.9782021604938271,
                      "2-3": 0.7804301697530864
                    },
                    "recall_pct": {
                      "0": 65.27777777777777,
                      "1": 65.27777777777777,
                      "2": 73.61111111111111,
                      "3": 52.083333333333336
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.4926334753955552,
                    "confusion": [
                      [
                        85,
                        29,
                        22,
                        8
                      ],
                      [
                        23,
                        107,
                        11,
                        3
                      ],
                      [
                        6,
                        10,
                        103,
                        25
                      ],
                      [
                        11,
                        5,
                        55,
                        73
                      ]
                    ],
                    "correct": 368,
                    "counts": [
                      125,
                      151,
                      191,
                      109
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.0833333333333335,
                      "cross_errors_saved": -76,
                      "feet_tongue_direct": 70.48611111111111,
                      "foot_tongue_auc": 78.41917438271605,
                      "group_accuracy": 86.80555555555556,
                      "group_errors": 76,
                      "hand_auc": 84.51485339506173,
                      "hand_pred_pct": 47.916666666666664,
                      "hand_to_other": 44,
                      "left_hits": 85,
                      "nll_group": 0.31910386680606967,
                      "nll_within": 0.572612067318397,
                      "other_to_hand": 32,
                      "right_hits": 107,
                      "true_hand_direct": 76.04166666666667,
                      "within_auc": 81.46701388888889,
                      "within_blocked": 54,
                      "within_correct": 422,
                      "within_errors_saved": -132
                    },
                    "macro_f1_pct": 63.734861524629125,
                    "minimum_count_errors": 54,
                    "nll": 0.8917159341244667,
                    "pairwise_auc": {
                      "0-1": 0.8451485339506173,
                      "0-2": 0.9506655092592593,
                      "0-3": 0.9360050154320988,
                      "1-2": 0.9619984567901234,
                      "1-3": 0.9714506172839507,
                      "2-3": 0.7841917438271605
                    },
                    "recall_pct": {
                      "0": 59.02777777777778,
                      "1": 74.30555555555556,
                      "2": 71.52777777777777,
                      "3": 50.69444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.460121936136814,
                    "confusion": [
                      [
                        113,
                        15,
                        12,
                        4
                      ],
                      [
                        34,
                        100,
                        8,
                        2
                      ],
                      [
                        10,
                        9,
                        94,
                        31
                      ],
                      [
                        16,
                        2,
                        37,
                        89
                      ]
                    ],
                    "correct": 396,
                    "counts": [
                      173,
                      126,
                      151,
                      126
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.9097222222222223,
                      "cross_errors_saved": -63,
                      "feet_tongue_direct": 72.56944444444444,
                      "foot_tongue_auc": 78.99787808641975,
                      "group_accuracy": 89.0625,
                      "group_errors": 63,
                      "hand_auc": 89.86304012345678,
                      "hand_pred_pct": 51.90972222222222,
                      "hand_to_other": 26,
                      "left_hits": 113,
                      "nll_group": 0.33846632059341475,
                      "nll_within": 0.5034199764309624,
                      "other_to_hand": 37,
                      "right_hits": 100,
                      "true_hand_direct": 80.55555555555556,
                      "within_auc": 84.43045910493827,
                      "within_blocked": 45,
                      "within_correct": 441,
                      "within_errors_saved": -117
                    },
                    "macro_f1_pct": 68.75554723841095,
                    "minimum_count_errors": 36,
                    "nll": 0.841886297024377,
                    "pairwise_auc": {
                      "0-1": 0.8986304012345679,
                      "0-2": 0.9590567129629629,
                      "0-3": 0.939429012345679,
                      "1-2": 0.9616608796296297,
                      "1-3": 0.9791666666666666,
                      "2-3": 0.7899787808641975
                    },
                    "recall_pct": {
                      "0": 78.47222222222223,
                      "1": 69.44444444444444,
                      "2": 65.27777777777777,
                      "3": 61.80555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R": {
                    "brier": 0.4902101671663317,
                    "confusion": [
                      [
                        101,
                        14,
                        20,
                        9
                      ],
                      [
                        41,
                        84,
                        10,
                        9
                      ],
                      [
                        5,
                        5,
                        107,
                        27
                      ],
                      [
                        9,
                        2,
                        56,
                        77
                      ]
                    ],
                    "correct": 369,
                    "counts": [
                      156,
                      105,
                      193,
                      122
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.6875,
                      "cross_errors_saved": -69,
                      "feet_tongue_direct": 69.44444444444444,
                      "foot_tongue_auc": 78.78086419753086,
                      "group_accuracy": 88.02083333333333,
                      "group_errors": 69,
                      "hand_auc": 86.53067129629629,
                      "hand_pred_pct": 45.3125,
                      "hand_to_other": 48,
                      "left_hits": 101,
                      "nll_group": 0.3274053085106953,
                      "nll_within": 0.5827224464268207,
                      "other_to_hand": 21,
                      "right_hits": 84,
                      "true_hand_direct": 76.38888888888889,
                      "within_auc": 82.65576774691358,
                      "within_blocked": 51,
                      "within_correct": 420,
                      "within_errors_saved": -138
                    },
                    "macro_f1_pct": 64.04985834325902,
                    "minimum_count_errors": 61,
                    "nll": 0.910127754937516,
                    "pairwise_auc": {
                      "0-1": 0.8653067129629629,
                      "0-2": 0.9555844907407407,
                      "0-3": 0.9342206790123457,
                      "1-2": 0.9624324845679012,
                      "1-3": 0.9602623456790124,
                      "2-3": 0.7878086419753086
                    },
                    "recall_pct": {
                      "0": 70.13888888888889,
                      "1": 58.333333333333336,
                      "2": 74.30555555555556,
                      "3": 53.47222222222222
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "T": {
                    "brier": 0.47474950162807045,
                    "confusion": [
                      [
                        103,
                        22,
                        15,
                        4
                      ],
                      [
                        40,
                        97,
                        7,
                        0
                      ],
                      [
                        9,
                        10,
                        102,
                        23
                      ],
                      [
                        13,
                        4,
                        47,
                        80
                      ]
                    ],
                    "correct": 382,
                    "counts": [
                      165,
                      133,
                      171,
                      107
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.7361111111111112,
                      "cross_errors_saved": -62,
                      "feet_tongue_direct": 71.18055555555556,
                      "foot_tongue_auc": 78.47704475308642,
                      "group_accuracy": 89.23611111111111,
                      "group_errors": 62,
                      "hand_auc": 87.5,
                      "hand_pred_pct": 51.736111111111114,
                      "hand_to_other": 26,
                      "left_hits": 103,
                      "nll_group": 0.33860167821958376,
                      "nll_within": 0.5246986522845155,
                      "other_to_hand": 36,
                      "right_hits": 97,
                      "true_hand_direct": 75.34722222222223,
                      "within_auc": 82.98852237654322,
                      "within_blocked": 40,
                      "within_correct": 422,
                      "within_errors_saved": -132
                    },
                    "macro_f1_pct": 66.30242310798066,
                    "minimum_count_errors": 48,
                    "nll": 0.8633003305040993,
                    "pairwise_auc": {
                      "0-1": 0.875,
                      "0-2": 0.9591531635802469,
                      "0-3": 0.9387538580246914,
                      "1-2": 0.9499903549382716,
                      "1-3": 0.9801793981481481,
                      "2-3": 0.7847704475308642
                    },
                    "recall_pct": {
                      "0": 71.52777777777777,
                      "1": 67.36111111111111,
                      "2": 70.83333333333333,
                      "3": 55.55555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed11-outer1": {
                  "C": {
                    "brier": 0.6538834895279587,
                    "confusion": [
                      [
                        50,
                        18,
                        55,
                        21
                      ],
                      [
                        12,
                        54,
                        51,
                        27
                      ],
                      [
                        8,
                        17,
                        99,
                        20
                      ],
                      [
                        9,
                        33,
                        26,
                        76
                      ]
                    ],
                    "correct": 279,
                    "counts": [
                      79,
                      122,
                      231,
                      144
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 15.104166666666666,
                      "cross_errors_saved": -221,
                      "feet_tongue_direct": 75.69444444444444,
                      "foot_tongue_auc": 83.44425154320987,
                      "group_accuracy": 61.63194444444444,
                      "group_errors": 221,
                      "hand_auc": 77.53182870370371,
                      "hand_pred_pct": 34.895833333333336,
                      "hand_to_other": 154,
                      "left_hits": 50,
                      "nll_group": 0.6722359656568868,
                      "nll_within": 0.5420854732604512,
                      "other_to_hand": 67,
                      "right_hits": 54,
                      "true_hand_direct": 71.875,
                      "within_auc": 80.48804012345678,
                      "within_blocked": 146,
                      "within_correct": 425,
                      "within_errors_saved": -76
                    },
                    "macro_f1_pct": 47.755582716132636,
                    "minimum_count_errors": 87,
                    "nll": 1.214321438917338,
                    "pairwise_auc": {
                      "0-1": 0.7753182870370371,
                      "0-2": 0.7610435956790124,
                      "0-3": 0.8243152006172839,
                      "1-2": 0.7672646604938271,
                      "1-3": 0.7336033950617284,
                      "2-3": 0.8344425154320988
                    },
                    "recall_pct": {
                      "0": 34.72222222222222,
                      "1": 37.5,
                      "2": 68.75,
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
                    "brier": 0.6487091804297209,
                    "confusion": [
                      [
                        61,
                        27,
                        36,
                        20
                      ],
                      [
                        16,
                        65,
                        38,
                        25
                      ],
                      [
                        10,
                        22,
                        90,
                        22
                      ],
                      [
                        14,
                        37,
                        18,
                        75
                      ]
                    ],
                    "correct": 291,
                    "counts": [
                      101,
                      151,
                      182,
                      142
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 6.25,
                      "cross_errors_saved": -202,
                      "feet_tongue_direct": 75.34722222222223,
                      "foot_tongue_auc": 83.4153163580247,
                      "group_accuracy": 64.93055555555556,
                      "group_errors": 202,
                      "hand_auc": 76.28761574074075,
                      "hand_pred_pct": 43.75,
                      "hand_to_other": 119,
                      "left_hits": 61,
                      "nll_group": 0.656763686080994,
                      "nll_within": 0.5489686542637731,
                      "other_to_hand": 83,
                      "right_hits": 65,
                      "true_hand_direct": 70.83333333333333,
                      "within_auc": 79.85146604938272,
                      "within_blocked": 130,
                      "within_correct": 421,
                      "within_errors_saved": -83
                    },
                    "macro_f1_pct": 50.38149783786231,
                    "minimum_count_errors": 45,
                    "nll": 1.2057323403447673,
                    "pairwise_auc": {
                      "0-1": 0.7628761574074074,
                      "0-2": 0.7674575617283951,
                      "0-3": 0.8275945216049383,
                      "1-2": 0.7584394290123457,
                      "1-3": 0.7172067901234568,
                      "2-3": 0.8341531635802469
                    },
                    "recall_pct": {
                      "0": 42.361111111111114,
                      "1": 45.138888888888886,
                      "2": 62.5,
                      "3": 52.083333333333336
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.6826267312877194,
                    "confusion": [
                      [
                        17,
                        17,
                        69,
                        41
                      ],
                      [
                        2,
                        46,
                        47,
                        49
                      ],
                      [
                        4,
                        10,
                        96,
                        34
                      ],
                      [
                        4,
                        24,
                        17,
                        99
                      ]
                    ],
                    "correct": 258,
                    "counts": [
                      27,
                      97,
                      229,
                      223
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 28.47222222222222,
                      "cross_errors_saved": -248,
                      "feet_tongue_direct": 76.38888888888889,
                      "foot_tongue_auc": 84.27854938271605,
                      "group_accuracy": 56.94444444444444,
                      "group_errors": 248,
                      "hand_auc": 76.58661265432099,
                      "hand_pred_pct": 21.52777777777778,
                      "hand_to_other": 206,
                      "left_hits": 17,
                      "nll_group": 0.7199110887061911,
                      "nll_within": 0.5676630211273742,
                      "other_to_hand": 42,
                      "right_hits": 46,
                      "true_hand_direct": 63.541666666666664,
                      "within_auc": 80.43258101851852,
                      "within_blocked": 145,
                      "within_correct": 403,
                      "within_errors_saved": -70
                    },
                    "macro_f1_pct": 40.870699826041744,
                    "minimum_count_errors": 164,
                    "nll": 1.2875741098335654,
                    "pairwise_auc": {
                      "0-1": 0.7658661265432098,
                      "0-2": 0.71875,
                      "0-3": 0.7241030092592593,
                      "1-2": 0.7920524691358025,
                      "1-3": 0.7464313271604939,
                      "2-3": 0.8427854938271605
                    },
                    "recall_pct": {
                      "0": 11.805555555555555,
                      "1": 31.944444444444443,
                      "2": 66.66666666666667,
                      "3": 68.75
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R": {
                    "brier": 0.6585282465028052,
                    "confusion": [
                      [
                        43,
                        11,
                        61,
                        29
                      ],
                      [
                        11,
                        46,
                        50,
                        37
                      ],
                      [
                        5,
                        9,
                        107,
                        23
                      ],
                      [
                        16,
                        17,
                        23,
                        88
                      ]
                    ],
                    "correct": 284,
                    "counts": [
                      75,
                      83,
                      241,
                      177
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 22.569444444444443,
                      "cross_errors_saved": -224,
                      "feet_tongue_direct": 75.69444444444444,
                      "foot_tongue_auc": 85.05979938271605,
                      "group_accuracy": 61.111111111111114,
                      "group_errors": 224,
                      "hand_auc": 77.05922067901234,
                      "hand_pred_pct": 27.430555555555557,
                      "hand_to_other": 177,
                      "left_hits": 43,
                      "nll_group": 0.6918640790347813,
                      "nll_within": 0.5304017095048622,
                      "other_to_hand": 47,
                      "right_hits": 46,
                      "true_hand_direct": 71.52777777777777,
                      "within_auc": 81.0595100308642,
                      "within_blocked": 140,
                      "within_correct": 424,
                      "within_errors_saved": -68
                    },
                    "macro_f1_pct": 47.55277919362004,
                    "minimum_count_errors": 130,
                    "nll": 1.2222657885396435,
                    "pairwise_auc": {
                      "0-1": 0.7705922067901234,
                      "0-2": 0.7592592592592593,
                      "0-3": 0.7821662808641975,
                      "1-2": 0.7971643518518519,
                      "1-3": 0.7493730709876543,
                      "2-3": 0.8505979938271605
                    },
                    "recall_pct": {
                      "0": 29.86111111111111,
                      "1": 31.944444444444443,
                      "2": 74.30555555555556,
                      "3": 61.111111111111114
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "T": {
                    "brier": 0.6979485183404044,
                    "confusion": [
                      [
                        28,
                        10,
                        47,
                        59
                      ],
                      [
                        6,
                        49,
                        34,
                        55
                      ],
                      [
                        4,
                        15,
                        76,
                        49
                      ],
                      [
                        10,
                        24,
                        13,
                        97
                      ]
                    ],
                    "correct": 250,
                    "counts": [
                      48,
                      98,
                      170,
                      260
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 24.65277777777778,
                      "cross_errors_saved": -248,
                      "feet_tongue_direct": 71.875,
                      "foot_tongue_auc": 77.98032407407408,
                      "group_accuracy": 56.94444444444444,
                      "group_errors": 248,
                      "hand_auc": 76.80844907407408,
                      "hand_pred_pct": 25.34722222222222,
                      "hand_to_other": 195,
                      "left_hits": 28,
                      "nll_group": 0.7136529235321587,
                      "nll_within": 0.5845340519385694,
                      "other_to_hand": 53,
                      "right_hits": 49,
                      "true_hand_direct": 67.01388888888889,
                      "within_auc": 77.39438657407408,
                      "within_blocked": 150,
                      "within_correct": 400,
                      "within_errors_saved": -78
                    },
                    "macro_f1_pct": 41.52249493189041,
                    "minimum_count_errors": 142,
                    "nll": 1.298186975470728,
                    "pairwise_auc": {
                      "0-1": 0.7680844907407407,
                      "0-2": 0.7235725308641975,
                      "0-3": 0.6880787037037037,
                      "1-2": 0.7506751543209876,
                      "1-3": 0.6882716049382716,
                      "2-3": 0.7798032407407407
                    },
                    "recall_pct": {
                      "0": 19.444444444444443,
                      "1": 34.02777777777778,
                      "2": 52.77777777777778,
                      "3": 67.36111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed11-outer2": {
                  "C": {
                    "brier": 0.3377121352322987,
                    "confusion": [
                      [
                        129,
                        3,
                        5,
                        7
                      ],
                      [
                        41,
                        80,
                        15,
                        8
                      ],
                      [
                        15,
                        2,
                        122,
                        5
                      ],
                      [
                        10,
                        7,
                        11,
                        116
                      ]
                    ],
                    "correct": 447,
                    "counts": [
                      195,
                      92,
                      153,
                      136
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.1736111111111111,
                      "cross_errors_saved": -69,
                      "feet_tongue_direct": 92.36111111111111,
                      "foot_tongue_auc": 97.40547839506173,
                      "group_accuracy": 88.02083333333333,
                      "group_errors": 69,
                      "hand_auc": 93.07966820987654,
                      "hand_pred_pct": 49.826388888888886,
                      "hand_to_other": 35,
                      "left_hits": 129,
                      "nll_group": 0.32438728173984116,
                      "nll_within": 0.32397257081518344,
                      "other_to_hand": 34,
                      "right_hits": 80,
                      "true_hand_direct": 80.90277777777777,
                      "within_auc": 95.24257330246914,
                      "within_blocked": 52,
                      "within_correct": 499,
                      "within_errors_saved": -60
                    },
                    "macro_f1_pct": 77.22870746794551,
                    "minimum_count_errors": 60,
                    "nll": 0.6483598525550245,
                    "pairwise_auc": {
                      "0-1": 0.9307966820987654,
                      "0-2": 0.9787326388888888,
                      "0-3": 0.9689911265432098,
                      "1-2": 0.9812885802469136,
                      "1-3": 0.9662905092592593,
                      "2-3": 0.9740547839506173
                    },
                    "recall_pct": {
                      "0": 89.58333333333333,
                      "1": 55.55555555555556,
                      "2": 84.72222222222223,
                      "3": 80.55555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.323220094092098,
                    "confusion": [
                      [
                        128,
                        4,
                        8,
                        4
                      ],
                      [
                        34,
                        81,
                        18,
                        11
                      ],
                      [
                        11,
                        0,
                        128,
                        5
                      ],
                      [
                        4,
                        5,
                        14,
                        121
                      ]
                    ],
                    "correct": 458,
                    "counts": [
                      177,
                      90,
                      168,
                      141
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.6458333333333335,
                      "cross_errors_saved": -61,
                      "feet_tongue_direct": 92.01388888888889,
                      "foot_tongue_auc": 97.30902777777777,
                      "group_accuracy": 89.40972222222223,
                      "group_errors": 61,
                      "hand_auc": 94.19849537037037,
                      "hand_pred_pct": 46.354166666666664,
                      "hand_to_other": 41,
                      "left_hits": 128,
                      "nll_group": 0.31404371540633075,
                      "nll_within": 0.301678870548425,
                      "other_to_hand": 20,
                      "right_hits": 81,
                      "true_hand_direct": 83.33333333333333,
                      "within_auc": 95.75376157407408,
                      "within_blocked": 47,
                      "within_correct": 505,
                      "within_errors_saved": -57
                    },
                    "macro_f1_pct": 78.98627770000127,
                    "minimum_count_errors": 57,
                    "nll": 0.6157225859547558,
                    "pairwise_auc": {
                      "0-1": 0.9419849537037037,
                      "0-2": 0.9824942129629629,
                      "0-3": 0.9837962962962963,
                      "1-2": 0.9789255401234568,
                      "1-3": 0.9669656635802469,
                      "2-3": 0.9730902777777778
                    },
                    "recall_pct": {
                      "0": 88.88888888888889,
                      "1": 56.25,
                      "2": 88.88888888888889,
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
                    "brier": 0.32164304025580454,
                    "confusion": [
                      [
                        126,
                        5,
                        10,
                        3
                      ],
                      [
                        25,
                        96,
                        17,
                        6
                      ],
                      [
                        10,
                        1,
                        128,
                        5
                      ],
                      [
                        6,
                        5,
                        18,
                        115
                      ]
                    ],
                    "correct": 465,
                    "counts": [
                      167,
                      107,
                      173,
                      129
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.4305555555555554,
                      "cross_errors_saved": -58,
                      "feet_tongue_direct": 90.27777777777777,
                      "foot_tongue_auc": 97.11612654320987,
                      "group_accuracy": 89.93055555555556,
                      "group_errors": 58,
                      "hand_auc": 96.39756944444444,
                      "hand_pred_pct": 47.56944444444444,
                      "hand_to_other": 36,
                      "left_hits": 126,
                      "nll_group": 0.32374642748439064,
                      "nll_within": 0.2944908606849488,
                      "other_to_hand": 22,
                      "right_hits": 96,
                      "true_hand_direct": 86.80555555555556,
                      "within_auc": 96.75684799382717,
                      "within_blocked": 45,
                      "within_correct": 510,
                      "within_errors_saved": -53
                    },
                    "macro_f1_pct": 80.6322862130043,
                    "minimum_count_errors": 52,
                    "nll": 0.6182372881693394,
                    "pairwise_auc": {
                      "0-1": 0.9639756944444444,
                      "0-2": 0.9747781635802469,
                      "0-3": 0.9729938271604939,
                      "1-2": 0.9905478395061729,
                      "1-3": 0.9786844135802469,
                      "2-3": 0.9711612654320988
                    },
                    "recall_pct": {
                      "0": 87.5,
                      "1": 66.66666666666667,
                      "2": 88.88888888888889,
                      "3": 79.86111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R": {
                    "brier": 0.3054065334012202,
                    "confusion": [
                      [
                        117,
                        6,
                        9,
                        12
                      ],
                      [
                        19,
                        98,
                        12,
                        15
                      ],
                      [
                        9,
                        2,
                        122,
                        11
                      ],
                      [
                        5,
                        2,
                        10,
                        127
                      ]
                    ],
                    "correct": 464,
                    "counts": [
                      150,
                      108,
                      153,
                      165
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.208333333333333,
                      "cross_errors_saved": -66,
                      "feet_tongue_direct": 90.97222222222223,
                      "foot_tongue_auc": 97.41994598765432,
                      "group_accuracy": 88.54166666666667,
                      "group_errors": 66,
                      "hand_auc": 96.00694444444444,
                      "hand_pred_pct": 44.791666666666664,
                      "hand_to_other": 48,
                      "left_hits": 117,
                      "nll_group": 0.32015795907063677,
                      "nll_within": 0.2627370112090119,
                      "other_to_hand": 18,
                      "right_hits": 98,
                      "true_hand_direct": 88.19444444444444,
                      "within_auc": 96.71344521604938,
                      "within_blocked": 52,
                      "within_correct": 516,
                      "within_errors_saved": -46
                    },
                    "macro_f1_pct": 80.4312859791362,
                    "minimum_count_errors": 36,
                    "nll": 0.5828949702796486,
                    "pairwise_auc": {
                      "0-1": 0.9600694444444444,
                      "0-2": 0.9778163580246914,
                      "0-3": 0.9694251543209876,
                      "1-2": 0.9848090277777778,
                      "1-3": 0.9836033950617284,
                      "2-3": 0.9741994598765432
                    },
                    "recall_pct": {
                      "0": 81.25,
                      "1": 68.05555555555556,
                      "2": 84.72222222222223,
                      "3": 88.19444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "T": {
                    "brier": 0.30789269651902856,
                    "confusion": [
                      [
                        125,
                        7,
                        7,
                        5
                      ],
                      [
                        23,
                        105,
                        12,
                        4
                      ],
                      [
                        11,
                        6,
                        120,
                        7
                      ],
                      [
                        7,
                        8,
                        11,
                        118
                      ]
                    ],
                    "correct": 468,
                    "counts": [
                      166,
                      126,
                      150,
                      134
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.6944444444444444,
                      "cross_errors_saved": -60,
                      "feet_tongue_direct": 91.31944444444444,
                      "foot_tongue_auc": 97.29938271604938,
                      "group_accuracy": 89.58333333333333,
                      "group_errors": 60,
                      "hand_auc": 94.97974537037037,
                      "hand_pred_pct": 50.69444444444444,
                      "hand_to_other": 28,
                      "left_hits": 125,
                      "nll_group": 0.3123957067942562,
                      "nll_within": 0.28289513598600646,
                      "other_to_hand": 32,
                      "right_hits": 105,
                      "true_hand_direct": 87.5,
                      "within_auc": 96.13956404320987,
                      "within_blocked": 47,
                      "within_correct": 515,
                      "within_errors_saved": -48
                    },
                    "macro_f1_pct": 81.23691961506503,
                    "minimum_count_errors": 28,
                    "nll": 0.5952908427802627,
                    "pairwise_auc": {
                      "0-1": 0.9497974537037037,
                      "0-2": 0.9796006944444444,
                      "0-3": 0.9737654320987654,
                      "1-2": 0.9864004629629629,
                      "1-3": 0.9792631172839507,
                      "2-3": 0.9729938271604939
                    },
                    "recall_pct": {
                      "0": 86.80555555555556,
                      "1": 72.91666666666667,
                      "2": 83.33333333333333,
                      "3": 81.94444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed11-outer3": {
                  "C": {
                    "brier": 0.5768338680176659,
                    "confusion": [
                      [
                        66,
                        22,
                        50,
                        6
                      ],
                      [
                        16,
                        71,
                        50,
                        7
                      ],
                      [
                        14,
                        10,
                        109,
                        11
                      ],
                      [
                        9,
                        22,
                        49,
                        64
                      ]
                    ],
                    "correct": 310,
                    "counts": [
                      105,
                      125,
                      258,
                      88
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 10.069444444444445,
                      "cross_errors_saved": -168,
                      "feet_tongue_direct": 72.91666666666667,
                      "foot_tongue_auc": 85.50347222222223,
                      "group_accuracy": 70.83333333333333,
                      "group_errors": 168,
                      "hand_auc": 84.1917438271605,
                      "hand_pred_pct": 39.93055555555556,
                      "hand_to_other": 113,
                      "left_hits": 66,
                      "nll_group": 0.5339474503607295,
                      "nll_within": 0.5097531564575433,
                      "other_to_hand": 55,
                      "right_hits": 71,
                      "true_hand_direct": 75.69444444444444,
                      "within_auc": 84.84760802469135,
                      "within_blocked": 118,
                      "within_correct": 428,
                      "within_errors_saved": -98
                    },
                    "macro_f1_pct": 53.80035544912172,
                    "minimum_count_errors": 114,
                    "nll": 1.0437006068182728,
                    "pairwise_auc": {
                      "0-1": 0.8419174382716049,
                      "0-2": 0.8405671296296297,
                      "0-3": 0.9273244598765432,
                      "1-2": 0.8658854166666666,
                      "1-3": 0.8899980709876543,
                      "2-3": 0.8550347222222222
                    },
                    "recall_pct": {
                      "0": 45.833333333333336,
                      "1": 49.30555555555556,
                      "2": 75.69444444444444,
                      "3": 44.44444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.5714383477800777,
                    "confusion": [
                      [
                        88,
                        22,
                        30,
                        4
                      ],
                      [
                        20,
                        85,
                        35,
                        4
                      ],
                      [
                        21,
                        27,
                        89,
                        7
                      ],
                      [
                        13,
                        40,
                        30,
                        61
                      ]
                    ],
                    "correct": 323,
                    "counts": [
                      142,
                      174,
                      184,
                      76
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.861111111111111,
                      "cross_errors_saved": -174,
                      "feet_tongue_direct": 77.08333333333333,
                      "foot_tongue_auc": 87.72665895061728,
                      "group_accuracy": 69.79166666666667,
                      "group_errors": 174,
                      "hand_auc": 84.87172067901234,
                      "hand_pred_pct": 54.861111111111114,
                      "hand_to_other": 73,
                      "left_hits": 88,
                      "nll_group": 0.5530326198325811,
                      "nll_within": 0.4900665193952595,
                      "other_to_hand": 101,
                      "right_hits": 85,
                      "true_hand_direct": 79.16666666666667,
                      "within_auc": 86.29918981481481,
                      "within_blocked": 127,
                      "within_correct": 450,
                      "within_errors_saved": -79
                    },
                    "macro_f1_pct": 56.180104793197295,
                    "minimum_count_errors": 70,
                    "nll": 1.0430991392278406,
                    "pairwise_auc": {
                      "0-1": 0.8487172067901234,
                      "0-2": 0.8334297839506173,
                      "0-3": 0.9252989969135802,
                      "1-2": 0.8324170524691358,
                      "1-3": 0.8817033179012346,
                      "2-3": 0.8772665895061729
                    },
                    "recall_pct": {
                      "0": 61.111111111111114,
                      "1": 59.02777777777778,
                      "2": 61.80555555555556,
                      "3": 42.361111111111114
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.6155266509277184,
                    "confusion": [
                      [
                        32,
                        36,
                        67,
                        9
                      ],
                      [
                        5,
                        103,
                        34,
                        2
                      ],
                      [
                        5,
                        28,
                        100,
                        11
                      ],
                      [
                        0,
                        39,
                        34,
                        71
                      ]
                    ],
                    "correct": 306,
                    "counts": [
                      42,
                      206,
                      235,
                      93
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 6.944444444444445,
                      "cross_errors_saved": -184,
                      "feet_tongue_direct": 75.69444444444444,
                      "foot_tongue_auc": 85.09355709876543,
                      "group_accuracy": 68.05555555555556,
                      "group_errors": 184,
                      "hand_auc": 84.75597993827161,
                      "hand_pred_pct": 43.05555555555556,
                      "hand_to_other": 112,
                      "left_hits": 32,
                      "nll_group": 0.5840722979444072,
                      "nll_within": 0.538713834625679,
                      "other_to_hand": 72,
                      "right_hits": 103,
                      "true_hand_direct": 71.18055555555556,
                      "within_auc": 84.92476851851852,
                      "within_blocked": 117,
                      "within_correct": 423,
                      "within_errors_saved": -86
                    },
                    "macro_f1_pct": 51.48795134270978,
                    "minimum_count_errors": 153,
                    "nll": 1.1227861325700863,
                    "pairwise_auc": {
                      "0-1": 0.8475597993827161,
                      "0-2": 0.7681809413580247,
                      "0-3": 0.9195119598765432,
                      "1-2": 0.8316936728395061,
                      "1-3": 0.9050925925925926,
                      "2-3": 0.8509355709876543
                    },
                    "recall_pct": {
                      "0": 22.22222222222222,
                      "1": 71.52777777777777,
                      "2": 69.44444444444444,
                      "3": 49.30555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R": {
                    "brier": 0.5813328724248829,
                    "confusion": [
                      [
                        59,
                        36,
                        45,
                        4
                      ],
                      [
                        10,
                        103,
                        26,
                        5
                      ],
                      [
                        13,
                        31,
                        90,
                        10
                      ],
                      [
                        4,
                        44,
                        27,
                        69
                      ]
                    ],
                    "correct": 321,
                    "counts": [
                      86,
                      214,
                      188,
                      88
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.0833333333333335,
                      "cross_errors_saved": -172,
                      "feet_tongue_direct": 77.43055555555556,
                      "foot_tongue_auc": 86.5065586419753,
                      "group_accuracy": 70.13888888888889,
                      "group_errors": 172,
                      "hand_auc": 83.65644290123457,
                      "hand_pred_pct": 52.083333333333336,
                      "hand_to_other": 80,
                      "left_hits": 59,
                      "nll_group": 0.5529541806930294,
                      "nll_within": 0.505363708624115,
                      "other_to_hand": 92,
                      "right_hits": 103,
                      "true_hand_direct": 73.26388888888889,
                      "within_auc": 85.08150077160494,
                      "within_blocked": 113,
                      "within_correct": 434,
                      "within_errors_saved": -83
                    },
                    "macro_f1_pct": 55.636468339499224,
                    "minimum_count_errors": 114,
                    "nll": 1.058317889317144,
                    "pairwise_auc": {
                      "0-1": 0.8365644290123457,
                      "0-2": 0.8230131172839507,
                      "0-3": 0.9351851851851852,
                      "1-2": 0.8358410493827161,
                      "1-3": 0.8810281635802469,
                      "2-3": 0.8650655864197531
                    },
                    "recall_pct": {
                      "0": 40.97222222222222,
                      "1": 71.52777777777777,
                      "2": 62.5,
                      "3": 47.916666666666664
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "T": {
                    "brier": 0.6216553374442356,
                    "confusion": [
                      [
                        39,
                        38,
                        60,
                        7
                      ],
                      [
                        7,
                        103,
                        32,
                        2
                      ],
                      [
                        12,
                        27,
                        93,
                        12
                      ],
                      [
                        6,
                        49,
                        34,
                        55
                      ]
                    ],
                    "correct": 290,
                    "counts": [
                      64,
                      217,
                      219,
                      76
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.2152777777777777,
                      "cross_errors_saved": -195,
                      "feet_tongue_direct": 72.91666666666667,
                      "foot_tongue_auc": 84.23032407407408,
                      "group_accuracy": 66.14583333333333,
                      "group_errors": 195,
                      "hand_auc": 82.86072530864197,
                      "hand_pred_pct": 48.78472222222222,
                      "hand_to_other": 101,
                      "left_hits": 39,
                      "nll_group": 0.5801521963039374,
                      "nll_within": 0.5523035591754936,
                      "other_to_hand": 94,
                      "right_hits": 103,
                      "true_hand_direct": 71.52777777777777,
                      "within_auc": 83.54552469135803,
                      "within_blocked": 126,
                      "within_correct": 416,
                      "within_errors_saved": -91
                    },
                    "macro_f1_pct": 48.950845333211234,
                    "minimum_count_errors": 148,
                    "nll": 1.1324557554794312,
                    "pairwise_auc": {
                      "0-1": 0.8286072530864198,
                      "0-2": 0.7240547839506173,
                      "0-3": 0.9033564814814815,
                      "1-2": 0.8487654320987654,
                      "1-3": 0.9008005401234568,
                      "2-3": 0.8423032407407407
                    },
                    "recall_pct": {
                      "0": 27.083333333333332,
                      "1": 71.52777777777777,
                      "2": 64.58333333333333,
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
                "seed11-outer4": {
                  "C": {
                    "brier": 0.6568468706526526,
                    "confusion": [
                      [
                        132,
                        11,
                        0,
                        1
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
                        73,
                        70,
                        0,
                        1
                      ]
                    ],
                    "correct": 271,
                    "counts": [
                      294,
                      262,
                      14,
                      6
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 46.52777777777778,
                      "cross_errors_saved": -276,
                      "feet_tongue_direct": 81.94444444444444,
                      "foot_tongue_auc": 89.71354166666667,
                      "group_accuracy": 52.083333333333336,
                      "group_errors": 276,
                      "hand_auc": 95.58256172839506,
                      "hand_pred_pct": 96.52777777777777,
                      "hand_to_other": 4,
                      "left_hits": 132,
                      "nll_group": 0.899932176732679,
                      "nll_within": 0.38279740266539264,
                      "other_to_hand": 272,
                      "right_hits": 124,
                      "true_hand_direct": 89.93055555555556,
                      "within_auc": 92.64805169753086,
                      "within_blocked": 224,
                      "within_correct": 495,
                      "within_errors_saved": -29
                    },
                    "macro_f1_pct": 35.10314219144484,
                    "minimum_count_errors": 268,
                    "nll": 1.2827295793980718,
                    "pairwise_auc": {
                      "0-1": 0.9558256172839507,
                      "0-2": 0.9388503086419753,
                      "0-3": 0.8430266203703703,
                      "1-2": 0.9186439043209876,
                      "1-3": 0.8099922839506173,
                      "2-3": 0.8971354166666666
                    },
                    "recall_pct": {
                      "0": 91.66666666666667,
                      "1": 86.11111111111111,
                      "2": 9.722222222222221,
                      "3": 0.6944444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.6524939509867971,
                    "confusion": [
                      [
                        133,
                        10,
                        0,
                        1
                      ],
                      [
                        26,
                        114,
                        1,
                        3
                      ],
                      [
                        80,
                        40,
                        23,
                        1
                      ],
                      [
                        85,
                        53,
                        0,
                        6
                      ]
                    ],
                    "correct": 276,
                    "counts": [
                      324,
                      217,
                      24,
                      11
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 43.923611111111114,
                      "cross_errors_saved": -263,
                      "feet_tongue_direct": 80.20833333333333,
                      "foot_tongue_auc": 90.96739969135803,
                      "group_accuracy": 54.34027777777778,
                      "group_errors": 263,
                      "hand_auc": 95.20158179012346,
                      "hand_pred_pct": 93.92361111111111,
                      "hand_to_other": 5,
                      "left_hits": 133,
                      "nll_group": 0.88116076331606,
                      "nll_within": 0.3852039352512371,
                      "other_to_hand": 258,
                      "right_hits": 114,
                      "true_hand_direct": 87.15277777777777,
                      "within_auc": 93.08449074074075,
                      "within_blocked": 206,
                      "within_correct": 482,
                      "within_errors_saved": -37
                    },
                    "macro_f1_pct": 38.77959735981807,
                    "minimum_count_errors": 253,
                    "nll": 1.2663646985672967,
                    "pairwise_auc": {
                      "0-1": 0.9520158179012346,
                      "0-2": 0.9328703703703703,
                      "0-3": 0.8373360339506173,
                      "1-2": 0.9252025462962963,
                      "1-3": 0.818335262345679,
                      "2-3": 0.9096739969135802
                    },
                    "recall_pct": {
                      "0": 92.36111111111111,
                      "1": 79.16666666666667,
                      "2": 15.972222222222221,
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
                    "brier": 0.7233105855553341,
                    "confusion": [
                      [
                        139,
                        5,
                        0,
                        0
                      ],
                      [
                        50,
                        94,
                        0,
                        0
                      ],
                      [
                        97,
                        34,
                        13,
                        0
                      ],
                      [
                        114,
                        30,
                        0,
                        0
                      ]
                    ],
                    "correct": 246,
                    "counts": [
                      400,
                      163,
                      13,
                      0
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 47.74305555555556,
                      "cross_errors_saved": -275,
                      "feet_tongue_direct": 84.02777777777777,
                      "foot_tongue_auc": 92.67939814814815,
                      "group_accuracy": 52.25694444444444,
                      "group_errors": 275,
                      "hand_auc": 92.7565586419753,
                      "hand_pred_pct": 97.74305555555556,
                      "hand_to_other": 0,
                      "left_hits": 139,
                      "nll_group": 0.9390217818427702,
                      "nll_within": 0.4340713352104897,
                      "other_to_hand": 275,
                      "right_hits": 94,
                      "true_hand_direct": 80.90277777777777,
                      "within_auc": 92.71797839506173,
                      "within_blocked": 229,
                      "within_correct": 475,
                      "within_errors_saved": -55
                    },
                    "macro_f1_pct": 32.22530893672434,
                    "minimum_count_errors": 275,
                    "nll": 1.3730931170532599,
                    "pairwise_auc": {
                      "0-1": 0.9275655864197531,
                      "0-2": 0.9347511574074074,
                      "0-3": 0.8351176697530864,
                      "1-2": 0.8941936728395061,
                      "1-3": 0.8070023148148148,
                      "2-3": 0.9267939814814815
                    },
                    "recall_pct": {
                      "0": 96.52777777777777,
                      "1": 65.27777777777777,
                      "2": 9.027777777777779,
                      "3": 0.0
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R": {
                    "brier": 0.6562683396397238,
                    "confusion": [
                      [
                        138,
                        6,
                        0,
                        0
                      ],
                      [
                        26,
                        115,
                        0,
                        3
                      ],
                      [
                        78,
                        45,
                        20,
                        1
                      ],
                      [
                        90,
                        50,
                        0,
                        4
                      ]
                    ],
                    "correct": 277,
                    "counts": [
                      332,
                      216,
                      20,
                      8
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 45.138888888888886,
                      "cross_errors_saved": -266,
                      "feet_tongue_direct": 81.94444444444444,
                      "foot_tongue_auc": 90.92881944444444,
                      "group_accuracy": 53.81944444444444,
                      "group_errors": 266,
                      "hand_auc": 95.41377314814815,
                      "hand_pred_pct": 95.13888888888889,
                      "hand_to_other": 3,
                      "left_hits": 138,
                      "nll_group": 0.8831169264424638,
                      "nll_within": 0.3784601551714282,
                      "other_to_hand": 263,
                      "right_hits": 115,
                      "true_hand_direct": 88.19444444444444,
                      "within_auc": 93.17129629629629,
                      "within_blocked": 213,
                      "within_correct": 490,
                      "within_errors_saved": -33
                    },
                    "macro_f1_pct": 37.88137099084392,
                    "minimum_count_errors": 260,
                    "nll": 1.2615770816138918,
                    "pairwise_auc": {
                      "0-1": 0.9541377314814815,
                      "0-2": 0.9518229166666666,
                      "0-3": 0.8669463734567902,
                      "1-2": 0.9263117283950617,
                      "1-3": 0.8099440586419753,
                      "2-3": 0.9092881944444444
                    },
                    "recall_pct": {
                      "0": 95.83333333333333,
                      "1": 79.86111111111111,
                      "2": 13.88888888888889,
                      "3": 2.7777777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "T": {
                    "brier": 0.7112983773679763,
                    "confusion": [
                      [
                        136,
                        8,
                        0,
                        0
                      ],
                      [
                        28,
                        115,
                        0,
                        1
                      ],
                      [
                        88,
                        50,
                        6,
                        0
                      ],
                      [
                        97,
                        47,
                        0,
                        0
                      ]
                    ],
                    "correct": 257,
                    "counts": [
                      349,
                      220,
                      6,
                      1
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 48.78472222222222,
                      "cross_errors_saved": -283,
                      "feet_tongue_direct": 82.98611111111111,
                      "foot_tongue_auc": 91.50752314814815,
                      "group_accuracy": 50.86805555555556,
                      "group_errors": 283,
                      "hand_auc": 94.34317129629629,
                      "hand_pred_pct": 98.78472222222223,
                      "hand_to_other": 1,
                      "left_hits": 136,
                      "nll_group": 0.9633926517163489,
                      "nll_within": 0.42171800737744547,
                      "other_to_hand": 282,
                      "right_hits": 115,
                      "true_hand_direct": 87.15277777777777,
                      "within_auc": 92.92534722222223,
                      "within_blocked": 233,
                      "within_correct": 490,
                      "within_errors_saved": -36
                    },
                    "macro_f1_pct": 31.58980674497916,
                    "minimum_count_errors": 281,
                    "nll": 1.3851106590937945,
                    "pairwise_auc": {
                      "0-1": 0.9434317129629629,
                      "0-2": 0.9183063271604939,
                      "0-3": 0.8015046296296297,
                      "1-2": 0.8984375,
                      "1-3": 0.8149594907407407,
                      "2-3": 0.9150752314814815
                    },
                    "recall_pct": {
                      "0": 94.44444444444444,
                      "1": 79.86111111111111,
                      "2": 4.166666666666667,
                      "3": 0.0
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed11-outer5": {
                  "C": {
                    "brier": 0.8587699504330115,
                    "confusion": [
                      [
                        29,
                        6,
                        50,
                        59
                      ],
                      [
                        7,
                        22,
                        58,
                        57
                      ],
                      [
                        4,
                        5,
                        104,
                        31
                      ],
                      [
                        7,
                        3,
                        31,
                        103
                      ]
                    ],
                    "correct": 258,
                    "counts": [
                      47,
                      36,
                      243,
                      250
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 35.59027777777778,
                      "cross_errors_saved": -243,
                      "feet_tongue_direct": 77.08333333333333,
                      "foot_tongue_auc": 81.53935185185185,
                      "group_accuracy": 57.8125,
                      "group_errors": 243,
                      "hand_auc": 86.25096450617283,
                      "hand_pred_pct": 14.409722222222221,
                      "hand_to_other": 224,
                      "left_hits": 29,
                      "nll_group": 1.589694709208021,
                      "nll_within": 0.7307888305437538,
                      "other_to_hand": 19,
                      "right_hits": 22,
                      "true_hand_direct": 75.69444444444444,
                      "within_auc": 83.89515817901234,
                      "within_blocked": 182,
                      "within_correct": 440,
                      "within_errors_saved": -75
                    },
                    "macro_f1_pct": 40.210492644068,
                    "minimum_count_errors": 205,
                    "nll": 2.3204835397517747,
                    "pairwise_auc": {
                      "0-1": 0.8625096450617284,
                      "0-2": 0.8726851851851852,
                      "0-3": 0.8351658950617284,
                      "1-2": 0.8182388117283951,
                      "1-3": 0.7829378858024691,
                      "2-3": 0.8153935185185185
                    },
                    "recall_pct": {
                      "0": 20.13888888888889,
                      "1": 15.277777777777779,
                      "2": 72.22222222222223,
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
                    "brier": 0.8659834796582836,
                    "confusion": [
                      [
                        32,
                        7,
                        40,
                        65
                      ],
                      [
                        6,
                        22,
                        53,
                        63
                      ],
                      [
                        5,
                        2,
                        95,
                        42
                      ],
                      [
                        7,
                        2,
                        21,
                        114
                      ]
                    ],
                    "correct": 263,
                    "counts": [
                      50,
                      33,
                      209,
                      284
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 35.59027777777778,
                      "cross_errors_saved": -237,
                      "feet_tongue_direct": 76.38888888888889,
                      "foot_tongue_auc": 81.4284336419753,
                      "group_accuracy": 58.854166666666664,
                      "group_errors": 237,
                      "hand_auc": 86.63194444444444,
                      "hand_pred_pct": 14.409722222222221,
                      "hand_to_other": 221,
                      "left_hits": 32,
                      "nll_group": 1.6929749851115679,
                      "nll_within": 0.7203827871917794,
                      "other_to_hand": 16,
                      "right_hits": 22,
                      "true_hand_direct": 79.16666666666667,
                      "within_auc": 84.03018904320987,
                      "within_blocked": 185,
                      "within_correct": 448,
                      "within_errors_saved": -76
                    },
                    "macro_f1_pct": 41.235959606852965,
                    "minimum_count_errors": 205,
                    "nll": 2.4133577723033475,
                    "pairwise_auc": {
                      "0-1": 0.8663194444444444,
                      "0-2": 0.8794367283950617,
                      "0-3": 0.8393132716049383,
                      "1-2": 0.8123553240740741,
                      "1-3": 0.7897858796296297,
                      "2-3": 0.8142843364197531
                    },
                    "recall_pct": {
                      "0": 22.22222222222222,
                      "1": 15.277777777777779,
                      "2": 65.97222222222223,
                      "3": 79.16666666666667
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.875411915106457,
                    "confusion": [
                      [
                        16,
                        9,
                        47,
                        72
                      ],
                      [
                        5,
                        19,
                        45,
                        75
                      ],
                      [
                        2,
                        1,
                        98,
                        43
                      ],
                      [
                        4,
                        5,
                        30,
                        105
                      ]
                    ],
                    "correct": 238,
                    "counts": [
                      27,
                      34,
                      220,
                      295
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 39.40972222222222,
                      "cross_errors_saved": -251,
                      "feet_tongue_direct": 72.22222222222223,
                      "foot_tongue_auc": 79.07021604938272,
                      "group_accuracy": 56.423611111111114,
                      "group_errors": 251,
                      "hand_auc": 86.38599537037037,
                      "hand_pred_pct": 10.590277777777779,
                      "hand_to_other": 239,
                      "left_hits": 16,
                      "nll_group": 1.6585311515434442,
                      "nll_within": 0.6552717743806169,
                      "other_to_hand": 12,
                      "right_hits": 19,
                      "true_hand_direct": 75.69444444444444,
                      "within_auc": 82.72810570987654,
                      "within_blocked": 188,
                      "within_correct": 426,
                      "within_errors_saved": -87
                    },
                    "macro_f1_pct": 35.43597740841894,
                    "minimum_count_errors": 227,
                    "nll": 2.313802925924061,
                    "pairwise_auc": {
                      "0-1": 0.8638599537037037,
                      "0-2": 0.9001253858024691,
                      "0-3": 0.8316936728395061,
                      "1-2": 0.8565779320987654,
                      "1-3": 0.7877121913580247,
                      "2-3": 0.7907021604938271
                    },
                    "recall_pct": {
                      "0": 11.11111111111111,
                      "1": 13.194444444444445,
                      "2": 68.05555555555556,
                      "3": 72.91666666666667
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R": {
                    "brier": 0.7751601258881698,
                    "confusion": [
                      [
                        48,
                        9,
                        38,
                        49
                      ],
                      [
                        7,
                        33,
                        44,
                        60
                      ],
                      [
                        5,
                        4,
                        101,
                        34
                      ],
                      [
                        9,
                        4,
                        29,
                        102
                      ]
                    ],
                    "correct": 284,
                    "counts": [
                      69,
                      50,
                      212,
                      245
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 29.34027777777778,
                      "cross_errors_saved": -213,
                      "feet_tongue_direct": 74.30555555555556,
                      "foot_tongue_auc": 80.99922839506173,
                      "group_accuracy": 63.020833333333336,
                      "group_errors": 213,
                      "hand_auc": 88.20408950617283,
                      "hand_pred_pct": 20.65972222222222,
                      "hand_to_other": 191,
                      "left_hits": 48,
                      "nll_group": 1.2917893166684893,
                      "nll_within": 0.6359503213281642,
                      "other_to_hand": 22,
                      "right_hits": 33,
                      "true_hand_direct": 79.51388888888889,
                      "within_auc": 84.60165895061728,
                      "within_blocked": 159,
                      "within_correct": 443,
                      "within_errors_saved": -79
                    },
                    "macro_f1_pct": 47.0686933771634,
                    "minimum_count_errors": 169,
                    "nll": 1.9277396379966534,
                    "pairwise_auc": {
                      "0-1": 0.8820408950617284,
                      "0-2": 0.8761574074074074,
                      "0-3": 0.8431230709876543,
                      "1-2": 0.8220003858024691,
                      "1-3": 0.7944155092592593,
                      "2-3": 0.8099922839506173
                    },
                    "recall_pct": {
                      "0": 33.333333333333336,
                      "1": 22.916666666666668,
                      "2": 70.13888888888889,
                      "3": 70.83333333333333
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "T": {
                    "brier": 0.8492506550935938,
                    "confusion": [
                      [
                        24,
                        9,
                        43,
                        68
                      ],
                      [
                        7,
                        24,
                        52,
                        61
                      ],
                      [
                        3,
                        3,
                        102,
                        36
                      ],
                      [
                        7,
                        1,
                        35,
                        101
                      ]
                    ],
                    "correct": 251,
                    "counts": [
                      41,
                      37,
                      232,
                      266
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 36.458333333333336,
                      "cross_errors_saved": -238,
                      "feet_tongue_direct": 72.91666666666667,
                      "foot_tongue_auc": 79.7019675925926,
                      "group_accuracy": 58.68055555555556,
                      "group_errors": 238,
                      "hand_auc": 85.60474537037037,
                      "hand_pred_pct": 13.541666666666666,
                      "hand_to_other": 224,
                      "left_hits": 24,
                      "nll_group": 1.6473014249034275,
                      "nll_within": 0.6416454347374452,
                      "other_to_hand": 14,
                      "right_hits": 24,
                      "true_hand_direct": 77.08333333333333,
                      "within_auc": 82.65335648148148,
                      "within_blocked": 181,
                      "within_correct": 432,
                      "within_errors_saved": -87
                    },
                    "macro_f1_pct": 38.99722369859588,
                    "minimum_count_errors": 210,
                    "nll": 2.2889468596408724,
                    "pairwise_auc": {
                      "0-1": 0.8560474537037037,
                      "0-2": 0.8885513117283951,
                      "0-3": 0.8305844907407407,
                      "1-2": 0.8290412808641975,
                      "1-3": 0.7901234567901234,
                      "2-3": 0.7970196759259259
                    },
                    "recall_pct": {
                      "0": 16.666666666666668,
                      "1": 16.666666666666668,
                      "2": 70.83333333333333,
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
                "seed11-outer6": {
                  "C": {
                    "brier": 0.4569076116693075,
                    "confusion": [
                      [
                        122,
                        7,
                        11,
                        4
                      ],
                      [
                        24,
                        96,
                        9,
                        15
                      ],
                      [
                        42,
                        20,
                        77,
                        5
                      ],
                      [
                        33,
                        22,
                        4,
                        85
                      ]
                    ],
                    "correct": 380,
                    "counts": [
                      221,
                      145,
                      101,
                      109
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 13.541666666666666,
                      "cross_errors_saved": -156,
                      "feet_tongue_direct": 88.54166666666667,
                      "foot_tongue_auc": 94.63734567901234,
                      "group_accuracy": 72.91666666666667,
                      "group_errors": 156,
                      "hand_auc": 94.83024691358025,
                      "hand_pred_pct": 63.541666666666664,
                      "hand_to_other": 39,
                      "left_hits": 122,
                      "nll_group": 0.5247765044279327,
                      "nll_within": 0.31847407726400967,
                      "other_to_hand": 117,
                      "right_hits": 96,
                      "true_hand_direct": 85.76388888888889,
                      "within_auc": 94.73379629629629,
                      "within_blocked": 122,
                      "within_correct": 502,
                      "within_errors_saved": -40
                    },
                    "macro_f1_pct": 65.8340299935334,
                    "minimum_count_errors": 78,
                    "nll": 0.8432505816919423,
                    "pairwise_auc": {
                      "0-1": 0.9483024691358025,
                      "0-2": 0.89453125,
                      "0-3": 0.9225983796296297,
                      "1-2": 0.9392361111111112,
                      "1-3": 0.9036940586419753,
                      "2-3": 0.9463734567901234
                    },
                    "recall_pct": {
                      "0": 84.72222222222223,
                      "1": 66.66666666666667,
                      "2": 53.47222222222222,
                      "3": 59.02777777777778
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.44841561779209826,
                    "confusion": [
                      [
                        119,
                        6,
                        10,
                        9
                      ],
                      [
                        20,
                        97,
                        7,
                        20
                      ],
                      [
                        34,
                        21,
                        82,
                        7
                      ],
                      [
                        24,
                        18,
                        5,
                        97
                      ]
                    ],
                    "correct": 395,
                    "counts": [
                      197,
                      142,
                      104,
                      133
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 8.854166666666666,
                      "cross_errors_saved": -143,
                      "feet_tongue_direct": 87.15277777777777,
                      "foot_tongue_auc": 94.43479938271605,
                      "group_accuracy": 75.17361111111111,
                      "group_errors": 143,
                      "hand_auc": 95.21604938271605,
                      "hand_pred_pct": 58.854166666666664,
                      "hand_to_other": 46,
                      "left_hits": 119,
                      "nll_group": 0.5107599018958136,
                      "nll_within": 0.31792534903103253,
                      "other_to_hand": 97,
                      "right_hits": 97,
                      "true_hand_direct": 87.15277777777777,
                      "within_auc": 94.82542438271605,
                      "within_blocked": 107,
                      "within_correct": 502,
                      "within_errors_saved": -38
                    },
                    "macro_f1_pct": 68.44800564522238,
                    "minimum_count_errors": 53,
                    "nll": 0.8286852509268461,
                    "pairwise_auc": {
                      "0-1": 0.9521604938271605,
                      "0-2": 0.9015721450617284,
                      "0-3": 0.9241415895061729,
                      "1-2": 0.9350405092592593,
                      "1-3": 0.8946277006172839,
                      "2-3": 0.9443479938271605
                    },
                    "recall_pct": {
                      "0": 82.63888888888889,
                      "1": 67.36111111111111,
                      "2": 56.94444444444444,
                      "3": 67.36111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.5164395824496039,
                    "confusion": [
                      [
                        125,
                        12,
                        6,
                        1
                      ],
                      [
                        28,
                        106,
                        5,
                        5
                      ],
                      [
                        46,
                        29,
                        68,
                        1
                      ],
                      [
                        54,
                        33,
                        9,
                        48
                      ]
                    ],
                    "correct": 347,
                    "counts": [
                      253,
                      180,
                      88,
                      55
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 25.17361111111111,
                      "cross_errors_saved": -179,
                      "feet_tongue_direct": 86.80555555555556,
                      "foot_tongue_auc": 93.70177469135803,
                      "group_accuracy": 68.92361111111111,
                      "group_errors": 179,
                      "hand_auc": 93.99594907407408,
                      "hand_pred_pct": 75.17361111111111,
                      "hand_to_other": 17,
                      "left_hits": 125,
                      "nll_group": 0.5909660633368419,
                      "nll_within": 0.3652173254186634,
                      "other_to_hand": 162,
                      "right_hits": 106,
                      "true_hand_direct": 84.72222222222223,
                      "within_auc": 93.84886188271605,
                      "within_blocked": 147,
                      "within_correct": 494,
                      "within_errors_saved": -50
                    },
                    "macro_f1_pct": 58.81657166054776,
                    "minimum_count_errors": 145,
                    "nll": 0.9561833887555051,
                    "pairwise_auc": {
                      "0-1": 0.9399594907407407,
                      "0-2": 0.8844521604938271,
                      "0-3": 0.9068287037037037,
                      "1-2": 0.9162326388888888,
                      "1-3": 0.9143518518518519,
                      "2-3": 0.9370177469135802
                    },
                    "recall_pct": {
                      "0": 86.80555555555556,
                      "1": 73.61111111111111,
                      "2": 47.22222222222222,
                      "3": 33.333333333333336
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R": {
                    "brier": 0.44444086481921397,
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
                        3,
                        11
                      ],
                      [
                        39,
                        20,
                        80,
                        5
                      ],
                      [
                        31,
                        17,
                        5,
                        91
                      ]
                    ],
                    "correct": 407,
                    "counts": [
                      214,
                      154,
                      97,
                      111
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 13.88888888888889,
                      "cross_errors_saved": -134,
                      "feet_tongue_direct": 88.19444444444444,
                      "foot_tongue_auc": 94.99903549382717,
                      "group_accuracy": 76.73611111111111,
                      "group_errors": 134,
                      "hand_auc": 96.32040895061728,
                      "hand_pred_pct": 63.888888888888886,
                      "hand_to_other": 27,
                      "left_hits": 125,
                      "nll_group": 0.5227109286704503,
                      "nll_within": 0.31306599198718704,
                      "other_to_hand": 107,
                      "right_hits": 111,
                      "true_hand_direct": 88.19444444444444,
                      "within_auc": 95.65972222222223,
                      "within_blocked": 101,
                      "within_correct": 508,
                      "within_errors_saved": -35
                    },
                    "macro_f1_pct": 70.52290926083067,
                    "minimum_count_errors": 80,
                    "nll": 0.8357769206576374,
                    "pairwise_auc": {
                      "0-1": 0.9632040895061729,
                      "0-2": 0.9039351851851852,
                      "0-3": 0.9244309413580247,
                      "1-2": 0.9402488425925926,
                      "1-3": 0.9076967592592593,
                      "2-3": 0.9499903549382716
                    },
                    "recall_pct": {
                      "0": 86.80555555555556,
                      "1": 77.08333333333333,
                      "2": 55.55555555555556,
                      "3": 63.19444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "T": {
                    "brier": 0.5002815832624997,
                    "confusion": [
                      [
                        128,
                        7,
                        8,
                        1
                      ],
                      [
                        33,
                        101,
                        4,
                        6
                      ],
                      [
                        53,
                        19,
                        68,
                        4
                      ],
                      [
                        47,
                        27,
                        12,
                        58
                      ]
                    ],
                    "correct": 355,
                    "counts": [
                      261,
                      154,
                      92,
                      69
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 22.04861111111111,
                      "cross_errors_saved": -165,
                      "feet_tongue_direct": 83.33333333333333,
                      "foot_tongue_auc": 92.97839506172839,
                      "group_accuracy": 71.35416666666667,
                      "group_errors": 165,
                      "hand_auc": 94.20814043209876,
                      "hand_pred_pct": 72.04861111111111,
                      "hand_to_other": 19,
                      "left_hits": 128,
                      "nll_group": 0.5574780544727077,
                      "nll_within": 0.3616583987100066,
                      "other_to_hand": 146,
                      "right_hits": 101,
                      "true_hand_direct": 85.41666666666667,
                      "within_auc": 93.59326774691358,
                      "within_blocked": 131,
                      "within_correct": 486,
                      "within_errors_saved": -56
                    },
                    "macro_f1_pct": 60.77058099583004,
                    "minimum_count_errors": 127,
                    "nll": 0.9191364531827142,
                    "pairwise_auc": {
                      "0-1": 0.9420814043209876,
                      "0-2": 0.8943865740740741,
                      "0-3": 0.9239486882716049,
                      "1-2": 0.9308449074074074,
                      "1-3": 0.9274691358024691,
                      "2-3": 0.9297839506172839
                    },
                    "recall_pct": {
                      "0": 88.88888888888889,
                      "1": 70.13888888888889,
                      "2": 47.22222222222222,
                      "3": 40.27777777777778
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed11-outer7": {
                  "C": {
                    "brier": 0.400591204635073,
                    "confusion": [
                      [
                        88,
                        9,
                        17,
                        30
                      ],
                      [
                        2,
                        113,
                        8,
                        21
                      ],
                      [
                        7,
                        32,
                        76,
                        29
                      ],
                      [
                        0,
                        8,
                        11,
                        125
                      ]
                    ],
                    "correct": 402,
                    "counts": [
                      97,
                      162,
                      112,
                      205
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.034722222222222,
                      "cross_errors_saved": -123,
                      "feet_tongue_direct": 82.98611111111111,
                      "foot_tongue_auc": 92.81925154320987,
                      "group_accuracy": 78.64583333333333,
                      "group_errors": 123,
                      "hand_auc": 97.73341049382717,
                      "hand_pred_pct": 44.96527777777778,
                      "hand_to_other": 76,
                      "left_hits": 88,
                      "nll_group": 0.4308935426592245,
                      "nll_within": 0.3142635122667079,
                      "other_to_hand": 47,
                      "right_hits": 113,
                      "true_hand_direct": 92.36111111111111,
                      "within_auc": 95.27633101851852,
                      "within_blocked": 103,
                      "within_correct": 505,
                      "within_errors_saved": -51
                    },
                    "macro_f1_pct": 69.47337315395747,
                    "minimum_count_errors": 79,
                    "nll": 0.7451570549259324,
                    "pairwise_auc": {
                      "0-1": 0.9773341049382716,
                      "0-2": 0.9370659722222222,
                      "0-3": 0.9761766975308642,
                      "1-2": 0.9241898148148148,
                      "1-3": 0.9566454475308642,
                      "2-3": 0.9281925154320988
                    },
                    "recall_pct": {
                      "0": 61.111111111111114,
                      "1": 78.47222222222223,
                      "2": 52.77777777777778,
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
                    "brier": 0.4279488440215158,
                    "confusion": [
                      [
                        88,
                        13,
                        14,
                        29
                      ],
                      [
                        1,
                        120,
                        6,
                        17
                      ],
                      [
                        5,
                        42,
                        66,
                        31
                      ],
                      [
                        0,
                        12,
                        11,
                        121
                      ]
                    ],
                    "correct": 395,
                    "counts": [
                      94,
                      187,
                      97,
                      198
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.2152777777777777,
                      "cross_errors_saved": -125,
                      "feet_tongue_direct": 81.25,
                      "foot_tongue_auc": 91.4014274691358,
                      "group_accuracy": 78.29861111111111,
                      "group_errors": 125,
                      "hand_auc": 97.97935956790124,
                      "hand_pred_pct": 48.78472222222222,
                      "hand_to_other": 66,
                      "left_hits": 88,
                      "nll_group": 0.45172902050927927,
                      "nll_within": 0.354550426628242,
                      "other_to_hand": 59,
                      "right_hits": 120,
                      "true_hand_direct": 89.93055555555556,
                      "within_auc": 94.69039351851852,
                      "within_blocked": 98,
                      "within_correct": 493,
                      "within_errors_saved": -56
                    },
                    "macro_f1_pct": 67.99728771312931,
                    "minimum_count_errors": 97,
                    "nll": 0.8062794471375212,
                    "pairwise_auc": {
                      "0-1": 0.9797935956790124,
                      "0-2": 0.9262152777777778,
                      "0-3": 0.9737172067901234,
                      "1-2": 0.9195601851851852,
                      "1-3": 0.9543306327160493,
                      "2-3": 0.914014274691358
                    },
                    "recall_pct": {
                      "0": 61.111111111111114,
                      "1": 83.33333333333333,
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
                  "P": {
                    "brier": 0.3651102028538478,
                    "confusion": [
                      [
                        107,
                        6,
                        13,
                        18
                      ],
                      [
                        2,
                        117,
                        3,
                        22
                      ],
                      [
                        11,
                        38,
                        71,
                        24
                      ],
                      [
                        2,
                        9,
                        7,
                        126
                      ]
                    ],
                    "correct": 421,
                    "counts": [
                      122,
                      170,
                      94,
                      190
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.6944444444444444,
                      "cross_errors_saved": -116,
                      "feet_tongue_direct": 85.76388888888889,
                      "foot_tongue_auc": 94.85435956790124,
                      "group_accuracy": 79.86111111111111,
                      "group_errors": 116,
                      "hand_auc": 98.39891975308642,
                      "hand_pred_pct": 50.69444444444444,
                      "hand_to_other": 56,
                      "left_hits": 107,
                      "nll_group": 0.423551485244513,
                      "nll_within": 0.2601131869372908,
                      "other_to_hand": 60,
                      "right_hits": 117,
                      "true_hand_direct": 92.36111111111111,
                      "within_auc": 96.62663966049382,
                      "within_blocked": 92,
                      "within_correct": 513,
                      "within_errors_saved": -39
                    },
                    "macro_f1_pct": 72.52159703895128,
                    "minimum_count_errors": 72,
                    "nll": 0.6836646721818038,
                    "pairwise_auc": {
                      "0-1": 0.9839891975308642,
                      "0-2": 0.9314236111111112,
                      "0-3": 0.9743441358024691,
                      "1-2": 0.939477237654321,
                      "1-3": 0.9602623456790124,
                      "2-3": 0.9485435956790124
                    },
                    "recall_pct": {
                      "0": 74.30555555555556,
                      "1": 81.25,
                      "2": 49.30555555555556,
                      "3": 87.5
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R": {
                    "brier": 0.3873345855518237,
                    "confusion": [
                      [
                        93,
                        10,
                        19,
                        22
                      ],
                      [
                        0,
                        116,
                        7,
                        21
                      ],
                      [
                        5,
                        31,
                        83,
                        25
                      ],
                      [
                        1,
                        8,
                        11,
                        124
                      ]
                    ],
                    "correct": 416,
                    "counts": [
                      99,
                      165,
                      120,
                      192
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.166666666666667,
                      "cross_errors_saved": -114,
                      "feet_tongue_direct": 84.375,
                      "foot_tongue_auc": 93.21952160493827,
                      "group_accuracy": 80.20833333333333,
                      "group_errors": 114,
                      "hand_auc": 97.84432870370371,
                      "hand_pred_pct": 45.833333333333336,
                      "hand_to_other": 69,
                      "left_hits": 93,
                      "nll_group": 0.41536920857246773,
                      "nll_within": 0.30012231668535927,
                      "other_to_hand": 45,
                      "right_hits": 116,
                      "true_hand_direct": 93.05555555555556,
                      "within_auc": 95.53192515432099,
                      "within_blocked": 95,
                      "within_correct": 511,
                      "within_errors_saved": -46
                    },
                    "macro_f1_pct": 72.07810692843056,
                    "minimum_count_errors": 69,
                    "nll": 0.715491525257827,
                    "pairwise_auc": {
                      "0-1": 0.9784432870370371,
                      "0-2": 0.9385609567901234,
                      "0-3": 0.9734278549382716,
                      "1-2": 0.9294945987654321,
                      "1-3": 0.9622878086419753,
                      "2-3": 0.9321952160493827
                    },
                    "recall_pct": {
                      "0": 64.58333333333333,
                      "1": 80.55555555555556,
                      "2": 57.638888888888886,
                      "3": 86.11111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "T": {
                    "brier": 0.4085310809012652,
                    "confusion": [
                      [
                        94,
                        12,
                        12,
                        26
                      ],
                      [
                        1,
                        120,
                        5,
                        18
                      ],
                      [
                        5,
                        36,
                        65,
                        38
                      ],
                      [
                        0,
                        12,
                        6,
                        126
                      ]
                    ],
                    "correct": 405,
                    "counts": [
                      100,
                      180,
                      88,
                      208
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.3888888888888888,
                      "cross_errors_saved": -114,
                      "feet_tongue_direct": 81.94444444444444,
                      "foot_tongue_auc": 93.9284336419753,
                      "group_accuracy": 80.20833333333333,
                      "group_errors": 114,
                      "hand_auc": 97.8395061728395,
                      "hand_pred_pct": 48.611111111111114,
                      "hand_to_other": 61,
                      "left_hits": 94,
                      "nll_group": 0.43833064060843135,
                      "nll_within": 0.3383004561009579,
                      "other_to_hand": 53,
                      "right_hits": 120,
                      "true_hand_direct": 90.625,
                      "within_auc": 95.8839699074074,
                      "within_blocked": 92,
                      "within_correct": 497,
                      "within_errors_saved": -57
                    },
                    "macro_f1_pct": 69.68716156286817,
                    "minimum_count_errors": 100,
                    "nll": 0.7766310967093892,
                    "pairwise_auc": {
                      "0-1": 0.9783950617283951,
                      "0-2": 0.9272280092592593,
                      "0-3": 0.9755979938271605,
                      "1-2": 0.9444444444444444,
                      "1-3": 0.9564525462962963,
                      "2-3": 0.9392843364197531
                    },
                    "recall_pct": {
                      "0": 65.27777777777777,
                      "1": 83.33333333333333,
                      "2": 45.138888888888886,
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
                "seed11-outer8": {
                  "C": {
                    "brier": 0.5378180836542218,
                    "confusion": [
                      [
                        84,
                        51,
                        8,
                        1
                      ],
                      [
                        2,
                        83,
                        45,
                        14
                      ],
                      [
                        7,
                        30,
                        87,
                        20
                      ],
                      [
                        3,
                        3,
                        22,
                        116
                      ]
                    ],
                    "correct": 370,
                    "counts": [
                      96,
                      167,
                      162,
                      151
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.340277777777778,
                      "cross_errors_saved": -111,
                      "feet_tongue_direct": 81.25,
                      "foot_tongue_auc": 88.54166666666667,
                      "group_accuracy": 80.72916666666667,
                      "group_errors": 111,
                      "hand_auc": 91.56539351851852,
                      "hand_pred_pct": 45.65972222222222,
                      "hand_to_other": 68,
                      "left_hits": 84,
                      "nll_group": 0.6553974130274214,
                      "nll_within": 0.5445606264117888,
                      "other_to_hand": 43,
                      "right_hits": 83,
                      "true_hand_direct": 76.38888888888889,
                      "within_auc": 90.0535300925926,
                      "within_blocked": 84,
                      "within_correct": 454,
                      "within_errors_saved": -95
                    },
                    "macro_f1_pct": 64.72075467060769,
                    "minimum_count_errors": 48,
                    "nll": 1.1999580394392102,
                    "pairwise_auc": {
                      "0-1": 0.9156539351851852,
                      "0-2": 0.9626736111111112,
                      "0-3": 0.9957079475308642,
                      "1-2": 0.7962480709876543,
                      "1-3": 0.9372588734567902,
                      "2-3": 0.8854166666666666
                    },
                    "recall_pct": {
                      "0": 58.333333333333336,
                      "1": 57.638888888888886,
                      "2": 60.416666666666664,
                      "3": 80.55555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.5260585835137476,
                    "confusion": [
                      [
                        78,
                        58,
                        6,
                        2
                      ],
                      [
                        2,
                        91,
                        35,
                        16
                      ],
                      [
                        7,
                        30,
                        75,
                        32
                      ],
                      [
                        6,
                        4,
                        11,
                        123
                      ]
                    ],
                    "correct": 367,
                    "counts": [
                      93,
                      183,
                      127,
                      173
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.0833333333333335,
                      "cross_errors_saved": -106,
                      "feet_tongue_direct": 81.94444444444444,
                      "foot_tongue_auc": 91.40625,
                      "group_accuracy": 81.59722222222223,
                      "group_errors": 106,
                      "hand_auc": 91.26639660493827,
                      "hand_pred_pct": 47.916666666666664,
                      "hand_to_other": 59,
                      "left_hits": 78,
                      "nll_group": 0.5722016804439979,
                      "nll_within": 0.5501578456156692,
                      "other_to_hand": 47,
                      "right_hits": 91,
                      "true_hand_direct": 75.69444444444444,
                      "within_auc": 91.33632330246914,
                      "within_blocked": 87,
                      "within_correct": 454,
                      "within_errors_saved": -103
                    },
                    "macro_f1_pct": 63.608338582426924,
                    "minimum_count_errors": 68,
                    "nll": 1.122359526059667,
                    "pairwise_auc": {
                      "0-1": 0.9126639660493827,
                      "0-2": 0.9714506172839507,
                      "0-3": 0.9956114969135802,
                      "1-2": 0.8191550925925926,
                      "1-3": 0.9438657407407407,
                      "2-3": 0.9140625
                    },
                    "recall_pct": {
                      "0": 54.166666666666664,
                      "1": 63.19444444444444,
                      "2": 52.083333333333336,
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
                    "brier": 0.492206165649282,
                    "confusion": [
                      [
                        98,
                        41,
                        4,
                        1
                      ],
                      [
                        2,
                        77,
                        52,
                        13
                      ],
                      [
                        7,
                        23,
                        99,
                        15
                      ],
                      [
                        4,
                        1,
                        24,
                        115
                      ]
                    ],
                    "correct": 389,
                    "counts": [
                      111,
                      142,
                      179,
                      144
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 6.076388888888889,
                      "cross_errors_saved": -105,
                      "feet_tongue_direct": 84.72222222222223,
                      "foot_tongue_auc": 91.87885802469135,
                      "group_accuracy": 81.77083333333333,
                      "group_errors": 105,
                      "hand_auc": 92.25501543209876,
                      "hand_pred_pct": 43.923611111111114,
                      "hand_to_other": 70,
                      "left_hits": 98,
                      "nll_group": 0.635037016364359,
                      "nll_within": 0.4634132481110737,
                      "other_to_hand": 35,
                      "right_hits": 77,
                      "true_hand_direct": 79.86111111111111,
                      "within_auc": 92.06693672839506,
                      "within_blocked": 85,
                      "within_correct": 474,
                      "within_errors_saved": -82
                    },
                    "macro_f1_pct": 67.96757991320686,
                    "minimum_count_errors": 35,
                    "nll": 1.0984502644754326,
                    "pairwise_auc": {
                      "0-1": 0.9225501543209876,
                      "0-2": 0.9730420524691358,
                      "0-3": 0.9959008487654321,
                      "1-2": 0.8312114197530864,
                      "1-3": 0.9512442129629629,
                      "2-3": 0.9187885802469136
                    },
                    "recall_pct": {
                      "0": 68.05555555555556,
                      "1": 53.47222222222222,
                      "2": 68.75,
                      "3": 79.86111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "R": {
                    "brier": 0.5086399828321504,
                    "confusion": [
                      [
                        90,
                        48,
                        5,
                        1
                      ],
                      [
                        2,
                        92,
                        41,
                        9
                      ],
                      [
                        9,
                        28,
                        88,
                        19
                      ],
                      [
                        5,
                        4,
                        21,
                        114
                      ]
                    ],
                    "correct": 384,
                    "counts": [
                      106,
                      172,
                      155,
                      143
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.7361111111111112,
                      "cross_errors_saved": -102,
                      "feet_tongue_direct": 82.98611111111111,
                      "foot_tongue_auc": 91.015625,
                      "group_accuracy": 82.29166666666667,
                      "group_errors": 102,
                      "hand_auc": 92.35628858024691,
                      "hand_pred_pct": 48.263888888888886,
                      "hand_to_other": 56,
                      "left_hits": 90,
                      "nll_group": 0.575934912179704,
                      "nll_within": 0.4912657862774546,
                      "other_to_hand": 46,
                      "right_hits": 92,
                      "true_hand_direct": 78.47222222222223,
                      "within_auc": 91.68595679012346,
                      "within_blocked": 81,
                      "within_correct": 465,
                      "within_errors_saved": -90
                    },
                    "macro_f1_pct": 67.13330826656195,
                    "minimum_count_errors": 39,
                    "nll": 1.0672006984571587,
                    "pairwise_auc": {
                      "0-1": 0.9235628858024691,
                      "0-2": 0.9651813271604939,
                      "0-3": 0.9969618055555556,
                      "1-2": 0.8109567901234568,
                      "1-3": 0.9485435956790124,
                      "2-3": 0.91015625
                    },
                    "recall_pct": {
                      "0": 62.5,
                      "1": 63.888888888888886,
                      "2": 61.111111111111114,
                      "3": 79.16666666666667
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "T": {
                    "brier": 0.5291891451980572,
                    "confusion": [
                      [
                        81,
                        53,
                        8,
                        2
                      ],
                      [
                        2,
                        81,
                        47,
                        14
                      ],
                      [
                        5,
                        21,
                        102,
                        16
                      ],
                      [
                        2,
                        1,
                        26,
                        115
                      ]
                    ],
                    "correct": 379,
                    "counts": [
                      90,
                      156,
                      183,
                      147
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 7.291666666666667,
                      "cross_errors_saved": -100,
                      "feet_tongue_direct": 84.02777777777777,
                      "foot_tongue_auc": 91.95601851851852,
                      "group_accuracy": 82.63888888888889,
                      "group_errors": 100,
                      "hand_auc": 91.7824074074074,
                      "hand_pred_pct": 42.708333333333336,
                      "hand_to_other": 71,
                      "left_hits": 81,
                      "nll_group": 0.688338874800064,
                      "nll_within": 0.5207819241419513,
                      "other_to_hand": 29,
                      "right_hits": 81,
                      "true_hand_direct": 77.08333333333333,
                      "within_auc": 91.86921296296296,
                      "within_blocked": 85,
                      "within_correct": 464,
                      "within_errors_saved": -97
                    },
                    "macro_f1_pct": 66.16347275474297,
                    "minimum_count_errors": 54,
                    "nll": 1.2091207989420154,
                    "pairwise_auc": {
                      "0-1": 0.9178240740740741,
                      "0-2": 0.9771412037037037,
                      "0-3": 0.9956597222222222,
                      "1-2": 0.8308256172839507,
                      "1-3": 0.9371624228395061,
                      "2-3": 0.9195601851851852
                    },
                    "recall_pct": {
                      "0": 56.25,
                      "1": 56.25,
                      "2": 70.83333333333333,
                      "3": 79.86111111111111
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
                "R-C": false,
                "R-M4": false,
                "R-P": true
              },
              "interpretation": {
                "expansion_reviewable": false,
                "interaction_pp": {
                  "by_person": {
                    "0": 3.4722222222222223,
                    "1": 1.0416666666666667,
                    "2": -3.6458333333333335,
                    "3": -0.78125,
                    "4": 0.9548611111111112,
                    "5": -2.0833333333333335,
                    "6": -5.381944444444445,
                    "7": 0.6944444444444444,
                    "8": 0.1736111111111111
                  },
                  "by_seed": {
                    "10": 0.5208333333333334,
                    "11": -1.7554012345679013
                  },
                  "leave_one_out_pp": {
                    "0": -1.1284722222222223,
                    "1": -0.8246527777777778,
                    "2": -0.2387152777777778,
                    "3": -0.5967881944444444,
                    "4": -0.8138020833333334,
                    "5": -0.4340277777777778,
                    "6": -0.021701388888888888,
                    "7": -0.78125,
                    "8": -0.7161458333333334
                  },
                  "mean": -0.6172839506172839
                },
                "left_cost_review": false,
                "mechanism": true,
                "primary_gates": false,
                "reflection_hand_auc_pp": {
                  "by_person": {
                    "0": 0.6570698302469136,
                    "1": 0.0349633487654321,
                    "2": 2.2629726080246915,
                    "3": 0.5606192129629629,
                    "4": -0.23148148148148148,
                    "5": 1.4178240740740742,
                    "6": 0.8547935956790124,
                    "7": 0.09524498456790123,
                    "8": 0.6896219135802469
                  },
                  "by_seed": {
                    "10": 0.6488983196159122,
                    "11": 0.760352366255144
                  },
                  "checks": {
                    "contexts": true,
                    "loo_positive": true,
                    "minimum": true,
                    "seed_positive": true
                  },
                  "contexts": {
                    "P-T": 0.6880144032921811,
                    "R-C": 0.7212362825788752
                  },
                  "leave_one_out_pp": {
                    "0": 0.7105697820216049,
                    "1": 0.7883330922067902,
                    "2": 0.5098319347993827,
                    "3": 0.7226261091820988,
                    "4": 0.8216386959876543,
                    "5": 0.6154755015432098,
                    "6": 0.6858543113425926,
                    "7": 0.7807978877314815,
                    "8": 0.7065007716049383
                  },
                  "mean": 0.7046253429355281,
                  "passed": true
                },
                "simple_guard": true,
                "specific_support": false,
                "temporal_group_cost_pp": {
                  "by_person": {
                    "0": -1.9965277777777777,
                    "1": 4.861111111111111,
                    "2": -0.9548611111111112,
                    "3": 1.6927083333333333,
                    "4": 1.6927083333333333,
                    "5": 3.298611111111111,
                    "6": 3.9930555555555554,
                    "7": -0.2604166666666667,
                    "8": -0.6076388888888888
                  },
                  "by_seed": {
                    "10": 1.282793209876543,
                    "11": 1.3213734567901234
                  },
                  "checks": {
                    "contexts": true,
                    "loo_positive": true,
                    "minimum": true,
                    "seed_positive": true
                  },
                  "contexts": {
                    "C-T": 0.9645061728395061,
                    "R-P": 1.6396604938271604
                  },
                  "leave_one_out_pp": {
                    "0": 1.7144097222222223,
                    "1": 0.8572048611111112,
                    "2": 1.5842013888888888,
                    "3": 1.2532552083333333,
                    "4": 1.2532552083333333,
                    "5": 1.0525173611111112,
                    "6": 0.9657118055555556,
                    "7": 1.4973958333333333,
                    "8": 1.5407986111111112
                  },
                  "mean": 1.3020833333333333,
                  "passed": true
                },
                "whole_utility": false
              },
              "outcome": "NO_SIGNAL",
              "peak_mib": {
                "C": 1573,
                "M4": 1333,
                "P": 1593,
                "R": 1593,
                "T": 1589
              },
              "secondary_differences": {
                "abs_hand_bias_pp_C-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.1284722222222223,
                    "1": 6.857638888888889,
                    "2": -1.4756944444444444,
                    "3": 0.6944444444444444,
                    "4": 1.1284722222222223,
                    "5": -0.3472222222222222,
                    "6": 2.2569444444444446,
                    "7": -0.2604166666666667,
                    "8": 2.2569444444444446
                  },
                  "by_seed": {
                    "10": -0.13503086419753085,
                    "11": 2.8549382716049383
                  },
                  "mean": 1.3599537037037037
                },
                "abs_hand_bias_pp_P-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": -1.5625,
                    "1": 9.635416666666666,
                    "2": 1.5625,
                    "3": -1.5625,
                    "4": 2.951388888888889,
                    "5": 4.774305555555555,
                    "6": 12.67361111111111,
                    "7": -1.3888888888888888,
                    "8": 0.4340277777777778
                  },
                  "by_seed": {
                    "10": 3.3757716049382718,
                    "11": 2.7391975308641974
                  },
                  "mean": 3.0574845679012346
                },
                "abs_hand_bias_pp_P-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.4340277777777778,
                    "1": 16.493055555555557,
                    "2": 0.08680555555555555,
                    "3": -0.8680555555555556,
                    "4": 4.079861111111111,
                    "5": 4.427083333333333,
                    "6": 14.930555555555555,
                    "7": -1.6493055555555556,
                    "8": 2.6909722222222223
                  },
                  "by_seed": {
                    "10": 3.240740740740741,
                    "11": 5.594135802469136
                  },
                  "mean": 4.417438271604938
                },
                "abs_hand_bias_pp_P-T": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.6076388888888888,
                    "1": 3.0381944444444446,
                    "2": 1.0416666666666667,
                    "3": 3.8194444444444446,
                    "4": -0.08680555555555555,
                    "5": 0.8680555555555556,
                    "6": 5.121527777777778,
                    "7": -1.8229166666666667,
                    "8": 0.1736111111111111
                  },
                  "by_seed": {
                    "10": 1.2152777777777777,
                    "11": 1.6203703703703705
                  },
                  "mean": 1.4178240740740742
                },
                "abs_hand_bias_pp_R-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.6493055555555556,
                    "1": 3.732638888888889,
                    "2": 2.6041666666666665,
                    "3": -2.517361111111111,
                    "4": 0.8680555555555556,
                    "5": -1.7361111111111112,
                    "6": 1.9965277777777777,
                    "7": 0.9548611111111112,
                    "8": -0.8680555555555556
                  },
                  "by_seed": {
                    "10": 2.0833333333333335,
                    "11": -0.5979938271604939
                  },
                  "mean": 0.7426697530864198
                },
                "abs_hand_bias_pp_R-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 2.7777777777777777,
                    "1": 10.590277777777779,
                    "2": 1.1284722222222223,
                    "3": -1.8229166666666667,
                    "4": 1.9965277777777777,
                    "5": -2.0833333333333335,
                    "6": 4.253472222222222,
                    "7": 0.6944444444444444,
                    "8": 1.3888888888888888
                  },
                  "by_seed": {
                    "10": 1.9483024691358024,
                    "11": 2.2569444444444446
                  },
                  "mean": 2.1026234567901234
                },
                "abs_hand_bias_pp_R-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": 3.2118055555555554,
                    "1": -5.902777777777778,
                    "2": 1.0416666666666667,
                    "3": -0.9548611111111112,
                    "4": -2.0833333333333335,
                    "5": -6.510416666666667,
                    "6": -10.677083333333334,
                    "7": 2.34375,
                    "8": -1.3020833333333333
                  },
                  "by_seed": {
                    "10": -1.2924382716049383,
                    "11": -3.3371913580246915
                  },
                  "mean": -2.314814814814815
                },
                "abs_hand_bias_pp_R-T": {
                  "both_positive": false,
                  "by_person": {
                    "0": 3.8194444444444446,
                    "1": -2.8645833333333335,
                    "2": 2.0833333333333335,
                    "3": 2.8645833333333335,
                    "4": -2.170138888888889,
                    "5": -5.642361111111111,
                    "6": -5.555555555555555,
                    "7": 0.5208333333333334,
                    "8": -1.1284722222222223
                  },
                  "by_seed": {
                    "10": -0.07716049382716049,
                    "11": -1.716820987654321
                  },
                  "mean": -0.8969907407407407
                },
                "abs_hand_bias_pp_T-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": -2.170138888888889,
                    "1": 6.597222222222222,
                    "2": 0.5208333333333334,
                    "3": -5.381944444444445,
                    "4": 3.0381944444444446,
                    "5": 3.90625,
                    "6": 7.552083333333333,
                    "7": 0.4340277777777778,
                    "8": 0.2604166666666667
                  },
                  "by_seed": {
                    "10": 2.1604938271604937,
                    "11": 1.1188271604938271
                  },
                  "mean": 1.6396604938271604
                },
                "abs_hand_bias_pp_T-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -1.0416666666666667,
                    "1": 13.45486111111111,
                    "2": -0.9548611111111112,
                    "3": -4.6875,
                    "4": 4.166666666666667,
                    "5": 3.5590277777777777,
                    "6": 9.809027777777779,
                    "7": 0.1736111111111111,
                    "8": 2.517361111111111
                  },
                  "by_seed": {
                    "10": 2.025462962962963,
                    "11": 3.9737654320987654
                  },
                  "mean": 2.9996141975308643
                },
                "cross_errors_saved_C-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 3.5,
                    "1": -16.5,
                    "2": -6.5,
                    "3": 2.0,
                    "4": -2.5,
                    "5": -2.0,
                    "6": -7.0,
                    "7": 8.5,
                    "8": 3.0
                  },
                  "by_seed": {
                    "10": 2.7777777777777777,
                    "11": -6.666666666666667
                  },
                  "mean": -1.9444444444444444
                },
                "cross_errors_saved_P-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 13.0,
                    "1": -31.5,
                    "2": 11.0,
                    "3": -4.0,
                    "4": -10.0,
                    "5": -14.5,
                    "6": -28.0,
                    "7": 0.0,
                    "8": 1.5
                  },
                  "by_seed": {
                    "10": -10.333333333333334,
                    "11": -3.5555555555555554
                  },
                  "mean": -6.944444444444445
                },
                "cross_errors_saved_P-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 16.5,
                    "1": -48.0,
                    "2": 4.5,
                    "3": -2.0,
                    "4": -12.5,
                    "5": -16.5,
                    "6": -35.0,
                    "7": 8.5,
                    "8": 4.5
                  },
                  "by_seed": {
                    "10": -7.555555555555555,
                    "11": -10.222222222222221
                  },
                  "mean": -8.88888888888889
                },
                "cross_errors_saved_P-T": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.5,
                    "1": -3.5,
                    "2": 3.0,
                    "3": 11.0,
                    "4": 2.5,
                    "5": -1.0,
                    "6": -21.5,
                    "7": 0.5,
                    "8": -5.0
                  },
                  "by_seed": {
                    "10": -1.2222222222222223,
                    "11": -1.5555555555555556
                  },
                  "mean": -1.3888888888888888
                },
                "cross_errors_saved_R-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.5,
                    "1": -3.5,
                    "2": 8.0,
                    "3": 0.5,
                    "4": -3.0,
                    "5": 10.0,
                    "6": 11.5,
                    "7": -3.5,
                    "8": 1.0
                  },
                  "by_seed": {
                    "10": -4.666666666666667,
                    "11": 9.666666666666666
                  },
                  "mean": 2.5
                },
                "cross_errors_saved_R-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 5.0,
                    "1": -20.0,
                    "2": 1.5,
                    "3": 2.5,
                    "4": -5.5,
                    "5": 8.0,
                    "6": 4.5,
                    "7": 5.0,
                    "8": 4.0
                  },
                  "by_seed": {
                    "10": -1.8888888888888888,
                    "11": 3.0
                  },
                  "mean": 0.5555555555555556
                },
                "cross_errors_saved_R-P": {
                  "both_positive": true,
                  "by_person": {
                    "0": -11.5,
                    "1": 28.0,
                    "2": -3.0,
                    "3": 4.5,
                    "4": 7.0,
                    "5": 24.5,
                    "6": 39.5,
                    "7": -3.5,
                    "8": -0.5
                  },
                  "by_seed": {
                    "10": 5.666666666666667,
                    "11": 13.222222222222221
                  },
                  "mean": 9.444444444444445
                },
                "cross_errors_saved_R-T": {
                  "both_positive": true,
                  "by_person": {
                    "0": -10.0,
                    "1": 24.5,
                    "2": 0.0,
                    "3": 15.5,
                    "4": 9.5,
                    "5": 23.5,
                    "6": 18.0,
                    "7": -3.0,
                    "8": -5.5
                  },
                  "by_seed": {
                    "10": 4.444444444444445,
                    "11": 11.666666666666666
                  },
                  "mean": 8.055555555555555
                },
                "cross_errors_saved_T-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 11.5,
                    "1": -28.0,
                    "2": 8.0,
                    "3": -15.0,
                    "4": -12.5,
                    "5": -13.5,
                    "6": -6.5,
                    "7": -0.5,
                    "8": 6.5
                  },
                  "by_seed": {
                    "10": -9.11111111111111,
                    "11": -2.0
                  },
                  "mean": -5.555555555555555
                },
                "cross_errors_saved_T-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 15.0,
                    "1": -44.5,
                    "2": 1.5,
                    "3": -13.0,
                    "4": -15.0,
                    "5": -15.5,
                    "6": -13.5,
                    "7": 8.0,
                    "8": 9.5
                  },
                  "by_seed": {
                    "10": -6.333333333333333,
                    "11": -8.666666666666666
                  },
                  "mean": -7.5
                },
                "feet_tongue_direct_C-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.5208333333333334,
                    "1": 0.6944444444444444,
                    "2": -0.3472222222222222,
                    "3": -1.9097222222222223,
                    "4": 0.1736111111111111,
                    "5": 0.3472222222222222,
                    "6": 0.0,
                    "7": -0.5208333333333334,
                    "8": -0.1736111111111111
                  },
                  "by_seed": {
                    "10": -0.6558641975308642,
                    "11": 0.15432098765432098
                  },
                  "mean": -0.2507716049382716
                },
                "feet_tongue_direct_P-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": 2.2569444444444446,
                    "1": 0.3472222222222222,
                    "2": -1.3888888888888888,
                    "3": 1.5625,
                    "4": -2.7777777777777777,
                    "5": -4.166666666666667,
                    "6": -1.0416666666666667,
                    "7": 2.7777777777777777,
                    "8": 5.381944444444445
                  },
                  "by_seed": {
                    "10": 0.07716049382716049,
                    "11": 0.5787037037037037
                  },
                  "mean": 0.3279320987654321
                },
                "feet_tongue_direct_P-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.7361111111111112,
                    "1": 1.0416666666666667,
                    "2": -1.7361111111111112,
                    "3": -0.3472222222222222,
                    "4": -2.6041666666666665,
                    "5": -3.8194444444444446,
                    "6": -1.0416666666666667,
                    "7": 2.2569444444444446,
                    "8": 5.208333333333333
                  },
                  "by_seed": {
                    "10": -0.5787037037037037,
                    "11": 0.7330246913580247
                  },
                  "mean": 0.07716049382716049
                },
                "feet_tongue_direct_P-T": {
                  "both_positive": true,
                  "by_person": {
                    "0": 2.951388888888889,
                    "1": 5.208333333333333,
                    "2": -0.8680555555555556,
                    "3": 1.2152777777777777,
                    "4": -0.6944444444444444,
                    "5": -0.8680555555555556,
                    "6": 2.0833333333333335,
                    "7": 1.3888888888888888,
                    "8": 0.8680555555555556
                  },
                  "by_seed": {
                    "10": 0.7330246913580247,
                    "11": 1.7746913580246915
                  },
                  "mean": 1.253858024691358
                },
                "feet_tongue_direct_R-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.0,
                    "1": 0.3472222222222222,
                    "2": 0.3472222222222222,
                    "3": 3.125,
                    "4": 0.3472222222222222,
                    "5": -2.4305555555555554,
                    "6": -0.5208333333333334,
                    "7": 1.0416666666666667,
                    "8": 0.3472222222222222
                  },
                  "by_seed": {
                    "10": 0.3472222222222222,
                    "11": 0.23148148148148148
                  },
                  "mean": 0.28935185185185186
                },
                "feet_tongue_direct_R-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.5208333333333334,
                    "1": 1.0416666666666667,
                    "2": 0.0,
                    "3": 1.2152777777777777,
                    "4": 0.5208333333333334,
                    "5": -2.0833333333333335,
                    "6": -0.5208333333333334,
                    "7": 0.5208333333333334,
                    "8": 0.1736111111111111
                  },
                  "by_seed": {
                    "10": -0.30864197530864196,
                    "11": 0.38580246913580246
                  },
                  "mean": 0.038580246913580245
                },
                "feet_tongue_direct_R-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -2.2569444444444446,
                    "1": 0.0,
                    "2": 1.7361111111111112,
                    "3": 1.5625,
                    "4": 3.125,
                    "5": 1.7361111111111112,
                    "6": 0.5208333333333334,
                    "7": -1.7361111111111112,
                    "8": -5.034722222222222
                  },
                  "by_seed": {
                    "10": 0.2700617283950617,
                    "11": -0.3472222222222222
                  },
                  "mean": -0.038580246913580245
                },
                "feet_tongue_direct_R-T": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.6944444444444444,
                    "1": 5.208333333333333,
                    "2": 0.8680555555555556,
                    "3": 2.7777777777777777,
                    "4": 2.4305555555555554,
                    "5": 0.8680555555555556,
                    "6": 2.6041666666666665,
                    "7": -0.3472222222222222,
                    "8": -4.166666666666667
                  },
                  "by_seed": {
                    "10": 1.0030864197530864,
                    "11": 1.4274691358024691
                  },
                  "mean": 1.2152777777777777
                },
                "feet_tongue_direct_T-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.6944444444444444,
                    "1": -4.861111111111111,
                    "2": -0.5208333333333334,
                    "3": 0.3472222222222222,
                    "4": -2.0833333333333335,
                    "5": -3.298611111111111,
                    "6": -3.125,
                    "7": 1.3888888888888888,
                    "8": 4.513888888888889
                  },
                  "by_seed": {
                    "10": -0.6558641975308642,
                    "11": -1.1959876543209877
                  },
                  "mean": -0.9259259259259259
                },
                "feet_tongue_direct_T-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.2152777777777777,
                    "1": -4.166666666666667,
                    "2": -0.8680555555555556,
                    "3": -1.5625,
                    "4": -1.9097222222222223,
                    "5": -2.951388888888889,
                    "6": -3.125,
                    "7": 0.8680555555555556,
                    "8": 4.340277777777778
                  },
                  "by_seed": {
                    "10": -1.3117283950617284,
                    "11": -1.0416666666666667
                  },
                  "mean": -1.1766975308641976
                },
                "foot_tongue_auc_C-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.4581404320987654,
                    "1": 0.6823881172839507,
                    "2": -0.1880787037037037,
                    "3": -0.7089120370370371,
                    "4": -1.099537037037037,
                    "5": -0.14467592592592593,
                    "6": 0.13020833333333334,
                    "7": 0.7233796296296297,
                    "8": -1.408179012345679
                  },
                  "by_seed": {
                    "10": -0.009109224965706448,
                    "11": -0.5401234567901234
                  },
                  "mean": -0.274616340877915
                },
                "foot_tongue_auc_P-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.3406635802469136,
                    "1": -0.4557291666666667,
                    "2": -0.1398533950617284,
                    "3": -1.8180941358024691,
                    "4": 1.798804012345679,
                    "5": -2.5559413580246915,
                    "6": -1.2176890432098766,
                    "7": 1.4250578703703705,
                    "8": 3.286554783950617
                  },
                  "by_seed": {
                    "10": -0.2995327503429355,
                    "11": 0.6692601165980796
                  },
                  "mean": 0.184863683127572
                },
                "foot_tongue_auc_P-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.8825231481481481,
                    "1": 0.22665895061728394,
                    "2": -0.3279320987654321,
                    "3": -2.5270061728395063,
                    "4": 0.699266975308642,
                    "5": -2.700617283950617,
                    "6": -1.087480709876543,
                    "7": 2.1484375,
                    "8": 1.8783757716049383
                  },
                  "by_seed": {
                    "10": -0.30864197530864196,
                    "11": 0.1291366598079561
                  },
                  "mean": -0.08975265775034294
                },
                "foot_tongue_auc_P-T": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.673418209876543,
                    "1": 3.763985339506173,
                    "2": -0.3014081790123457,
                    "3": -0.1519097222222222,
                    "4": 0.3785686728395062,
                    "5": -1.0054976851851851,
                    "6": -0.007233796296296296,
                    "7": 0.15432098765432098,
                    "8": -0.42920524691358025
                  },
                  "by_seed": {
                    "10": -0.1623585390946502,
                    "11": 1.0679226680384089
                  },
                  "mean": 0.4527820644718793
                },
                "foot_tongue_auc_R-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.3478973765432098,
                    "1": 1.181520061728395,
                    "2": 0.42920524691358025,
                    "3": 0.5835262345679012,
                    "4": 0.6606867283950617,
                    "5": -0.26765046296296297,
                    "6": -0.21942515432098766,
                    "7": -0.4581404320987654,
                    "8": 1.4250578703703705
                  },
                  "by_seed": {
                    "10": 0.23148148148148148,
                    "11": 0.8091135116598079
                  },
                  "mean": 0.5202974965706447
                },
                "foot_tongue_auc_R-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.8897569444444444,
                    "1": 1.8639081790123457,
                    "2": 0.24112654320987653,
                    "3": -0.1253858024691358,
                    "4": -0.43885030864197533,
                    "5": -0.4123263888888889,
                    "6": -0.08921682098765432,
                    "7": 0.2652391975308642,
                    "8": 0.016878858024691357
                  },
                  "by_seed": {
                    "10": 0.22237225651577502,
                    "11": 0.2689900548696845
                  },
                  "mean": 0.24568115569272977
                },
                "foot_tongue_auc_R-P": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.007233796296296296,
                    "1": 1.6372492283950617,
                    "2": 0.5690586419753086,
                    "3": 2.4016203703703702,
                    "4": -1.1381172839506173,
                    "5": 2.2882908950617282,
                    "6": 0.9982638888888888,
                    "7": -1.8831983024691359,
                    "8": -1.8614969135802468
                  },
                  "by_seed": {
                    "10": 0.531014231824417,
                    "11": 0.1398533950617284
                  },
                  "mean": 0.3354338134430727
                },
                "foot_tongue_auc_R-T": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.6806520061728396,
                    "1": 5.401234567901234,
                    "2": 0.26765046296296297,
                    "3": 2.2497106481481484,
                    "4": -0.7595486111111112,
                    "5": 1.282793209876543,
                    "6": 0.9910300925925926,
                    "7": -1.7288773148148149,
                    "8": -2.290702160493827
                  },
                  "by_seed": {
                    "10": 0.3686556927297668,
                    "11": 1.207776063100137
                  },
                  "mean": 0.788215877914952
                },
                "foot_tongue_auc_T-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.33275462962962965,
                    "1": -4.219714506172839,
                    "2": 0.1615547839506173,
                    "3": -1.6661844135802468,
                    "4": 1.4202353395061729,
                    "5": -1.5504436728395061,
                    "6": -1.2104552469135803,
                    "7": 1.2707368827160495,
                    "8": 3.7157600308641974
                  },
                  "by_seed": {
                    "10": -0.13717421124828533,
                    "11": -0.3986625514403292
                  },
                  "mean": -0.2679183813443073
                },
                "foot_tongue_auc_T-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.7908950617283951,
                    "1": -3.537326388888889,
                    "2": -0.02652391975308642,
                    "3": -2.375096450617284,
                    "4": 0.3206983024691358,
                    "5": -1.6951195987654322,
                    "6": -1.0802469135802468,
                    "7": 1.994116512345679,
                    "8": 2.3075810185185186
                  },
                  "by_seed": {
                    "10": -0.14628343621399176,
                    "11": -0.9387860082304527
                  },
                  "mean": -0.5425347222222222
                },
                "group_accuracy_C-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.6076388888888888,
                    "1": -2.8645833333333335,
                    "2": -1.1284722222222223,
                    "3": 0.3472222222222222,
                    "4": -0.4340277777777778,
                    "5": -0.3472222222222222,
                    "6": -1.2152777777777777,
                    "7": 1.4756944444444444,
                    "8": 0.5208333333333334
                  },
                  "by_seed": {
                    "10": 0.48225308641975306,
                    "11": -1.1574074074074074
                  },
                  "mean": -0.33757716049382713
                },
                "group_accuracy_P-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 2.2569444444444446,
                    "1": -5.46875,
                    "2": 1.9097222222222223,
                    "3": -0.6944444444444444,
                    "4": -1.7361111111111112,
                    "5": -2.517361111111111,
                    "6": -4.861111111111111,
                    "7": 0.0,
                    "8": 0.2604166666666667
                  },
                  "by_seed": {
                    "10": -1.7939814814814814,
                    "11": -0.6172839506172839
                  },
                  "mean": -1.2056327160493827
                },
                "group_accuracy_P-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 2.8645833333333335,
                    "1": -8.333333333333334,
                    "2": 0.78125,
                    "3": -0.3472222222222222,
                    "4": -2.170138888888889,
                    "5": -2.8645833333333335,
                    "6": -6.076388888888889,
                    "7": 1.4756944444444444,
                    "8": 0.78125
                  },
                  "by_seed": {
                    "10": -1.3117283950617284,
                    "11": -1.7746913580246915
                  },
                  "mean": -1.5432098765432098
                },
                "group_accuracy_P-T": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.2604166666666667,
                    "1": -0.6076388888888888,
                    "2": 0.5208333333333334,
                    "3": 1.9097222222222223,
                    "4": 0.4340277777777778,
                    "5": -0.1736111111111111,
                    "6": -3.732638888888889,
                    "7": 0.08680555555555555,
                    "8": -0.8680555555555556
                  },
                  "by_seed": {
                    "10": -0.21219135802469136,
                    "11": -0.2700617283950617
                  },
                  "mean": -0.24112654320987653
                },
                "group_accuracy_R-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.2604166666666667,
                    "1": -0.6076388888888888,
                    "2": 1.3888888888888888,
                    "3": 0.08680555555555555,
                    "4": -0.5208333333333334,
                    "5": 1.7361111111111112,
                    "6": 1.9965277777777777,
                    "7": -0.6076388888888888,
                    "8": 0.1736111111111111
                  },
                  "by_seed": {
                    "10": -0.8101851851851852,
                    "11": 1.6782407407407407
                  },
                  "mean": 0.4340277777777778
                },
                "group_accuracy_R-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.8680555555555556,
                    "1": -3.4722222222222223,
                    "2": 0.2604166666666667,
                    "3": 0.4340277777777778,
                    "4": -0.9548611111111112,
                    "5": 1.3888888888888888,
                    "6": 0.78125,
                    "7": 0.8680555555555556,
                    "8": 0.6944444444444444
                  },
                  "by_seed": {
                    "10": -0.3279320987654321,
                    "11": 0.5208333333333334
                  },
                  "mean": 0.09645061728395062
                },
                "group_accuracy_R-P": {
                  "both_positive": true,
                  "by_person": {
                    "0": -1.9965277777777777,
                    "1": 4.861111111111111,
                    "2": -0.5208333333333334,
                    "3": 0.78125,
                    "4": 1.2152777777777777,
                    "5": 4.253472222222222,
                    "6": 6.857638888888889,
                    "7": -0.6076388888888888,
                    "8": -0.08680555555555555
                  },
                  "by_seed": {
                    "10": 0.9837962962962963,
                    "11": 2.2955246913580245
                  },
                  "mean": 1.6396604938271604
                },
                "group_accuracy_R-T": {
                  "both_positive": true,
                  "by_person": {
                    "0": -1.7361111111111112,
                    "1": 4.253472222222222,
                    "2": 0.0,
                    "3": 2.6909722222222223,
                    "4": 1.6493055555555556,
                    "5": 4.079861111111111,
                    "6": 3.125,
                    "7": -0.5208333333333334,
                    "8": -0.9548611111111112
                  },
                  "by_seed": {
                    "10": 0.7716049382716049,
                    "11": 2.025462962962963
                  },
                  "mean": 1.398533950617284
                },
                "group_accuracy_T-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.9965277777777777,
                    "1": -4.861111111111111,
                    "2": 1.3888888888888888,
                    "3": -2.6041666666666665,
                    "4": -2.170138888888889,
                    "5": -2.34375,
                    "6": -1.1284722222222223,
                    "7": -0.08680555555555555,
                    "8": 1.1284722222222223
                  },
                  "by_seed": {
                    "10": -1.5817901234567902,
                    "11": -0.3472222222222222
                  },
                  "mean": -0.9645061728395061
                },
                "group_accuracy_T-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 2.6041666666666665,
                    "1": -7.725694444444445,
                    "2": 0.2604166666666667,
                    "3": -2.2569444444444446,
                    "4": -2.6041666666666665,
                    "5": -2.6909722222222223,
                    "6": -2.34375,
                    "7": 1.3888888888888888,
                    "8": 1.6493055555555556
                  },
                  "by_seed": {
                    "10": -1.099537037037037,
                    "11": -1.5046296296296295
                  },
                  "mean": -1.3020833333333333
                },
                "group_errors_C-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -3.5,
                    "1": 16.5,
                    "2": 6.5,
                    "3": -2.0,
                    "4": 2.5,
                    "5": 2.0,
                    "6": 7.0,
                    "7": -8.5,
                    "8": -3.0
                  },
                  "by_seed": {
                    "10": -2.7777777777777777,
                    "11": 6.666666666666667
                  },
                  "mean": 1.9444444444444444
                },
                "group_errors_P-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": -13.0,
                    "1": 31.5,
                    "2": -11.0,
                    "3": 4.0,
                    "4": 10.0,
                    "5": 14.5,
                    "6": 28.0,
                    "7": 0.0,
                    "8": -1.5
                  },
                  "by_seed": {
                    "10": 10.333333333333334,
                    "11": 3.5555555555555554
                  },
                  "mean": 6.944444444444445
                },
                "group_errors_P-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -16.5,
                    "1": 48.0,
                    "2": -4.5,
                    "3": 2.0,
                    "4": 12.5,
                    "5": 16.5,
                    "6": 35.0,
                    "7": -8.5,
                    "8": -4.5
                  },
                  "by_seed": {
                    "10": 7.555555555555555,
                    "11": 10.222222222222221
                  },
                  "mean": 8.88888888888889
                },
                "group_errors_P-T": {
                  "both_positive": true,
                  "by_person": {
                    "0": -1.5,
                    "1": 3.5,
                    "2": -3.0,
                    "3": -11.0,
                    "4": -2.5,
                    "5": 1.0,
                    "6": 21.5,
                    "7": -0.5,
                    "8": 5.0
                  },
                  "by_seed": {
                    "10": 1.2222222222222223,
                    "11": 1.5555555555555556
                  },
                  "mean": 1.3888888888888888
                },
                "group_errors_R-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.5,
                    "1": 3.5,
                    "2": -8.0,
                    "3": -0.5,
                    "4": 3.0,
                    "5": -10.0,
                    "6": -11.5,
                    "7": 3.5,
                    "8": -1.0
                  },
                  "by_seed": {
                    "10": 4.666666666666667,
                    "11": -9.666666666666666
                  },
                  "mean": -2.5
                },
                "group_errors_R-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -5.0,
                    "1": 20.0,
                    "2": -1.5,
                    "3": -2.5,
                    "4": 5.5,
                    "5": -8.0,
                    "6": -4.5,
                    "7": -5.0,
                    "8": -4.0
                  },
                  "by_seed": {
                    "10": 1.8888888888888888,
                    "11": -3.0
                  },
                  "mean": -0.5555555555555556
                },
                "group_errors_R-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": 11.5,
                    "1": -28.0,
                    "2": 3.0,
                    "3": -4.5,
                    "4": -7.0,
                    "5": -24.5,
                    "6": -39.5,
                    "7": 3.5,
                    "8": 0.5
                  },
                  "by_seed": {
                    "10": -5.666666666666667,
                    "11": -13.222222222222221
                  },
                  "mean": -9.444444444444445
                },
                "group_errors_R-T": {
                  "both_positive": false,
                  "by_person": {
                    "0": 10.0,
                    "1": -24.5,
                    "2": 0.0,
                    "3": -15.5,
                    "4": -9.5,
                    "5": -23.5,
                    "6": -18.0,
                    "7": 3.0,
                    "8": 5.5
                  },
                  "by_seed": {
                    "10": -4.444444444444445,
                    "11": -11.666666666666666
                  },
                  "mean": -8.055555555555555
                },
                "group_errors_T-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": -11.5,
                    "1": 28.0,
                    "2": -8.0,
                    "3": 15.0,
                    "4": 12.5,
                    "5": 13.5,
                    "6": 6.5,
                    "7": 0.5,
                    "8": -6.5
                  },
                  "by_seed": {
                    "10": 9.11111111111111,
                    "11": 2.0
                  },
                  "mean": 5.555555555555555
                },
                "group_errors_T-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -15.0,
                    "1": 44.5,
                    "2": -1.5,
                    "3": 13.0,
                    "4": 15.0,
                    "5": 15.5,
                    "6": 13.5,
                    "7": -8.0,
                    "8": -9.5
                  },
                  "by_seed": {
                    "10": 6.333333333333333,
                    "11": 8.666666666666666
                  },
                  "mean": 7.5
                },
                "hand_auc_C-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.7764274691358025,
                    "1": 2.548707561728395,
                    "2": -1.0440779320987654,
                    "3": -1.0344328703703705,
                    "4": 0.7185570987654321,
                    "5": 0.18325617283950618,
                    "6": 0.2941743827160494,
                    "7": 0.014467592592592593,
                    "8": 0.07474922839506173
                  },
                  "by_seed": {
                    "10": 0.6730109739368999,
                    "11": -0.1103823731138546
                  },
                  "mean": 0.2813143004115226
                },
                "hand_auc_P-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": 5.114293981481482,
                    "1": -0.21942515432098766,
                    "2": 3.185281635802469,
                    "3": 0.894579475308642,
                    "4": -1.2731481481481481,
                    "5": 0.6462191358024691,
                    "6": -0.9042245370370371,
                    "7": 0.41473765432098764,
                    "8": 0.40750385802469136
                  },
                  "by_seed": {
                    "10": 1.145618998628258,
                    "11": 0.6912294238683128
                  },
                  "mean": 0.9184242112482853
                },
                "hand_auc_P-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 5.890721450617284,
                    "1": 2.3292824074074074,
                    "2": 2.1412037037037037,
                    "3": -0.1398533950617284,
                    "4": -0.5545910493827161,
                    "5": 0.8294753086419753,
                    "6": -0.6100501543209876,
                    "7": 0.42920524691358025,
                    "8": 0.48225308641975306
                  },
                  "by_seed": {
                    "10": 1.8186299725651578,
                    "11": 0.5808470507544582
                  },
                  "mean": 1.199738511659808
                },
                "hand_auc_P-T": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.7089120370370371,
                    "1": 1.3310185185185186,
                    "2": 1.6107253086419753,
                    "3": 0.05787037037037037,
                    "4": -0.5618248456790124,
                    "5": 1.2972608024691359,
                    "6": 0.5618248456790124,
                    "7": 0.3568672839506173,
                    "8": 0.8294753086419753
                  },
                  "by_seed": {
                    "10": 0.7683899176954733,
                    "11": 0.6076388888888888
                  },
                  "mean": 0.6880144032921811
                },
                "hand_auc_R-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.6052276234567902,
                    "1": -1.2610918209876543,
                    "2": 2.9152199074074074,
                    "3": 1.0633680555555556,
                    "4": 0.09886188271604938,
                    "5": 1.5383873456790123,
                    "6": 1.1477623456790123,
                    "7": -0.16637731481481483,
                    "8": 0.5497685185185185
                  },
                  "by_seed": {
                    "10": 0.5294067215363512,
                    "11": 0.9130658436213992
                  },
                  "mean": 0.7212362825788752
                },
                "hand_auc_R-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.3816550925925926,
                    "1": 1.2876157407407407,
                    "2": 1.871141975308642,
                    "3": 0.028935185185185185,
                    "4": 0.8174189814814815,
                    "5": 1.7216435185185186,
                    "6": 1.4419367283950617,
                    "7": -0.1519097222222222,
                    "8": 0.6245177469135802
                  },
                  "by_seed": {
                    "10": 1.202417695473251,
                    "11": 0.8026834705075446
                  },
                  "mean": 1.0025505829903978
                },
                "hand_auc_R-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -4.5090663580246915,
                    "1": -1.0416666666666667,
                    "2": -0.2700617283950617,
                    "3": 0.16878858024691357,
                    "4": 1.3720100308641976,
                    "5": 0.8921682098765432,
                    "6": 2.0519868827160495,
                    "7": -0.5811149691358025,
                    "8": 0.14226466049382716
                  },
                  "by_seed": {
                    "10": -0.6162122770919067,
                    "11": 0.22183641975308643
                  },
                  "mean": -0.19718792866941015
                },
                "hand_auc_R-T": {
                  "both_positive": true,
                  "by_person": {
                    "0": -3.8001543209876543,
                    "1": 0.28935185185185186,
                    "2": 1.3406635802469136,
                    "3": 0.22665895061728394,
                    "4": 0.8101851851851852,
                    "5": 2.189429012345679,
                    "6": 2.6138117283950617,
                    "7": -0.22424768518518517,
                    "8": 0.9717399691358025
                  },
                  "by_seed": {
                    "10": 0.15217764060356653,
                    "11": 0.8294753086419753
                  },
                  "mean": 0.4908264746227709
                },
                "hand_auc_T-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": 4.405381944444445,
                    "1": -1.5504436728395061,
                    "2": 1.5745563271604939,
                    "3": 0.8367091049382716,
                    "4": -0.7113233024691358,
                    "5": -0.6510416666666666,
                    "6": -1.4660493827160495,
                    "7": 0.05787037037037037,
                    "8": -0.42197145061728397
                  },
                  "by_seed": {
                    "10": 0.3772290809327846,
                    "11": 0.08359053497942387
                  },
                  "mean": 0.23040980795610425
                },
                "hand_auc_T-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 5.181809413580247,
                    "1": 0.9982638888888888,
                    "2": 0.5304783950617284,
                    "3": -0.19772376543209877,
                    "4": 0.007233796296296296,
                    "5": -0.4677854938271605,
                    "6": -1.171875,
                    "7": 0.07233796296296297,
                    "8": -0.3472222222222222
                  },
                  "by_seed": {
                    "10": 1.0502400548696844,
                    "11": -0.026791838134430725
                  },
                  "mean": 0.5117241083676269
                },
                "hand_pred_pct_C-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.1284722222222223,
                    "1": -6.857638888888889,
                    "2": 1.4756944444444444,
                    "3": -9.375,
                    "4": 1.1284722222222223,
                    "5": 0.3472222222222222,
                    "6": 2.2569444444444446,
                    "7": 0.2604166666666667,
                    "8": -2.2569444444444446
                  },
                  "by_seed": {
                    "10": -0.8294753086419753,
                    "11": -2.314814814814815
                  },
                  "mean": -1.572145061728395
                },
                "hand_pred_pct_P-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": 5.034722222222222,
                    "1": -9.635416666666666,
                    "2": 0.8680555555555556,
                    "3": -1.3888888888888888,
                    "4": 2.951388888888889,
                    "5": -4.774305555555555,
                    "6": 12.67361111111111,
                    "7": 2.0833333333333335,
                    "8": -0.4340277777777778
                  },
                  "by_seed": {
                    "10": 0.9452160493827161,
                    "11": 0.6944444444444444
                  },
                  "mean": 0.8198302469135802
                },
                "hand_pred_pct_P-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 3.90625,
                    "1": -16.493055555555557,
                    "2": 2.34375,
                    "3": -10.76388888888889,
                    "4": 4.079861111111111,
                    "5": -4.427083333333333,
                    "6": 14.930555555555555,
                    "7": 2.34375,
                    "8": -2.6909722222222223
                  },
                  "by_seed": {
                    "10": 0.11574074074074074,
                    "11": -1.6203703703703705
                  },
                  "mean": -0.7523148148148148
                },
                "hand_pred_pct_P-T": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.6076388888888888,
                    "1": -3.0381944444444446,
                    "2": 0.6944444444444444,
                    "3": -3.8194444444444446,
                    "4": -0.08680555555555555,
                    "5": -0.8680555555555556,
                    "6": 5.121527777777778,
                    "7": -3.0381944444444446,
                    "8": -0.1736111111111111
                  },
                  "by_seed": {
                    "10": 0.09645061728395062,
                    "11": -1.1188271604938271
                  },
                  "mean": -0.5111882716049383
                },
                "hand_pred_pct_R-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.6493055555555556,
                    "1": -3.732638888888889,
                    "2": -0.8680555555555556,
                    "3": 1.6493055555555556,
                    "4": 0.8680555555555556,
                    "5": 1.7361111111111112,
                    "6": 1.9965277777777777,
                    "7": -0.9548611111111112,
                    "8": 0.8680555555555556
                  },
                  "by_seed": {
                    "10": -0.8487654320987654,
                    "11": 0.8294753086419753
                  },
                  "mean": -0.009645061728395061
                },
                "hand_pred_pct_R-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -2.7777777777777777,
                    "1": -10.590277777777779,
                    "2": 0.6076388888888888,
                    "3": -7.725694444444445,
                    "4": 1.9965277777777777,
                    "5": 2.0833333333333335,
                    "6": 4.253472222222222,
                    "7": -0.6944444444444444,
                    "8": -1.3888888888888888
                  },
                  "by_seed": {
                    "10": -1.6782407407407407,
                    "11": -1.4853395061728396
                  },
                  "mean": -1.5817901234567902
                },
                "hand_pred_pct_R-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -6.684027777777778,
                    "1": 5.902777777777778,
                    "2": -1.7361111111111112,
                    "3": 3.0381944444444446,
                    "4": -2.0833333333333335,
                    "5": 6.510416666666667,
                    "6": -10.677083333333334,
                    "7": -3.0381944444444446,
                    "8": 1.3020833333333333
                  },
                  "by_seed": {
                    "10": -1.7939814814814814,
                    "11": 0.13503086419753085
                  },
                  "mean": -0.8294753086419753
                },
                "hand_pred_pct_R-T": {
                  "both_positive": false,
                  "by_person": {
                    "0": -6.076388888888889,
                    "1": 2.8645833333333335,
                    "2": -1.0416666666666667,
                    "3": -0.78125,
                    "4": -2.170138888888889,
                    "5": 5.642361111111111,
                    "6": -5.555555555555555,
                    "7": -6.076388888888889,
                    "8": 1.1284722222222223
                  },
                  "by_seed": {
                    "10": -1.6975308641975309,
                    "11": -0.9837962962962963
                  },
                  "mean": -1.3406635802469136
                },
                "hand_pred_pct_T-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": 4.427083333333333,
                    "1": -6.597222222222222,
                    "2": 0.1736111111111111,
                    "3": 2.4305555555555554,
                    "4": 3.0381944444444446,
                    "5": -3.90625,
                    "6": 7.552083333333333,
                    "7": 5.121527777777778,
                    "8": -0.2604166666666667
                  },
                  "by_seed": {
                    "10": 0.8487654320987654,
                    "11": 1.8132716049382716
                  },
                  "mean": 1.3310185185185186
                },
                "hand_pred_pct_T-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 3.298611111111111,
                    "1": -13.45486111111111,
                    "2": 1.6493055555555556,
                    "3": -6.944444444444445,
                    "4": 4.166666666666667,
                    "5": -3.5590277777777777,
                    "6": 9.809027777777779,
                    "7": 5.381944444444445,
                    "8": -2.517361111111111
                  },
                  "by_seed": {
                    "10": 0.019290123456790122,
                    "11": -0.5015432098765432
                  },
                  "mean": -0.24112654320987653
                },
                "hand_to_other_C-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.5,
                    "1": 28.0,
                    "2": -1.0,
                    "3": 26.0,
                    "4": -2.0,
                    "5": 0.0,
                    "6": -3.0,
                    "7": -5.0,
                    "8": 5.0
                  },
                  "by_seed": {
                    "10": 1.0,
                    "11": 10.0
                  },
                  "mean": 5.5
                },
                "hand_to_other_P-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -21.0,
                    "1": 43.5,
                    "2": -8.0,
                    "3": 6.0,
                    "4": -3.5,
                    "5": 21.0,
                    "6": -22.5,
                    "7": -6.0,
                    "8": 0.5
                  },
                  "by_seed": {
                    "10": 2.4444444444444446,
                    "11": -0.2222222222222222
                  },
                  "mean": 1.1111111111111112
                },
                "hand_to_other_P-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -19.5,
                    "1": 71.5,
                    "2": -9.0,
                    "3": 32.0,
                    "4": -5.5,
                    "5": 21.0,
                    "6": -25.5,
                    "7": -11.0,
                    "8": 5.5
                  },
                  "by_seed": {
                    "10": 3.4444444444444446,
                    "11": 9.777777777777779
                  },
                  "mean": 6.611111111111111
                },
                "hand_to_other_P-T": {
                  "both_positive": true,
                  "by_person": {
                    "0": -2.5,
                    "1": 10.5,
                    "2": -3.5,
                    "3": 5.5,
                    "4": -1.0,
                    "5": 3.0,
                    "6": -4.0,
                    "7": 8.5,
                    "8": 3.0
                  },
                  "by_seed": {
                    "10": 0.3333333333333333,
                    "11": 4.0
                  },
                  "mean": 2.1666666666666665
                },
                "hand_to_other_R-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 4.0,
                    "1": 12.5,
                    "2": -1.5,
                    "3": -5.0,
                    "4": -1.0,
                    "5": -10.0,
                    "6": -11.5,
                    "7": 4.5,
                    "8": -3.0
                  },
                  "by_seed": {
                    "10": 4.777777777777778,
                    "11": -7.222222222222222
                  },
                  "mean": -1.2222222222222223
                },
                "hand_to_other_R-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 5.5,
                    "1": 40.5,
                    "2": -2.5,
                    "3": 21.0,
                    "4": -3.0,
                    "5": -10.0,
                    "6": -14.5,
                    "7": -0.5,
                    "8": 2.0
                  },
                  "by_seed": {
                    "10": 5.777777777777778,
                    "11": 2.7777777777777777
                  },
                  "mean": 4.277777777777778
                },
                "hand_to_other_R-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": 25.0,
                    "1": -31.0,
                    "2": 6.5,
                    "3": -11.0,
                    "4": 2.5,
                    "5": -31.0,
                    "6": 11.0,
                    "7": 10.5,
                    "8": -3.5
                  },
                  "by_seed": {
                    "10": 2.3333333333333335,
                    "11": -7.0
                  },
                  "mean": -2.3333333333333335
                },
                "hand_to_other_R-T": {
                  "both_positive": false,
                  "by_person": {
                    "0": 22.5,
                    "1": -20.5,
                    "2": 3.0,
                    "3": -5.5,
                    "4": 1.5,
                    "5": -28.0,
                    "6": 7.0,
                    "7": 19.0,
                    "8": -0.5
                  },
                  "by_seed": {
                    "10": 2.6666666666666665,
                    "11": -3.0
                  },
                  "mean": -0.16666666666666666
                },
                "hand_to_other_T-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -18.5,
                    "1": 33.0,
                    "2": -4.5,
                    "3": 0.5,
                    "4": -2.5,
                    "5": 18.0,
                    "6": -18.5,
                    "7": -14.5,
                    "8": -2.5
                  },
                  "by_seed": {
                    "10": 2.111111111111111,
                    "11": -4.222222222222222
                  },
                  "mean": -1.0555555555555556
                },
                "hand_to_other_T-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -17.0,
                    "1": 61.0,
                    "2": -5.5,
                    "3": 26.5,
                    "4": -4.5,
                    "5": 18.0,
                    "6": -21.5,
                    "7": -19.5,
                    "8": 2.5
                  },
                  "by_seed": {
                    "10": 3.111111111111111,
                    "11": 5.777777777777778
                  },
                  "mean": 4.444444444444445
                },
                "left_hits_C-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 5.5,
                    "1": -7.0,
                    "2": 1.0,
                    "3": -22.0,
                    "4": 1.0,
                    "5": -2.5,
                    "6": 3.5,
                    "7": 6.5,
                    "8": -1.0
                  },
                  "by_seed": {
                    "10": -1.3333333333333333,
                    "11": -2.0
                  },
                  "mean": -1.6666666666666667
                },
                "left_hits_P-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 20.5,
                    "1": -20.5,
                    "2": 1.5,
                    "3": -20.5,
                    "4": 8.0,
                    "5": -15.0,
                    "6": 1.5,
                    "7": 6.0,
                    "8": 14.5
                  },
                  "by_seed": {
                    "10": 1.4444444444444444,
                    "11": -2.3333333333333335
                  },
                  "mean": -0.4444444444444444
                },
                "left_hits_P-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 26.0,
                    "1": -27.5,
                    "2": 2.5,
                    "3": -42.5,
                    "4": 9.0,
                    "5": -17.5,
                    "6": 5.0,
                    "7": 12.5,
                    "8": 13.5
                  },
                  "by_seed": {
                    "10": 0.1111111111111111,
                    "11": -4.333333333333333
                  },
                  "mean": -2.111111111111111
                },
                "left_hits_P-T": {
                  "both_positive": true,
                  "by_person": {
                    "0": 10.5,
                    "1": -6.0,
                    "2": 4.5,
                    "3": -4.5,
                    "4": 3.0,
                    "5": -4.0,
                    "6": 5.0,
                    "7": -1.0,
                    "8": 12.5
                  },
                  "by_seed": {
                    "10": 2.7777777777777777,
                    "11": 1.6666666666666667
                  },
                  "mean": 2.2222222222222223
                },
                "left_hits_R-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": -1.5,
                    "1": -4.0,
                    "2": -2.5,
                    "3": 0.5,
                    "4": 4.5,
                    "5": 7.0,
                    "6": 3.0,
                    "7": -1.0,
                    "8": 6.0
                  },
                  "by_seed": {
                    "10": 0.4444444444444444,
                    "11": 2.2222222222222223
                  },
                  "mean": 1.3333333333333333
                },
                "left_hits_R-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 4.0,
                    "1": -11.0,
                    "2": -1.5,
                    "3": -21.5,
                    "4": 5.5,
                    "5": 4.5,
                    "6": 6.5,
                    "7": 5.5,
                    "8": 5.0
                  },
                  "by_seed": {
                    "10": -0.8888888888888888,
                    "11": 0.2222222222222222
                  },
                  "mean": -0.3333333333333333
                },
                "left_hits_R-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -22.0,
                    "1": 16.5,
                    "2": -4.0,
                    "3": 21.0,
                    "4": -3.5,
                    "5": 22.0,
                    "6": 1.5,
                    "7": -7.0,
                    "8": -8.5
                  },
                  "by_seed": {
                    "10": -1.0,
                    "11": 4.555555555555555
                  },
                  "mean": 1.7777777777777777
                },
                "left_hits_R-T": {
                  "both_positive": true,
                  "by_person": {
                    "0": -11.5,
                    "1": 10.5,
                    "2": 0.5,
                    "3": 16.5,
                    "4": -0.5,
                    "5": 18.0,
                    "6": 6.5,
                    "7": -8.0,
                    "8": 4.0
                  },
                  "by_seed": {
                    "10": 1.7777777777777777,
                    "11": 6.222222222222222
                  },
                  "mean": 4.0
                },
                "left_hits_T-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 10.0,
                    "1": -14.5,
                    "2": -3.0,
                    "3": -16.0,
                    "4": 5.0,
                    "5": -11.0,
                    "6": -3.5,
                    "7": 7.0,
                    "8": 2.0
                  },
                  "by_seed": {
                    "10": -1.3333333333333333,
                    "11": -4.0
                  },
                  "mean": -2.6666666666666665
                },
                "left_hits_T-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 15.5,
                    "1": -21.5,
                    "2": -2.0,
                    "3": -38.0,
                    "4": 6.0,
                    "5": -13.5,
                    "6": 0.0,
                    "7": 13.5,
                    "8": 1.0
                  },
                  "by_seed": {
                    "10": -2.6666666666666665,
                    "11": -6.0
                  },
                  "mean": -4.333333333333333
                },
                "nll_group_C-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.0029303558133635943,
                    "1": 0.015787346958283266,
                    "2": 0.008703522418310738,
                    "3": -0.011497701818029615,
                    "4": -0.0008722202930676604,
                    "5": -0.055697192648756944,
                    "6": 0.007086455645306744,
                    "7": -0.018018623341953505,
                    "8": 0.045290783505668286
                  },
                  "by_seed": {
                    "10": -0.003745682060369145,
                    "11": 0.001046129752013082
                  },
                  "mean": -0.0013497761541780315
                },
                "nll_group_P-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.013848890887850046,
                    "1": 0.05128062175689746,
                    "2": -0.0018383496339918204,
                    "3": 0.03260682676606114,
                    "4": 0.10357990844958936,
                    "5": 0.0638709866470275,
                    "6": 0.07840487590353606,
                    "7": 0.0015909082733480406,
                    "8": -0.009151568050885128
                  },
                  "by_seed": {
                    "10": 0.046251997345482784,
                    "11": 0.028013136209946696
                  },
                  "mean": 0.03713256677771474
                },
                "nll_group_P-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.010918535074486452,
                    "1": 0.06706796871518073,
                    "2": 0.006865172784318918,
                    "3": 0.02110912494803152,
                    "4": 0.1027076881565217,
                    "5": 0.008173793998270562,
                    "6": 0.08549133154884281,
                    "7": -0.016427715068605464,
                    "8": 0.03613921545478316
                  },
                  "by_seed": {
                    "10": 0.042506315285113644,
                    "11": 0.029059265961959777
                  },
                  "mean": 0.03578279062353671
                },
                "nll_group_P-T": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.0019375765067942696,
                    "1": 0.003154489187571663,
                    "2": 0.004575274084249625,
                    "3": -0.0010261351146718667,
                    "4": 0.03057849840199245,
                    "5": -0.15927519760605002,
                    "6": 0.05296743255828851,
                    "7": -0.004591392648620379,
                    "8": -0.037965595389359896
                  },
                  "by_seed": {
                    "10": -0.021438842416558652,
                    "11": -0.0029267242545092695
                  },
                  "mean": -0.01218278333553396
                },
                "nll_group_R-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.003369520893197142,
                    "1": 0.008899367891335108,
                    "2": -0.013759447580306228,
                    "3": 0.015011481060417387,
                    "4": 0.03841473723488015,
                    "5": -0.129176525992323,
                    "6": 0.0034983726333040477,
                    "7": -0.0047157242067498994,
                    "8": -0.02188418440188178
                  },
                  "by_seed": {
                    "10": 0.019910864710204416,
                    "11": -0.04220917636978821
                  },
                  "mean": -0.011149155829791896
                },
                "nll_group_R-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.0004391650798335478,
                    "1": 0.024686714849618374,
                    "2": -0.005055925161995489,
                    "3": 0.003513779242387771,
                    "4": 0.03754251694181249,
                    "5": -0.18487371864107993,
                    "6": 0.010584828278610792,
                    "7": -0.022734347548703404,
                    "8": 0.023406599103786507
                  },
                  "by_seed": {
                    "10": 0.016165182649835273,
                    "11": -0.041163046617775124
                  },
                  "mean": -0.012498931983969928
                },
                "nll_group_R-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.010479369994652904,
                    "1": -0.04238125386556235,
                    "2": -0.011921097946314407,
                    "3": -0.01759534570564375,
                    "4": -0.06516517121470922,
                    "5": -0.1930475126393505,
                    "6": -0.07490650327023202,
                    "7": -0.00630663248009794,
                    "8": -0.01273261635099665
                  },
                  "by_seed": {
                    "10": -0.026341132635278368,
                    "11": -0.07022231257973491
                  },
                  "mean": -0.04828172260750664
                },
                "nll_group_R-T": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.008541793487858634,
                    "1": -0.03922676467799069,
                    "2": -0.007345823862064782,
                    "3": -0.018621480820315617,
                    "4": -0.03458667281271677,
                    "5": -0.3523227102454005,
                    "6": -0.02193907071194351,
                    "7": -0.01089802512871832,
                    "8": -0.05069821174035655
                  },
                  "by_seed": {
                    "10": -0.04777997505183702,
                    "11": -0.07314903683424417
                  },
                  "mean": -0.0604645059430406
                },
                "nll_group_T-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.011911314381055776,
                    "1": 0.0481261325693258,
                    "2": -0.006413623718241446,
                    "3": 0.033632961880733,
                    "4": 0.07300141004759692,
                    "5": 0.22314618425307753,
                    "6": 0.025437443345247557,
                    "7": 0.00618230092196842,
                    "8": 0.028814027338474768
                  },
                  "by_seed": {
                    "10": 0.06769083976204143,
                    "11": 0.030939860464455966
                  },
                  "mean": 0.049315350113248696
                },
                "nll_group_T-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.008980958567692182,
                    "1": 0.06391347952760906,
                    "2": 0.0022898987000692927,
                    "3": 0.022135260062703388,
                    "4": 0.07212918975452925,
                    "5": 0.16744899160432059,
                    "6": 0.0325238989905543,
                    "7": -0.011836322419985085,
                    "8": 0.07410481084414305
                  },
                  "by_seed": {
                    "10": 0.06394515770167229,
                    "11": 0.03198599021646905
                  },
                  "mean": 0.047965573959070675
                },
                "nll_within_C-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.012306923942849268,
                    "1": -0.01905799180985318,
                    "2": 0.02168501705062484,
                    "3": 0.02634421712429255,
                    "4": -0.0012922693551539188,
                    "5": 0.005821321171259941,
                    "6": -0.0028106140858637774,
                    "7": -0.017601443623430246,
                    "8": 0.017629933887470806
                  },
                  "by_seed": {
                    "10": 0.004745938379662955,
                    "11": -0.0006545502871078998
                  },
                  "mean": 0.002045694046277527
                },
                "nll_within_P-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.04338931111718275,
                    "1": 0.016435771102631613,
                    "2": -0.02092970400792976,
                    "3": 0.010420485668222568,
                    "4": 0.06843566531377435,
                    "5": -0.06335486731605822,
                    "6": 0.04795509211010418,
                    "7": -0.0346982331567382,
                    "8": -0.0813180302638706
                  },
                  "by_seed": {
                    "10": -0.005289480400149877,
                    "11": -0.017031215525860528
                  },
                  "mean": -0.011160347963005203
                },
                "nll_within_P-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.05569623506003202,
                    "1": -0.0026222207072215675,
                    "2": 0.0007553130426950772,
                    "3": 0.03676470279251512,
                    "4": 0.06714339595862043,
                    "5": -0.057533546144798275,
                    "6": 0.0451444780242404,
                    "7": -0.05229967678016845,
                    "8": -0.0636880963763998
                  },
                  "by_seed": {
                    "10": -0.0005435420204869226,
                    "11": -0.017685765812968428
                  },
                  "mean": -0.009114653916727675
                },
                "nll_within_P-T": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.007195573545371009,
                    "1": -0.017126093458555758,
                    "2": 0.008342954323208168,
                    "3": -0.00875342225228759,
                    "4": 0.013847391616679139,
                    "5": -0.005076156780363494,
                    "6": 0.004051580066064486,
                    "7": -0.030987702193695094,
                    "8": -0.05914554846678685
                  },
                  "by_seed": {
                    "10": -0.006436009317435937,
                    "11": -0.016240117502810285
                  },
                  "mean": -0.011338063410123111
                },
                "nll_within_R-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.015322771171957517,
                    "1": -0.0071429024711230915,
                    "2": -0.053445492753044915,
                    "3": -0.024219906648606737,
                    "4": 0.0022888605315043165,
                    "5": -0.05445052199654388,
                    "6": -0.00012559556736738142,
                    "7": -0.005239009467258027,
                    "8": -0.039101766183167935
                  },
                  "by_seed": {
                    "10": -0.010740119035762188,
                    "11": -0.02617400616060451
                  },
                  "mean": -0.018457062598183346
                },
                "nll_within_R-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.0030158472291082483,
                    "1": -0.026200894280976272,
                    "2": -0.03176047570242008,
                    "3": 0.0021243104756858144,
                    "4": 0.0009965911763503976,
                    "5": -0.048629200825283936,
                    "6": -0.002936209653231159,
                    "7": -0.022840453090688273,
                    "8": -0.02147183229569713
                  },
                  "by_seed": {
                    "10": -0.005994180656099234,
                    "11": -0.02682855644771241
                  },
                  "mean": -0.016411368551905822
                },
                "nll_within_R-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.058712082289140266,
                    "1": -0.023578673573754705,
                    "2": -0.032515788745115154,
                    "3": -0.034640392316829305,
                    "4": -0.06614680478227003,
                    "5": 0.00890434531951434,
                    "6": -0.04808068767747156,
                    "7": 0.029459223689480174,
                    "8": 0.04221626408070267
                  },
                  "by_seed": {
                    "10": -0.005450638635612311,
                    "11": -0.00914279063474398
                  },
                  "mean": -0.0072967146351781455
                },
                "nll_within_R-T": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.05151650874376926,
                    "1": -0.04070476703231046,
                    "2": -0.024172834421906986,
                    "3": -0.043393814569116895,
                    "4": -0.05229941316559089,
                    "5": 0.0038281885391508452,
                    "6": -0.044029107611407076,
                    "7": -0.0015284785042149196,
                    "8": -0.01692928438608418
                  },
                  "by_seed": {
                    "10": -0.011886647953048248,
                    "11": -0.025382908137554266
                  },
                  "mean": -0.018634778045301257
                },
                "nll_within_T-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.03619373757181174,
                    "1": 0.03356186456118737,
                    "2": -0.02927265833113793,
                    "3": 0.019173907920510158,
                    "4": 0.05458827369709521,
                    "5": -0.05827871053569472,
                    "6": 0.043903512044039694,
                    "7": -0.003710530963043107,
                    "8": -0.022172481797083754
                  },
                  "by_seed": {
                    "10": 0.0011465289172860604,
                    "11": -0.0007910980230502432
                  },
                  "mean": 0.00017771544711790864
                },
                "nll_within_T-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.04850066151466101,
                    "1": 0.01450387275133419,
                    "2": -0.007587641280513091,
                    "3": 0.04551812504480271,
                    "4": 0.05329600434194129,
                    "5": -0.05245738936443478,
                    "6": 0.04109289795817592,
                    "7": -0.021311974586473353,
                    "8": -0.004542547909612948
                  },
                  "by_seed": {
                    "10": 0.005892467296949015,
                    "11": -0.001445648310158143
                  },
                  "mean": 0.002223409493395436
                },
                "other_to_hand_C-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -5.0,
                    "1": -11.5,
                    "2": 7.5,
                    "3": -28.0,
                    "4": 4.5,
                    "5": 2.0,
                    "6": 10.0,
                    "7": -3.5,
                    "8": -8.0
                  },
                  "by_seed": {
                    "10": -3.7777777777777777,
                    "11": -3.3333333333333335
                  },
                  "mean": -3.5555555555555554
                },
                "other_to_hand_P-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": 8.0,
                    "1": -12.0,
                    "2": -3.0,
                    "3": -2.0,
                    "4": 13.5,
                    "5": -6.5,
                    "6": 50.5,
                    "7": 6.0,
                    "8": -2.0
                  },
                  "by_seed": {
                    "10": 7.888888888888889,
                    "11": 3.7777777777777777
                  },
                  "mean": 5.833333333333333
                },
                "other_to_hand_P-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 3.0,
                    "1": -23.5,
                    "2": 4.5,
                    "3": -30.0,
                    "4": 18.0,
                    "5": -4.5,
                    "6": 60.5,
                    "7": 2.5,
                    "8": -10.0
                  },
                  "by_seed": {
                    "10": 4.111111111111111,
                    "11": 0.4444444444444444
                  },
                  "mean": 2.2777777777777777
                },
                "other_to_hand_P-T": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.0,
                    "1": -7.0,
                    "2": 0.5,
                    "3": -16.5,
                    "4": -1.5,
                    "5": -2.0,
                    "6": 25.5,
                    "7": -9.0,
                    "8": 2.0
                  },
                  "by_seed": {
                    "10": 0.8888888888888888,
                    "11": -2.4444444444444446
                  },
                  "mean": -0.7777777777777778
                },
                "other_to_hand_R-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -5.5,
                    "1": -9.0,
                    "2": -6.5,
                    "3": 4.5,
                    "4": 4.0,
                    "5": 0.0,
                    "6": 0.0,
                    "7": -1.0,
                    "8": 2.0
                  },
                  "by_seed": {
                    "10": -0.1111111111111111,
                    "11": -2.4444444444444446
                  },
                  "mean": -1.2777777777777777
                },
                "other_to_hand_R-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -10.5,
                    "1": -20.5,
                    "2": 1.0,
                    "3": -23.5,
                    "4": 8.5,
                    "5": 2.0,
                    "6": 10.0,
                    "7": -4.5,
                    "8": -6.0
                  },
                  "by_seed": {
                    "10": -3.888888888888889,
                    "11": -5.777777777777778
                  },
                  "mean": -4.833333333333333
                },
                "other_to_hand_R-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -13.5,
                    "1": 3.0,
                    "2": -3.5,
                    "3": 6.5,
                    "4": -9.5,
                    "5": 6.5,
                    "6": -50.5,
                    "7": -7.0,
                    "8": 4.0
                  },
                  "by_seed": {
                    "10": -8.0,
                    "11": -6.222222222222222
                  },
                  "mean": -7.111111111111111
                },
                "other_to_hand_R-T": {
                  "both_positive": false,
                  "by_person": {
                    "0": -12.5,
                    "1": -4.0,
                    "2": -3.0,
                    "3": -10.0,
                    "4": -11.0,
                    "5": 4.5,
                    "6": -25.0,
                    "7": -16.0,
                    "8": 6.0
                  },
                  "by_seed": {
                    "10": -7.111111111111111,
                    "11": -8.666666666666666
                  },
                  "mean": -7.888888888888889
                },
                "other_to_hand_T-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": 7.0,
                    "1": -5.0,
                    "2": -3.5,
                    "3": 14.5,
                    "4": 15.0,
                    "5": -4.5,
                    "6": 25.0,
                    "7": 15.0,
                    "8": -4.0
                  },
                  "by_seed": {
                    "10": 7.0,
                    "11": 6.222222222222222
                  },
                  "mean": 6.611111111111111
                },
                "other_to_hand_T-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 2.0,
                    "1": -16.5,
                    "2": 4.0,
                    "3": -13.5,
                    "4": 19.5,
                    "5": -2.5,
                    "6": 35.0,
                    "7": 11.5,
                    "8": -12.0
                  },
                  "by_seed": {
                    "10": 3.2222222222222223,
                    "11": 2.888888888888889
                  },
                  "mean": 3.0555555555555554
                },
                "right_hits_C-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.0,
                    "1": -8.0,
                    "2": -5.0,
                    "3": -6.5,
                    "4": 9.0,
                    "5": 2.5,
                    "6": -4.5,
                    "7": -1.0,
                    "8": -3.5
                  },
                  "by_seed": {
                    "10": 1.2222222222222223,
                    "11": -5.0
                  },
                  "mean": -1.8888888888888888
                },
                "right_hits_P-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.0,
                    "1": -13.0,
                    "2": 16.0,
                    "3": 17.5,
                    "4": -33.5,
                    "5": -5.5,
                    "6": 11.0,
                    "7": 2.5,
                    "8": -4.5
                  },
                  "by_seed": {
                    "10": -4.444444444444445,
                    "11": 2.3333333333333335
                  },
                  "mean": -1.0555555555555556
                },
                "right_hits_P-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.0,
                    "1": -21.0,
                    "2": 11.0,
                    "3": 11.0,
                    "4": -24.5,
                    "5": -3.0,
                    "6": 6.5,
                    "7": 1.5,
                    "8": -8.0
                  },
                  "by_seed": {
                    "10": -3.2222222222222223,
                    "11": -2.6666666666666665
                  },
                  "mean": -2.9444444444444446
                },
                "right_hits_P-T": {
                  "both_positive": false,
                  "by_person": {
                    "0": -2.5,
                    "1": -4.5,
                    "2": -1.0,
                    "3": -1.0,
                    "4": -10.0,
                    "5": -0.5,
                    "6": -4.5,
                    "7": -5.5,
                    "8": -6.0
                  },
                  "by_seed": {
                    "10": -3.7777777777777777,
                    "11": -4.111111111111111
                  },
                  "mean": -3.9444444444444446
                },
                "right_hits_R-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -8.5,
                    "1": -5.5,
                    "2": 20.0,
                    "3": 9.0,
                    "4": -11.0,
                    "5": 3.0,
                    "6": 8.5,
                    "7": -2.0,
                    "8": 2.0
                  },
                  "by_seed": {
                    "10": -3.3333333333333335,
                    "11": 6.777777777777778
                  },
                  "mean": 1.7222222222222223
                },
                "right_hits_R-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -8.5,
                    "1": -13.5,
                    "2": 15.0,
                    "3": 2.5,
                    "4": -2.0,
                    "5": 5.5,
                    "6": 4.0,
                    "7": -3.0,
                    "8": -1.5
                  },
                  "by_seed": {
                    "10": -2.111111111111111,
                    "11": 1.7777777777777777
                  },
                  "mean": -0.16666666666666666
                },
                "right_hits_R-P": {
                  "both_positive": true,
                  "by_person": {
                    "0": -8.5,
                    "1": 7.5,
                    "2": 4.0,
                    "3": -8.5,
                    "4": 22.5,
                    "5": 8.5,
                    "6": -2.5,
                    "7": -4.5,
                    "8": 6.5
                  },
                  "by_seed": {
                    "10": 1.1111111111111112,
                    "11": 4.444444444444445
                  },
                  "mean": 2.7777777777777777
                },
                "right_hits_R-T": {
                  "both_positive": false,
                  "by_person": {
                    "0": -11.0,
                    "1": 3.0,
                    "2": 3.0,
                    "3": -9.5,
                    "4": 12.5,
                    "5": 8.0,
                    "6": -7.0,
                    "7": -10.0,
                    "8": 0.5
                  },
                  "by_seed": {
                    "10": -2.6666666666666665,
                    "11": 0.3333333333333333
                  },
                  "mean": -1.1666666666666667
                },
                "right_hits_T-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 2.5,
                    "1": -8.5,
                    "2": 17.0,
                    "3": 18.5,
                    "4": -23.5,
                    "5": -5.0,
                    "6": 15.5,
                    "7": 8.0,
                    "8": 1.5
                  },
                  "by_seed": {
                    "10": -0.6666666666666666,
                    "11": 6.444444444444445
                  },
                  "mean": 2.888888888888889
                },
                "right_hits_T-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 2.5,
                    "1": -16.5,
                    "2": 12.0,
                    "3": 12.0,
                    "4": -14.5,
                    "5": -2.5,
                    "6": 11.0,
                    "7": 7.0,
                    "8": -2.0
                  },
                  "by_seed": {
                    "10": 0.5555555555555556,
                    "11": 1.4444444444444444
                  },
                  "mean": 1.0
                },
                "true_hand_direct_C-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 2.2569444444444446,
                    "1": 2.4305555555555554,
                    "2": -1.7361111111111112,
                    "3": -3.9930555555555554,
                    "4": 2.7777777777777777,
                    "5": -1.7361111111111112,
                    "6": -1.0416666666666667,
                    "7": 1.7361111111111112,
                    "8": -0.5208333333333334
                  },
                  "by_seed": {
                    "10": 0.46296296296296297,
                    "11": -0.4243827160493827
                  },
                  "mean": 0.019290123456790122
                },
                "true_hand_direct_P-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 3.8194444444444446,
                    "1": -4.6875,
                    "2": 3.9930555555555554,
                    "3": -2.2569444444444446,
                    "4": -9.722222222222221,
                    "5": -0.8680555555555556,
                    "6": -1.3888888888888888,
                    "7": 0.0,
                    "8": 3.125
                  },
                  "by_seed": {
                    "10": -0.7716049382716049,
                    "11": -1.0030864197530864
                  },
                  "mean": -0.8873456790123457
                },
                "true_hand_direct_P-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 6.076388888888889,
                    "1": -2.2569444444444446,
                    "2": 2.2569444444444446,
                    "3": -6.25,
                    "4": -6.944444444444445,
                    "5": -2.6041666666666665,
                    "6": -2.4305555555555554,
                    "7": 1.7361111111111112,
                    "8": 2.6041666666666665
                  },
                  "by_seed": {
                    "10": -0.30864197530864196,
                    "11": -1.4274691358024691
                  },
                  "mean": -0.8680555555555556
                },
                "true_hand_direct_P-T": {
                  "both_positive": false,
                  "by_person": {
                    "0": 2.4305555555555554,
                    "1": -1.7361111111111112,
                    "2": -0.1736111111111111,
                    "3": -0.6944444444444444,
                    "4": -2.6041666666666665,
                    "5": -0.8680555555555556,
                    "6": -0.5208333333333334,
                    "7": 0.0,
                    "8": 2.7777777777777777
                  },
                  "by_seed": {
                    "10": 0.038580246913580245,
                    "11": -0.3472222222222222
                  },
                  "mean": -0.15432098765432098
                },
                "true_hand_direct_R-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.5625,
                    "1": -1.5625,
                    "2": 5.902777777777778,
                    "3": 1.5625,
                    "4": -2.7777777777777777,
                    "5": 1.5625,
                    "6": 0.5208333333333334,
                    "7": 0.5208333333333334,
                    "8": 1.9097222222222223
                  },
                  "by_seed": {
                    "10": 0.0,
                    "11": 1.3503086419753085
                  },
                  "mean": 0.6751543209876543
                },
                "true_hand_direct_R-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.6944444444444444,
                    "1": 0.8680555555555556,
                    "2": 4.166666666666667,
                    "3": -2.4305555555555554,
                    "4": 0.0,
                    "5": -0.1736111111111111,
                    "6": -0.5208333333333334,
                    "7": 2.2569444444444446,
                    "8": 1.3888888888888888
                  },
                  "by_seed": {
                    "10": 0.46296296296296297,
                    "11": 0.9259259259259259
                  },
                  "mean": 0.6944444444444444
                },
                "true_hand_direct_R-P": {
                  "both_positive": true,
                  "by_person": {
                    "0": -5.381944444444445,
                    "1": 3.125,
                    "2": 1.9097222222222223,
                    "3": 3.8194444444444446,
                    "4": 6.944444444444445,
                    "5": 2.4305555555555554,
                    "6": 1.9097222222222223,
                    "7": 0.5208333333333334,
                    "8": -1.2152777777777777
                  },
                  "by_seed": {
                    "10": 0.7716049382716049,
                    "11": 2.353395061728395
                  },
                  "mean": 1.5625
                },
                "true_hand_direct_R-T": {
                  "both_positive": true,
                  "by_person": {
                    "0": -2.951388888888889,
                    "1": 1.3888888888888888,
                    "2": 1.7361111111111112,
                    "3": 3.125,
                    "4": 4.340277777777778,
                    "5": 1.5625,
                    "6": 1.3888888888888888,
                    "7": 0.5208333333333334,
                    "8": 1.5625
                  },
                  "by_seed": {
                    "10": 0.8101851851851852,
                    "11": 2.006172839506173
                  },
                  "mean": 1.408179012345679
                },
                "true_hand_direct_T-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.3888888888888888,
                    "1": -2.951388888888889,
                    "2": 4.166666666666667,
                    "3": -1.5625,
                    "4": -7.118055555555555,
                    "5": 0.0,
                    "6": -0.8680555555555556,
                    "7": 0.0,
                    "8": 0.3472222222222222
                  },
                  "by_seed": {
                    "10": -0.8101851851851852,
                    "11": -0.6558641975308642
                  },
                  "mean": -0.7330246913580247
                },
                "true_hand_direct_T-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 3.6458333333333335,
                    "1": -0.5208333333333334,
                    "2": 2.4305555555555554,
                    "3": -5.555555555555555,
                    "4": -4.340277777777778,
                    "5": -1.7361111111111112,
                    "6": -1.9097222222222223,
                    "7": 1.7361111111111112,
                    "8": -0.1736111111111111
                  },
                  "by_seed": {
                    "10": -0.3472222222222222,
                    "11": -1.0802469135802468
                  },
                  "mean": -0.7137345679012346
                },
                "within_auc_C-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.15914351851851852,
                    "1": 1.6155478395061729,
                    "2": -0.6160783179012346,
                    "3": -0.8716724537037037,
                    "4": -0.19048996913580246,
                    "5": 0.019290123456790122,
                    "6": 0.21219135802469136,
                    "7": 0.3689236111111111,
                    "8": -0.6667148919753086
                  },
                  "by_seed": {
                    "10": 0.3319508744855967,
                    "11": -0.32525291495198905
                  },
                  "mean": 0.0033489797668038407
                },
                "within_auc_P-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": 3.2274787808641974,
                    "1": -0.33757716049382713,
                    "2": 1.5227141203703705,
                    "3": -0.46175733024691357,
                    "4": 0.2628279320987654,
                    "5": -0.9548611111111112,
                    "6": -1.060956790123457,
                    "7": 0.919897762345679,
                    "8": 1.8470293209876543
                  },
                  "by_seed": {
                    "10": 0.42304312414266115,
                    "11": 0.6802447702331962
                  },
                  "mean": 0.5516439471879286
                },
                "within_auc_P-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 3.386622299382716,
                    "1": 1.2779706790123457,
                    "2": 0.9066358024691358,
                    "3": -1.3334297839506173,
                    "4": 0.07233796296296297,
                    "5": -0.935570987654321,
                    "6": -0.8487654320987654,
                    "7": 1.2888213734567902,
                    "8": 1.1803144290123457
                  },
                  "by_seed": {
                    "10": 0.7549939986282579,
                    "11": 0.35499185528120714
                  },
                  "mean": 0.5549929269547325
                },
                "within_auc_P-T": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.1911651234567902,
                    "1": 2.5475019290123457,
                    "2": 0.6546585648148148,
                    "3": -0.04701967592592592,
                    "4": -0.09162808641975309,
                    "5": 0.1458815586419753,
                    "6": 0.27729552469135804,
                    "7": 0.25559413580246915,
                    "8": 0.20013503086419754
                  },
                  "by_seed": {
                    "10": 0.3030156893004115,
                    "11": 0.8377807784636488
                  },
                  "mean": 0.5703982338820301
                },
                "within_auc_R-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.9765625,
                    "1": -0.03978587962962963,
                    "2": 1.6722125771604939,
                    "3": 0.8234471450617284,
                    "4": 0.3797743055555556,
                    "5": 0.6353684413580247,
                    "6": 0.46416859567901236,
                    "7": -0.3122588734567901,
                    "8": 0.9874131944444444
                  },
                  "by_seed": {
                    "10": 0.38044410150891633,
                    "11": 0.8610896776406035
                  },
                  "mean": 0.6207668895747599
                },
                "within_auc_R-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.1357060185185186,
                    "1": 1.575761959876543,
                    "2": 1.0561342592592593,
                    "3": -0.04822530864197531,
                    "4": 0.1892843364197531,
                    "5": 0.6546585648148148,
                    "6": 0.6763599537037037,
                    "7": 0.056664737654320986,
                    "8": 0.3206983024691358
                  },
                  "by_seed": {
                    "10": 0.7123949759945131,
                    "11": 0.5358367626886146
                  },
                  "mean": 0.6241158693415638
                },
                "within_auc_R-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -2.2509162808641974,
                    "1": 0.29779128086419754,
                    "2": 0.14949845679012347,
                    "3": 1.285204475308642,
                    "4": 0.11694637345679013,
                    "5": 1.5902295524691359,
                    "6": 1.5251253858024691,
                    "7": -1.2321566358024691,
                    "8": -0.8596161265432098
                  },
                  "by_seed": {
                    "10": -0.042599022633744855,
                    "11": 0.1808449074074074
                  },
                  "mean": 0.06912294238683128
                },
                "within_auc_R-T": {
                  "both_positive": true,
                  "by_person": {
                    "0": -1.0597511574074074,
                    "1": 2.845293209876543,
                    "2": 0.8041570216049383,
                    "3": 1.238184799382716,
                    "4": 0.02531828703703704,
                    "5": 1.7361111111111112,
                    "6": 1.8024209104938271,
                    "7": -0.9765625,
                    "8": -0.6594810956790124
                  },
                  "by_seed": {
                    "10": 0.2604166666666667,
                    "11": 1.0186256858710563
                  },
                  "mean": 0.6395211762688614
                },
                "within_auc_T-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 2.0363136574074074,
                    "1": -2.885079089506173,
                    "2": 0.8680555555555556,
                    "3": -0.41473765432098764,
                    "4": 0.35445601851851855,
                    "5": -1.1007426697530864,
                    "6": -1.3382523148148149,
                    "7": 0.6643036265432098,
                    "8": 1.646894290123457
                  },
                  "by_seed": {
                    "10": 0.12002743484224966,
                    "11": -0.15753600823045266
                  },
                  "mean": -0.018754286694101507
                },
                "within_auc_T-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 2.195457175925926,
                    "1": -1.26953125,
                    "2": 0.251977237654321,
                    "3": -1.2864101080246915,
                    "4": 0.16396604938271606,
                    "5": -1.0814525462962963,
                    "6": -1.1260609567901234,
                    "7": 1.033227237654321,
                    "8": 0.9801793981481481
                  },
                  "by_seed": {
                    "10": 0.4519783093278464,
                    "11": -0.4827889231824417
                  },
                  "mean": -0.015405306927297668
                },
                "within_blocked_C-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -5.0,
                    "1": 14.0,
                    "2": 4.5,
                    "3": -4.5,
                    "4": 3.0,
                    "5": -3.5,
                    "6": 9.0,
                    "7": -5.0,
                    "8": -4.5
                  },
                  "by_seed": {
                    "10": -3.0,
                    "11": 4.777777777777778
                  },
                  "mean": 0.8888888888888888
                },
                "within_blocked_P-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": -2.0,
                    "1": 11.5,
                    "2": -11.5,
                    "3": -5.5,
                    "4": 2.0,
                    "5": 9.0,
                    "6": 28.5,
                    "7": -3.0,
                    "8": 3.0
                  },
                  "by_seed": {
                    "10": 6.111111111111111,
                    "11": 1.0
                  },
                  "mean": 3.5555555555555554
                },
                "within_blocked_P-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -7.0,
                    "1": 25.5,
                    "2": -7.0,
                    "3": -10.0,
                    "4": 5.0,
                    "5": 5.5,
                    "6": 37.5,
                    "7": -8.0,
                    "8": -1.5
                  },
                  "by_seed": {
                    "10": 3.111111111111111,
                    "11": 5.777777777777778
                  },
                  "mean": 4.444444444444445
                },
                "within_blocked_P-T": {
                  "both_positive": true,
                  "by_person": {
                    "0": 2.5,
                    "1": 2.5,
                    "2": -5.5,
                    "3": -8.0,
                    "4": -4.0,
                    "5": 1.0,
                    "6": 24.0,
                    "7": -2.5,
                    "8": 4.0
                  },
                  "by_seed": {
                    "10": 2.2222222222222223,
                    "11": 0.8888888888888888
                  },
                  "mean": 1.5555555555555556
                },
                "within_blocked_R-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 2.5,
                    "1": -5.0,
                    "2": -5.5,
                    "3": -0.5,
                    "4": 4.0,
                    "5": -8.5,
                    "6": -11.5,
                    "7": 2.0,
                    "8": 1.0
                  },
                  "by_seed": {
                    "10": 4.0,
                    "11": -8.777777777777779
                  },
                  "mean": -2.388888888888889
                },
                "within_blocked_R-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -2.5,
                    "1": 9.0,
                    "2": -1.0,
                    "3": -5.0,
                    "4": 7.0,
                    "5": -12.0,
                    "6": -2.5,
                    "7": -3.0,
                    "8": -3.5
                  },
                  "by_seed": {
                    "10": 1.0,
                    "11": -4.0
                  },
                  "mean": -1.5
                },
                "within_blocked_R-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": 4.5,
                    "1": -16.5,
                    "2": 6.0,
                    "3": 5.0,
                    "4": 2.0,
                    "5": -17.5,
                    "6": -40.0,
                    "7": 5.0,
                    "8": -2.0
                  },
                  "by_seed": {
                    "10": -2.111111111111111,
                    "11": -9.777777777777779
                  },
                  "mean": -5.944444444444445
                },
                "within_blocked_R-T": {
                  "both_positive": false,
                  "by_person": {
                    "0": 7.0,
                    "1": -14.0,
                    "2": 0.5,
                    "3": -3.0,
                    "4": -2.0,
                    "5": -16.5,
                    "6": -16.0,
                    "7": 2.5,
                    "8": 2.0
                  },
                  "by_seed": {
                    "10": 0.1111111111111111,
                    "11": -8.88888888888889
                  },
                  "mean": -4.388888888888889
                },
                "within_blocked_T-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": -4.5,
                    "1": 9.0,
                    "2": -6.0,
                    "3": 2.5,
                    "4": 6.0,
                    "5": 8.0,
                    "6": 4.5,
                    "7": -0.5,
                    "8": -1.0
                  },
                  "by_seed": {
                    "10": 3.888888888888889,
                    "11": 0.1111111111111111
                  },
                  "mean": 2.0
                },
                "within_blocked_T-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -9.5,
                    "1": 23.0,
                    "2": -1.5,
                    "3": -2.0,
                    "4": 9.0,
                    "5": 4.5,
                    "6": 13.5,
                    "7": -5.5,
                    "8": -5.5
                  },
                  "by_seed": {
                    "10": 0.8888888888888888,
                    "11": 4.888888888888889
                  },
                  "mean": 2.888888888888889
                },
                "within_correct_C-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 5.0,
                    "1": 9.0,
                    "2": -6.0,
                    "3": -17.0,
                    "4": 8.5,
                    "5": -4.0,
                    "6": -3.0,
                    "7": 3.5,
                    "8": -2.0
                  },
                  "by_seed": {
                    "10": -0.5555555555555556,
                    "11": -0.7777777777777778
                  },
                  "mean": -0.6666666666666666
                },
                "within_correct_P-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 17.5,
                    "1": -12.5,
                    "2": 7.5,
                    "3": -2.0,
                    "4": -36.0,
                    "5": -14.5,
                    "6": -7.0,
                    "7": 8.0,
                    "8": 24.5
                  },
                  "by_seed": {
                    "10": -2.0,
                    "11": -1.2222222222222223
                  },
                  "mean": -1.6111111111111112
                },
                "within_correct_P-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 22.5,
                    "1": -3.5,
                    "2": 1.5,
                    "3": -19.0,
                    "4": -27.5,
                    "5": -18.5,
                    "6": -10.0,
                    "7": 11.5,
                    "8": 22.5
                  },
                  "by_seed": {
                    "10": -2.5555555555555554,
                    "11": -2.0
                  },
                  "mean": -2.2777777777777777
                },
                "within_correct_P-T": {
                  "both_positive": true,
                  "by_person": {
                    "0": 15.5,
                    "1": 10.0,
                    "2": -3.0,
                    "3": 1.5,
                    "4": -9.5,
                    "5": -5.0,
                    "6": 4.5,
                    "7": 4.0,
                    "8": 10.5
                  },
                  "by_seed": {
                    "10": 2.2222222222222223,
                    "11": 4.111111111111111
                  },
                  "mean": 3.1666666666666665
                },
                "within_correct_R-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": -4.5,
                    "1": -3.5,
                    "2": 18.0,
                    "3": 13.5,
                    "4": -7.0,
                    "5": -2.5,
                    "6": 0.0,
                    "7": 4.5,
                    "8": 6.5
                  },
                  "by_seed": {
                    "10": 1.0,
                    "11": 4.555555555555555
                  },
                  "mean": 2.7777777777777777
                },
                "within_correct_R-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.5,
                    "1": 5.5,
                    "2": 12.0,
                    "3": -3.5,
                    "4": 1.5,
                    "5": -6.5,
                    "6": -3.0,
                    "7": 8.0,
                    "8": 4.5
                  },
                  "by_seed": {
                    "10": 0.4444444444444444,
                    "11": 3.7777777777777777
                  },
                  "mean": 2.111111111111111
                },
                "within_correct_R-P": {
                  "both_positive": true,
                  "by_person": {
                    "0": -22.0,
                    "1": 9.0,
                    "2": 10.5,
                    "3": 15.5,
                    "4": 29.0,
                    "5": 12.0,
                    "6": 7.0,
                    "7": -3.5,
                    "8": -18.0
                  },
                  "by_seed": {
                    "10": 3.0,
                    "11": 5.777777777777778
                  },
                  "mean": 4.388888888888889
                },
                "within_correct_R-T": {
                  "both_positive": true,
                  "by_person": {
                    "0": -6.5,
                    "1": 19.0,
                    "2": 7.5,
                    "3": 17.0,
                    "4": 19.5,
                    "5": 7.0,
                    "6": 11.5,
                    "7": 0.5,
                    "8": -7.5
                  },
                  "by_seed": {
                    "10": 5.222222222222222,
                    "11": 9.88888888888889
                  },
                  "mean": 7.555555555555555
                },
                "within_correct_T-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 2.0,
                    "1": -22.5,
                    "2": 10.5,
                    "3": -3.5,
                    "4": -26.5,
                    "5": -9.5,
                    "6": -11.5,
                    "7": 4.0,
                    "8": 14.0
                  },
                  "by_seed": {
                    "10": -4.222222222222222,
                    "11": -5.333333333333333
                  },
                  "mean": -4.777777777777778
                },
                "within_correct_T-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 7.0,
                    "1": -13.5,
                    "2": 4.5,
                    "3": -20.5,
                    "4": -18.0,
                    "5": -13.5,
                    "6": -14.5,
                    "7": 7.5,
                    "8": 12.0
                  },
                  "by_seed": {
                    "10": -4.777777777777778,
                    "11": -6.111111111111111
                  },
                  "mean": -5.444444444444445
                },
                "within_errors_saved_C-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 6.5,
                    "1": 11.5,
                    "2": -4.0,
                    "3": -14.5,
                    "4": 8.0,
                    "5": 1.5,
                    "6": -5.0,
                    "7": 0.0,
                    "8": -0.5
                  },
                  "by_seed": {
                    "10": -0.3333333333333333,
                    "11": 1.1111111111111112
                  },
                  "mean": 0.3888888888888889
                },
                "within_errors_saved_P-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": 6.5,
                    "1": 7.5,
                    "2": 8.0,
                    "3": 7.5,
                    "4": -28.0,
                    "5": -9.0,
                    "6": -7.5,
                    "7": 11.0,
                    "8": 20.0
                  },
                  "by_seed": {
                    "10": 2.2222222222222223,
                    "11": 1.3333333333333333
                  },
                  "mean": 1.7777777777777777
                },
                "within_errors_saved_P-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 13.0,
                    "1": 19.0,
                    "2": 4.0,
                    "3": -7.0,
                    "4": -20.0,
                    "5": -7.5,
                    "6": -12.5,
                    "7": 11.0,
                    "8": 19.5
                  },
                  "by_seed": {
                    "10": 1.8888888888888888,
                    "11": 2.4444444444444446
                  },
                  "mean": 2.1666666666666665
                },
                "within_errors_saved_P-T": {
                  "both_positive": true,
                  "by_person": {
                    "0": 11.5,
                    "1": 11.0,
                    "2": -0.5,
                    "3": -1.5,
                    "4": -8.0,
                    "5": -5.0,
                    "6": 2.0,
                    "7": 6.0,
                    "8": 11.5
                  },
                  "by_seed": {
                    "10": 1.2222222222222223,
                    "11": 4.777777777777778
                  },
                  "mean": 3.0
                },
                "within_errors_saved_R-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": -8.5,
                    "1": 5.0,
                    "2": 15.5,
                    "3": 13.5,
                    "4": -8.0,
                    "5": -4.0,
                    "6": 0.0,
                    "7": 6.0,
                    "8": 4.5
                  },
                  "by_seed": {
                    "10": 1.6666666666666667,
                    "11": 3.6666666666666665
                  },
                  "mean": 2.6666666666666665
                },
                "within_errors_saved_R-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -2.0,
                    "1": 16.5,
                    "2": 11.5,
                    "3": -1.0,
                    "4": 0.0,
                    "5": -2.5,
                    "6": -5.0,
                    "7": 6.0,
                    "8": 4.0
                  },
                  "by_seed": {
                    "10": 1.3333333333333333,
                    "11": 4.777777777777778
                  },
                  "mean": 3.0555555555555554
                },
                "within_errors_saved_R-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -15.0,
                    "1": -2.5,
                    "2": 7.5,
                    "3": 6.0,
                    "4": 20.0,
                    "5": 5.0,
                    "6": 7.5,
                    "7": -5.0,
                    "8": -15.5
                  },
                  "by_seed": {
                    "10": -0.5555555555555556,
                    "11": 2.3333333333333335
                  },
                  "mean": 0.8888888888888888
                },
                "within_errors_saved_R-T": {
                  "both_positive": true,
                  "by_person": {
                    "0": -3.5,
                    "1": 8.5,
                    "2": 7.0,
                    "3": 4.5,
                    "4": 12.0,
                    "5": 0.0,
                    "6": 9.5,
                    "7": 1.0,
                    "8": -4.0
                  },
                  "by_seed": {
                    "10": 0.6666666666666666,
                    "11": 7.111111111111111
                  },
                  "mean": 3.888888888888889
                },
                "within_errors_saved_T-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -5.0,
                    "1": -3.5,
                    "2": 8.5,
                    "3": 9.0,
                    "4": -20.0,
                    "5": -4.0,
                    "6": -9.5,
                    "7": 5.0,
                    "8": 8.5
                  },
                  "by_seed": {
                    "10": 1.0,
                    "11": -3.4444444444444446
                  },
                  "mean": -1.2222222222222223
                },
                "within_errors_saved_T-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.5,
                    "1": 8.0,
                    "2": 4.5,
                    "3": -5.5,
                    "4": -12.0,
                    "5": -2.5,
                    "6": -14.5,
                    "7": 5.0,
                    "8": 8.0
                  },
                  "by_seed": {
                    "10": 0.6666666666666666,
                    "11": -2.3333333333333335
                  },
                  "mean": -0.8333333333333334
                }
              },
              "selection_or_promotion": false
            }
          },
          "fit_count": 90,
          "fit_seal_sha256": "600872dc7b153f634ff7fda3436ed4b76716db9716fb4e02bc7064b0b1c476ba",
          "hosts_sha256": "b710d45cc126dbcfa24f2168c645a15698c15f0550c70a83d4db34444efd2a14",
          "intake_proof": {
            "analysis_receipt_sha256": "1bd4b881416c6172dc0dec99475050b568cb90dd81ff662c2671e81cbceb37d8",
            "artifact_manifest_sha256": "db32f61ff30c556405c23e01caee6a7aedf8d642fad4310c83a841290967a782",
            "contract_sha256": "ffc16419d8fe6bfbe6135d288a7196a1094db4cf8ed27be8da434da85a36659d",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-21_mvcnet_reflection_factor_001_lab10-full-w1",
            "transaction_id": "2026-12-21_mvcnet_reflection_factor_001_lab10-tx",
            "transfer_bytes": 28424314,
            "verified": true
          },
          "next_training_authorized": false,
          "outcome": "NO_SIGNAL",
          "round_id": "mvcnet-reflection-factor-001-v1",
          "run_id": "2026-12-21_mvcnet_reflection_factor_001_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "T",
              "outer": 4,
              "primary_acc_ties": 3,
              "primary_ce_tiebreaks": 2,
              "primary_epoch": 85,
              "seed": 10,
              "source_only_shadow_epoch": 95,
              "task_id": "fit-T-BNCI2014001-seed10-outer4"
            }
          ],
          "transaction_id": "2026-12-21_mvcnet_reflection_factor_001_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "STOP_NO_WHOLE_UTILITY",
        "round_id": "mvcnet-reflection-factor-001-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-reflection-factor-001-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-reflection-factor-001-v1",
      "round_id": "mvcnet-reflection-factor-001-v1",
      "run": {
        "bundle_id": "2026-12-21_mvcnet_reflection_factor_001_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 20.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 185,
        "recorded_at": "2026-12-21T15:20:59.251039+00:00",
        "round_id": "mvcnet-reflection-factor-001-v1",
        "run_prefix": "2026-12-21_mvcnet_reflection_factor_001_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-21T15:22:30.858192+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-21_mvcnet_reflection_factor_001_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-21T15:22:50.130018+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-21_mvcnet_reflection_factor_001_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T15:23:31.093105+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-21_mvcnet_reflection_factor_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ffc16419d8fe6bfbe6135d288a7196a1094db4cf8ed27be8da434da85a36659d",
                "execution_seconds": 23.41087031364441,
                "queue_seconds": 14.658294439315796,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-21_mvcnet_reflection_factor_001_lab10-full-w1",
                "transaction_id": "2026-12-21_mvcnet_reflection_factor_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 38.069164752960205
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-21T15:28:16.722384+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-21_mvcnet_reflection_factor_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ffc16419d8fe6bfbe6135d288a7196a1094db4cf8ed27be8da434da85a36659d",
                "execution_seconds": 298.8604140281677,
                "queue_seconds": 24.829351902008057,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-21_mvcnet_reflection_factor_001_lab10-full-w1",
                "transaction_id": "2026-12-21_mvcnet_reflection_factor_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 323.6897659301758
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-22T05:32:05.942366+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-21_mvcnet_reflection_factor_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ffc16419d8fe6bfbe6135d288a7196a1094db4cf8ed27be8da434da85a36659d",
                "execution_seconds": 50928.190383434296,
                "queue_seconds": 25.7535560131073,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-21_mvcnet_reflection_factor_001_lab10-full-w1",
                "transaction_id": "2026-12-21_mvcnet_reflection_factor_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 50953.9439394474
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-22T05:39:58.362822+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-21_mvcnet_reflection_factor_001_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "ffc16419d8fe6bfbe6135d288a7196a1094db4cf8ed27be8da434da85a36659d",
                "execution_seconds": 51375.7217130661,
                "queue_seconds": 28.5641987323761,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-21_mvcnet_reflection_factor_001_lab10-full-w1",
                "transaction_id": "2026-12-21_mvcnet_reflection_factor_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 51404.28591179848
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-22T05:44:57.459123+00:00",
            "result": {
              "analysis_receipt_sha256": "1bd4b881416c6172dc0dec99475050b568cb90dd81ff662c2671e81cbceb37d8",
              "artifact_manifest_sha256": "db32f61ff30c556405c23e01caee6a7aedf8d642fad4310c83a841290967a782",
              "contract_sha256": "ffc16419d8fe6bfbe6135d288a7196a1094db4cf8ed27be8da434da85a36659d",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-21_mvcnet_reflection_factor_001_lab10-full-w1",
              "transaction_id": "2026-12-21_mvcnet_reflection_factor_001_lab10-tx",
              "transfer_bytes": 28424314,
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
        "mvcnet_signed_detail_analysis": {
          "arm_pass": {
            "S": false
          },
          "check_count": 54,
          "contract_sha256": "6208b7898c64468e3dea64990349125319e9161ab47d6d930d97d79e820e524d",
          "datasets": {
            "BNCI2014001": {
              "arm_accuracy_pct": {
                "F": 60.48418209876543,
                "M4": 59.866898148148145,
                "S": 61.902006172839506
              },
              "arm_pass": {
                "S": false
              },
              "contrasts_pp": {
                "F-M4": {
                  "by_person": {
                    "0": 2.170138888888889,
                    "1": 0.08680555555555555,
                    "2": -5.642361111111111,
                    "3": -1.7361111111111112,
                    "4": 5.46875,
                    "5": 5.121527777777778,
                    "6": 1.9097222222222223,
                    "7": -1.0416666666666667,
                    "8": -0.78125
                  },
                  "by_seed": {
                    "12": 0.9452160493827161,
                    "13": 0.28935185185185186
                  },
                  "largest_gain_person": 4,
                  "mean": 0.6172839506172839,
                  "mean_excluding_largest_gain_person": 0.010850694444444444,
                  "new_correct": 1138,
                  "new_wrong": 1074
                },
                "S-F": {
                  "by_person": {
                    "0": -2.2569444444444446,
                    "1": 4.340277777777778,
                    "2": 3.6458333333333335,
                    "3": 5.381944444444445,
                    "4": 2.4305555555555554,
                    "5": -2.170138888888889,
                    "6": 1.6493055555555556,
                    "7": 0.5208333333333334,
                    "8": -0.78125
                  },
                  "by_seed": {
                    "12": 0.7330246913580247,
                    "13": 2.1026234567901234
                  },
                  "checks": {
                    "harm_guard": true,
                    "loo_positive": true,
                    "minimum": true,
                    "people_positive": true,
                    "seed_positive": true,
                    "severe_guard": true
                  },
                  "largest_gain_person": 3,
                  "leave_one_out_pp": {
                    "0": 1.8771701388888888,
                    "1": 1.0525173611111112,
                    "2": 1.1393229166666667,
                    "3": 0.9223090277777778,
                    "4": 1.2912326388888888,
                    "5": 1.8663194444444444,
                    "6": 1.3888888888888888,
                    "7": 1.5299479166666667,
                    "8": 1.6927083333333333
                  },
                  "mean": 1.4178240740740742,
                  "mean_excluding_largest_gain_person": 0.9223090277777778,
                  "new_correct": 943,
                  "new_wrong": 796,
                  "people_harmed_10": [],
                  "people_harmed_5": [],
                  "person_bootstrap95": [
                    -0.29899691358024705,
                    3.10570987654321
                  ],
                  "positive_people": 6,
                  "threshold_pp": 0.6
                },
                "S-M4": {
                  "by_person": {
                    "0": -0.08680555555555555,
                    "1": 4.427083333333333,
                    "2": -1.9965277777777777,
                    "3": 3.6458333333333335,
                    "4": 7.899305555555555,
                    "5": 2.951388888888889,
                    "6": 3.5590277777777777,
                    "7": -0.5208333333333334,
                    "8": -1.5625
                  },
                  "by_seed": {
                    "12": 1.6782407407407407,
                    "13": 2.3919753086419755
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
                    "0": 2.3003472222222223,
                    "1": 1.7361111111111112,
                    "2": 2.5390625,
                    "3": 1.8337673611111112,
                    "4": 1.3020833333333333,
                    "5": 1.9205729166666667,
                    "6": 1.8446180555555556,
                    "7": 2.3546006944444446,
                    "8": 2.4848090277777777
                  },
                  "mean": 2.035108024691358,
                  "mean_excluding_largest_gain_person": 1.3020833333333333,
                  "new_correct": 1212,
                  "new_wrong": 1001,
                  "people_harmed_10": [],
                  "people_harmed_5": [],
                  "person_bootstrap95": [
                    0.06751543209876544,
                    4.060570987654321
                  ],
                  "positive_people": 5,
                  "threshold_pp": 1.0
                }
              },
              "dataset": "BNCI2014001",
              "descriptive_timing": {
                "F": {
                  "median_seconds": 179.1535,
                  "observed_without_contention": 0
                },
                "M4": {
                  "median_seconds": 163.236,
                  "observed_without_contention": 0
                },
                "S": {
                  "median_seconds": 142.1485,
                  "observed_without_contention": 1
                }
              },
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "source_probes": {
                  "fit-F-BNCI2014001-seed12-outer0": [
                    {
                      "affine_l2": [],
                      "detail_grad": 11.499806303404679,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9997009335993076,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.337992520628869,
                        2.3202449380821903,
                        7.4265196807978855,
                        3.1430301974615937
                      ],
                      "head_grad_cos": [
                        0.4986770314133267,
                        0.48397332110466823,
                        0.4788387334175658
                      ],
                      "loss_by_route": [
                        1.3876906633377075,
                        1.4022862911224365,
                        1.3689930438995361,
                        1.4067798852920532
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010450809262692928,
                        0.009942924603819847,
                        0.010160770267248154,
                        0.009950561448931694
                      ]
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 8.563719216431508,
                      "detail_logit_rms": 0.6408985695332007,
                      "detail_rms": 0.9998155984534656,
                      "detail_weight": 0.6870350093290156,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        10.22382425458514,
                        3.046794761915306,
                        13.327148215686806,
                        3.243518489717407
                      ],
                      "head_grad_cos": [
                        0.6319689118751175,
                        0.6421455480357929,
                        0.644331177425933
                      ],
                      "loss_by_route": [
                        0.9436718225479126,
                        0.9688463807106018,
                        1.0345818996429443,
                        0.9863905906677246
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012011428363621235,
                        0.012706463923677802,
                        0.012758620316162705,
                        0.011523117558681406
                      ]
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 5.193692453291576,
                      "detail_logit_rms": 1.1750979002926285,
                      "detail_rms": 0.9996784920658922,
                      "detail_weight": 1.521522174522621,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        11.533776439756663,
                        1.462600376864328,
                        9.582207069271409,
                        1.4860704308409907
                      ],
                      "head_grad_cos": [
                        0.44244734630229976,
                        0.38300717320809363,
                        0.5846228285876365
                      ],
                      "loss_by_route": [
                        0.40959009528160095,
                        0.4865957498550415,
                        0.4810488224029541,
                        0.44223448634147644
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012076908977178391,
                        0.014583486830815673,
                        0.01351435463038797,
                        0.014356411003973335
                      ]
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 6.47952933841609,
                      "detail_logit_rms": 1.5286573453858354,
                      "detail_rms": 0.9993000226117044,
                      "detail_weight": 1.8159738861658865,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        12.62151599421587,
                        1.2407392518966571,
                        14.539769453364592,
                        1.0529202564699691
                      ],
                      "head_grad_cos": [
                        0.19105498894800027,
                        0.23132275359576798,
                        0.2692680539334205
                      ],
                      "loss_by_route": [
                        0.6028575301170349,
                        0.5272612571716309,
                        0.7974255084991455,
                        0.6211337447166443
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014360140266944654,
                        0.014194081770256162,
                        0.014837626753433142,
                        0.014713926150761836
                      ]
                    }
                  ],
                  "fit-F-BNCI2014001-seed12-outer1": [
                    {
                      "affine_l2": [],
                      "detail_grad": 11.795980426069482,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9997140933178319,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.49529043265368,
                        2.157155069842422,
                        7.260702257376112,
                        3.3226893508940973
                      ],
                      "head_grad_cos": [
                        0.5041280059613504,
                        0.4989246871694557,
                        0.4771320110209417
                      ],
                      "loss_by_route": [
                        1.380375623703003,
                        1.4010100364685059,
                        1.370349407196045,
                        1.408159613609314
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010454659117385745,
                        0.010014437837526202,
                        0.009554157964885235,
                        0.010081796906888485
                      ]
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 8.778244834186745,
                      "detail_logit_rms": 0.6154097398996701,
                      "detail_rms": 0.999796473453213,
                      "detail_weight": 0.6806760720110206,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        10.305744469122159,
                        2.9441951105959143,
                        11.099309532914354,
                        3.036249221735554
                      ],
                      "head_grad_cos": [
                        0.5448264781074139,
                        0.5920477165582774,
                        0.6447005479887337
                      ],
                      "loss_by_route": [
                        0.9456915855407715,
                        0.9513595104217529,
                        0.9822059869766235,
                        0.9694667458534241
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01229555020108819,
                        0.01235929410904646,
                        0.011589949310291559,
                        0.012100696563720703
                      ]
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 6.643250215445592,
                      "detail_logit_rms": 1.2229041100227755,
                      "detail_rms": 0.9996929696772436,
                      "detail_weight": 1.5388073356691205,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        11.088550323962846,
                        1.4870879485853912,
                        16.42917581703733,
                        1.4589435377524849
                      ],
                      "head_grad_cos": [
                        0.1659204806819073,
                        0.16855655176455095,
                        0.21607636301286795
                      ],
                      "loss_by_route": [
                        0.4600120186805725,
                        0.5654639005661011,
                        0.629632830619812,
                        0.5590086579322815
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.01501851822831668,
                        0.015446091349936353,
                        0.01484079914246017,
                        0.01378474896773696
                      ]
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 5.263001511306808,
                      "detail_logit_rms": 1.4705689128451593,
                      "detail_rms": 0.9992165865610201,
                      "detail_weight": 1.801326230909749,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        11.587840736512298,
                        1.000122597028008,
                        12.613564081651152,
                        1.1674175390991073
                      ],
                      "head_grad_cos": [
                        0.40850452122716596,
                        0.39800778044667684,
                        0.38967260143143745
                      ],
                      "loss_by_route": [
                        0.5394253134727478,
                        0.4474415183067322,
                        0.4805496335029602,
                        0.3792993724346161
                      ],
                      "reconstructed_loss_error": 1.1920928955078125e-07,
                      "route_common_abs": [
                        0.013633574877961685,
                        0.014610538550186902,
                        0.014731766888871789,
                        0.013996145455166698
                      ]
                    }
                  ],
                  "fit-F-BNCI2014001-seed12-outer2": [
                    {
                      "affine_l2": [],
                      "detail_grad": 12.097461655929736,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9997184477641682,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.70505226993891,
                        2.104057433822689,
                        7.231838929794137,
                        3.4455428357857967
                      ],
                      "head_grad_cos": [
                        0.5172704631401764,
                        0.5130620948432804,
                        0.49162409850751565
                      ],
                      "loss_by_route": [
                        1.379352331161499,
                        1.406794548034668,
                        1.3697320222854614,
                        1.4027583599090576
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.01052191760390997,
                        0.010059926891699433,
                        0.009586428524926305,
                        0.010108191287145019
                      ]
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 8.367641978355309,
                      "detail_logit_rms": 0.59133646373512,
                      "detail_rms": 0.9997932907719517,
                      "detail_weight": 0.6391403995478736,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        10.124168712718953,
                        2.749181969125904,
                        11.952427139336537,
                        2.4182881416970075
                      ],
                      "head_grad_cos": [
                        0.46715920138438005,
                        0.5221734510131706,
                        0.43697242423496085
                      ],
                      "loss_by_route": [
                        0.9844720959663391,
                        0.9735404253005981,
                        1.0049805641174316,
                        0.962330162525177
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.012903783470392227,
                        0.012042696122080088,
                        0.012666460126638412,
                        0.012212160509079695
                      ]
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 6.986473354114312,
                      "detail_logit_rms": 1.1519632378827984,
                      "detail_rms": 0.999629401059216,
                      "detail_weight": 1.523562561600284,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        11.868451060850044,
                        1.4593461952306286,
                        19.97143550115486,
                        1.7501629109052648
                      ],
                      "head_grad_cos": [
                        0.3092519384735447,
                        0.3763194223817711,
                        0.2956456004357284
                      ],
                      "loss_by_route": [
                        0.8206030130386353,
                        0.7776587009429932,
                        0.7252384424209595,
                        0.8080281615257263
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.012696346268057823,
                        0.015477949887099385,
                        0.012543218210339546,
                        0.015347630716860294
                      ]
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 5.266349614044497,
                      "detail_logit_rms": 1.4956218806335202,
                      "detail_rms": 0.9993140561512712,
                      "detail_weight": 1.7946220336135812,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        11.886618729472529,
                        1.0001501641893018,
                        14.969870909087229,
                        0.8623532361670396
                      ],
                      "head_grad_cos": [
                        0.2707969816894475,
                        0.2717495876011099,
                        0.3769630722434621
                      ],
                      "loss_by_route": [
                        0.5355270504951477,
                        0.5112214088439941,
                        0.5201908349990845,
                        0.46969074010849
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.013098993978928775,
                        0.014486594795016572,
                        0.013965231133624911,
                        0.014915573796315584
                      ]
                    }
                  ],
                  "fit-F-BNCI2014001-seed12-outer3": [
                    {
                      "affine_l2": [],
                      "detail_grad": 11.785253727804625,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.999715808696378,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.804970021575382,
                        2.0270209529476,
                        7.074957988854339,
                        3.4769674751442254
                      ],
                      "head_grad_cos": [
                        0.5141054810137771,
                        0.5195657625460336,
                        0.4936303463218714
                      ],
                      "loss_by_route": [
                        1.3867920637130737,
                        1.4051915407180786,
                        1.3681490421295166,
                        1.3971529006958008
                      ],
                      "reconstructed_loss_error": 4.76837158203125e-07,
                      "route_common_abs": [
                        0.010508384555578232,
                        0.01003858563490212,
                        0.009550581220537424,
                        0.01007842575199902
                      ]
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 8.697180494330967,
                      "detail_logit_rms": 0.6210580096238959,
                      "detail_rms": 0.9997938483028097,
                      "detail_weight": 0.6441442359366656,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        10.863475462821494,
                        2.557518311221956,
                        13.933128772535646,
                        2.8529109001082964
                      ],
                      "head_grad_cos": [
                        0.5116258682525388,
                        0.5082758375791758,
                        0.4808702938120416
                      ],
                      "loss_by_route": [
                        0.9806615710258484,
                        0.9269529581069946,
                        1.030874490737915,
                        0.9805763363838196
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.011993501568213105,
                        0.012666498078033328,
                        0.010683447355404496,
                        0.012872944585978985
                      ]
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 6.7030675050443715,
                      "detail_logit_rms": 1.1101483933878415,
                      "detail_rms": 0.9996709041089707,
                      "detail_weight": 1.5156314320923552,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        11.16972133194793,
                        1.3352768641873511,
                        15.341561729099274,
                        1.6647240376700039
                      ],
                      "head_grad_cos": [
                        0.11982716710123163,
                        0.264839639496946,
                        0.43945141859881637
                      ],
                      "loss_by_route": [
                        0.6967175006866455,
                        0.5940355062484741,
                        0.6334549188613892,
                        0.6304901242256165
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014667671464849263,
                        0.013686190824955702,
                        0.015125395799259422,
                        0.015382268683424627
                      ]
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 5.120930631185695,
                      "detail_logit_rms": 1.5036000096268718,
                      "detail_rms": 0.9995444802297317,
                      "detail_weight": 1.8150242763298736,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        14.036237818383105,
                        1.1544461111322708,
                        10.50006248190501,
                        0.7983485219718488
                      ],
                      "head_grad_cos": [
                        0.19816751844399444,
                        0.3899998628314718,
                        0.33161151914984904
                      ],
                      "loss_by_route": [
                        0.4825279116630554,
                        0.5292237997055054,
                        0.4693533480167389,
                        0.5127195119857788
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01525778477662243,
                        0.015511502060689963,
                        0.014822136887232773,
                        0.014579512178897858
                      ]
                    }
                  ],
                  "fit-F-BNCI2014001-seed12-outer4": [
                    {
                      "affine_l2": [],
                      "detail_grad": 11.816208856177045,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9997124502770205,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.9132522066589495,
                        1.9794158903402421,
                        7.314956905527376,
                        3.5341190476207904
                      ],
                      "head_grad_cos": [
                        0.5143181545770179,
                        0.5222949866795024,
                        0.5021546708330396
                      ],
                      "loss_by_route": [
                        1.3888272047042847,
                        1.4048595428466797,
                        1.369315505027771,
                        1.399261474609375
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010521725751459599,
                        0.010043218033388257,
                        0.009564678184688091,
                        0.010080079082399607
                      ]
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 8.19147197773992,
                      "detail_logit_rms": 0.5835569158133262,
                      "detail_rms": 0.9997782146870675,
                      "detail_weight": 0.6306966955215392,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        8.555451701047375,
                        2.1782441227947227,
                        12.872564897468077,
                        2.5846294063816075
                      ],
                      "head_grad_cos": [
                        0.5020657150268284,
                        0.5210616409570659,
                        0.5088547918319755
                      ],
                      "loss_by_route": [
                        0.9125411510467529,
                        0.9106072187423706,
                        0.9353063702583313,
                        0.9274216890335083
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.011623133905231953,
                        0.012137715704739094,
                        0.011735151172615588,
                        0.012942274566739798
                      ]
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 6.983159268282983,
                      "detail_logit_rms": 1.1605348066380887,
                      "detail_rms": 0.9996092736858422,
                      "detail_weight": 1.5296321483433901,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        13.387162061340657,
                        1.7619333600433484,
                        15.917421258708579,
                        1.5407141823903168
                      ],
                      "head_grad_cos": [
                        0.37565904135779704,
                        0.41309763640378216,
                        0.3097961706588587
                      ],
                      "loss_by_route": [
                        0.7377077341079712,
                        0.5308778285980225,
                        0.6158091425895691,
                        0.7112762331962585
                      ],
                      "reconstructed_loss_error": 2.384185791015625e-07,
                      "route_common_abs": [
                        0.01545775322817633,
                        0.012904582149531052,
                        0.015048818458126334,
                        0.015481635398828075
                      ]
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 5.564919329355013,
                      "detail_logit_rms": 1.3813238935162395,
                      "detail_rms": 0.9992594330575542,
                      "detail_weight": 1.7995149163819135,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        13.934351278159935,
                        1.0192850812314653,
                        13.601178624831098,
                        0.9205709069695589
                      ],
                      "head_grad_cos": [
                        0.21801284469782978,
                        0.25706624859269983,
                        0.41879744231487215
                      ],
                      "loss_by_route": [
                        0.4858767092227936,
                        0.4461311101913452,
                        0.43472570180892944,
                        0.5582950115203857
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.015349026012700051,
                        0.015135752008063719,
                        0.013221452361904085,
                        0.014668600168079138
                      ]
                    }
                  ],
                  "fit-F-BNCI2014001-seed12-outer5": [
                    {
                      "affine_l2": [],
                      "detail_grad": 11.094705987189874,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.9997142822734822,
                      "detail_weight": 0.0,
                      "epoch": 1,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        5.420915716526886,
                        2.029692847803503,
                        8.540867861839432,
                        3.548587548029934
                      ],
                      "head_grad_cos": [
                        0.5222418893020839,
                        0.5257154182714243,
                        0.5039492590762644
                      ],
                      "loss_by_route": [
                        1.3779016733169556,
                        1.387404441833496,
                        1.3546159267425537,
                        1.385969638824463
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.010625289287418127,
                        0.010205639409832656,
                        0.00967562384903431,
                        0.010228291619569063
                      ]
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 8.670654485924462,
                      "detail_logit_rms": 0.6183703947583317,
                      "detail_rms": 0.9997925003600538,
                      "detail_weight": 0.69166250366234,
                      "epoch": 5,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        11.9985237329688,
                        1.9874939623425176,
                        16.933424120024586,
                        3.1653752468012337
                      ],
                      "head_grad_cos": [
                        0.4328751852369646,
                        0.48445055313398977,
                        0.4890110615908401
                      ],
                      "loss_by_route": [
                        1.0228378772735596,
                        0.9957634210586548,
                        1.0483533143997192,
                        0.9539308547973633
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.013084566249744967,
                        0.014181473758071661,
                        0.012960509862750769,
                        0.013032165355980396
                      ]
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 6.611438699203568,
                      "detail_logit_rms": 1.1992720783860253,
                      "detail_rms": 0.9996622840033571,
                      "detail_weight": 1.531335154621986,
                      "epoch": 50,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        13.987446146769365,
                        1.6042522654164433,
                        15.433649070852997,
                        1.4160400785023257
                      ],
                      "head_grad_cos": [
                        0.3459946359937225,
                        0.4392750827179507,
                        0.33821443101271587
                      ],
                      "loss_by_route": [
                        0.6125842332839966,
                        0.5478265285491943,
                        0.6424227952957153,
                        0.599719226360321
                      ],
                      "reconstructed_loss_error": 0.0,
                      "route_common_abs": [
                        0.014454449266025904,
                        0.015417494848594115,
                        0.01356596959521994,
                        0.013026508269831538
                      ]
                    },
                    {
                      "affine_l2": [],
                      "detail_grad": 5.1137938190681265,
                      "detail_logit_rms": 1.5505580275562583,
                      "detail_rms": 0.9994700091868638,
                      "detail_weight": 1.8288813669587753,
                      "epoch": 100,
                      "feature_rel_l2": [
                        0.0,
                        0.0,
                        0.0
                      ],
                      "group_within_grad_l2": [
                        11.589408693516996,
                        1.174955214204584,
                        10.057059554981015,
                        0.8875523873229798
                      ],
                      "head_grad_cos": [
                        0.36882634593719127,
                        0.4175685602333852,
                        0.4674524870485571
                      ],
                      "loss_by_route": [
                        0.4280199110507965,
                        0.3790120482444763,
                        0.4851420521736145,
                        0.38454580307006836
                      ],
                      "reconstructed_loss_error": 1.1920928955078125e-07,
                      "route_common_abs": [
                        0.014753040042705834,
                        0.014677477258373983,
                        0.01451039285166189,
                        0.014877196488669142
                      ]
                    }
                  ],
                  "fit-F-BNCI2014001-seed12-outer6": [
                    {
                      "affine_l2": [],
                      "detail_grad": 11.230889408291418,
                      "detail_logit_rms": 0.0,
                      "detail_rms": 0.99971434241980
```
