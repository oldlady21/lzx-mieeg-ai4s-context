# State 阅读分段 11

完整脱敏文件：`ai4s/programs/mvcnet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`093ed5a398310d9e5becd942186041c51e388fb87d426b0459019f9b9c783d1f`。UTF-8 字节范围：[5000000, 5500000) / 32954666。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
h": 99,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Cw-BNCI2014001-seed8-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 18.40504388809204,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5360054347826086,
                        "train_loss": 4.36838788164073,
                        "val_acc": 0.5678879310344828,
                        "val_ce_original": 1.0777816061178842,
                        "val_ce_sample_weighted": 1.078192600299572
                      },
                      "11-20": {
                        "gradient_l2": 20.064576435089112,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.651983695652174,
                        "train_loss": 3.54506384915319,
                        "val_acc": 0.6566810344827586,
                        "val_ce_original": 0.8972437308231991,
                        "val_ce_sample_weighted": 0.9018697531058869
                      },
                      "21-30": {
                        "gradient_l2": 20.17432098388672,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6827717391304348,
                        "train_loss": 3.285503907039248,
                        "val_acc": 0.6890086206896551,
                        "val_ce_original": 0.8315754713614781,
                        "val_ce_sample_weighted": 0.8383297363231922
                      },
                      "81-90": {
                        "gradient_l2": 17.588288688659667,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.737336956521739,
                        "train_loss": 2.80292426943779,
                        "val_acc": 0.726616379310345,
                        "val_ce_original": 0.7494893584648767,
                        "val_ce_sample_weighted": 0.7566630810499192
                      },
                      "91-100": {
                        "gradient_l2": 20.496882724761964,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7455434782608695,
                        "train_loss": 2.7384735035485237,
                        "val_acc": 0.7314655172413793,
                        "val_ce_original": 0.7496824183066686,
                        "val_ce_sample_weighted": 0.7564816047405374
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.77988052368164,
                      "learning_rate": 0.001,
                      "train_acc": 0.7578804347826087,
                      "train_loss": 2.6944049822873084,
                      "val_acc": 0.7467672413793104,
                      "val_ce_original": 0.7380239983399709,
                      "val_ce_sample_weighted": 0.7447576995553642
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Cw-BNCI2014001-seed8-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.014068412780762,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5285054347826088,
                        "train_loss": 4.40161207379966,
                        "val_acc": 0.5554956896551724,
                        "val_ce_original": 1.0896213507652284,
                        "val_ce_sample_weighted": 1.089594584497912
                      },
                      "11-20": {
                        "gradient_l2": 18.905406379699706,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6445380434782608,
                        "train_loss": 3.592075497939669,
                        "val_acc": 0.6547413793103447,
                        "val_ce_original": 0.9040204373995463,
                        "val_ce_sample_weighted": 0.9083799409455267
                      },
                      "21-30": {
                        "gradient_l2": 19.906950855255126,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6769021739130434,
                        "train_loss": 3.3420587539672852,
                        "val_acc": 0.6758620689655173,
                        "val_ce_original": 0.8470847998062769,
                        "val_ce_sample_weighted": 0.8531870309648844
                      },
                      "81-90": {
                        "gradient_l2": 17.728452968597413,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7380978260869566,
                        "train_loss": 2.7794171376474974,
                        "val_acc": 0.7320043103448277,
                        "val_ce_original": 0.728081649740537,
                        "val_ce_sample_weighted": 0.7371079659667508
                      },
                      "91-100": {
                        "gradient_l2": 20.202139472961427,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7438043478260871,
                        "train_loss": 2.7119417817428197,
                        "val_acc": 0.7379310344827587,
                        "val_ce_original": 0.7245962602893512,
                        "val_ce_sample_weighted": 0.7333290914009357
                      }
                    },
                    "selected": {
                      "gradient_l2": 21.773853302001953,
                      "learning_rate": 0.001,
                      "train_acc": 0.7375,
                      "train_loss": 2.7307495104855506,
                      "val_acc": 0.7489224137931034,
                      "val_ce_original": 0.7197705785433451,
                      "val_ce_sample_weighted": 0.7281651106374017
                    },
                    "selected_epoch": 97,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Cw-BNCI2014001-seed8-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 18.719808292388915,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5352445652173914,
                        "train_loss": 4.3574516218284085,
                        "val_acc": 0.5612068965517242,
                        "val_ce_original": 1.072256458600362,
                        "val_ce_sample_weighted": 1.0742738559328278
                      },
                      "11-20": {
                        "gradient_l2": 18.744452476501465,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6548097826086956,
                        "train_loss": 3.4967181826459948,
                        "val_acc": 0.6633620689655173,
                        "val_ce_original": 0.8608365744352341,
                        "val_ce_sample_weighted": 0.8668572915011439
                      },
                      "21-30": {
                        "gradient_l2": 21.741395950317383,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6843478260869565,
                        "train_loss": 3.226051969363772,
                        "val_acc": 0.6961206896551724,
                        "val_ce_original": 0.794148164788882,
                        "val_ce_sample_weighted": 0.8007135792025204
                      },
                      "81-90": {
                        "gradient_l2": 17.719052886962892,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7464130434782608,
                        "train_loss": 2.681759471728884,
                        "val_acc": 0.7564655172413793,
                        "val_ce_original": 0.6635195704301198,
                        "val_ce_sample_weighted": 0.672374487950884
                      },
                      "91-100": {
                        "gradient_l2": 23.308357524871827,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.754429347826087,
                        "train_loss": 2.627566982137746,
                        "val_acc": 0.7509698275862069,
                        "val_ce_original": 0.6610666750868162,
                        "val_ce_sample_weighted": 0.668847185989906
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.901294708251953,
                      "learning_rate": 0.001,
                      "train_acc": 0.7497282608695652,
                      "train_loss": 2.648508637115873,
                      "val_acc": 0.771551724137931,
                      "val_ce_original": 0.6530847787857056,
                      "val_ce_sample_weighted": 0.6605379180661564
                    },
                    "selected_epoch": 87,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Cw-BNCI2014001-seed8-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.579093265533448,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5223641304347826,
                        "train_loss": 4.45840416406763,
                        "val_acc": 0.5433189655172415,
                        "val_ce_original": 1.1047805782159168,
                        "val_ce_sample_weighted": 1.1065809241656597
                      },
                      "11-20": {
                        "gradient_l2": 17.62588815689087,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.634945652173913,
                        "train_loss": 3.6746017353288054,
                        "val_acc": 0.6382543103448277,
                        "val_ce_original": 0.9295304034153622,
                        "val_ce_sample_weighted": 0.9356465637683868
                      },
                      "21-30": {
                        "gradient_l2": 20.623557472229002,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6649728260869565,
                        "train_loss": 3.4369381378436907,
                        "val_acc": 0.6696120689655172,
                        "val_ce_original": 0.8788901402552922,
                        "val_ce_sample_weighted": 0.8848644515563701
                      },
                      "81-90": {
                        "gradient_l2": 17.56494770050049,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7236684782608696,
                        "train_loss": 2.8959498037552014,
                        "val_acc": 0.7149784482758621,
                        "val_ce_original": 0.7848135977983475,
                        "val_ce_sample_weighted": 0.7937852386770577
                      },
                      "91-100": {
                        "gradient_l2": 18.103839015960695,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7316576086956521,
                        "train_loss": 2.8366597868245225,
                        "val_acc": 0.7120689655172413,
                        "val_ce_original": 0.7862269763151805,
                        "val_ce_sample_weighted": 0.7948594482808278
                      }
                    },
                    "selected": {
                      "gradient_l2": 22.823772430419922,
                      "learning_rate": 0.001,
                      "train_acc": 0.721195652173913,
                      "train_loss": 2.929475895289717,
                      "val_acc": 0.7306034482758621,
                      "val_ce_original": 0.7725655635197958,
                      "val_ce_sample_weighted": 0.7835938909958149
                    },
                    "selected_epoch": 76,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Cw-BNCI2014001-seed8-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.684569358825684,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5203532608695651,
                        "train_loss": 4.481003789244028,
                        "val_acc": 0.5440732758620689,
                        "val_ce_original": 1.116721782684326,
                        "val_ce_sample_weighted": 1.1177578732885163
                      },
                      "11-20": {
                        "gradient_l2": 19.89755630493164,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6282608695652174,
                        "train_loss": 3.736972815003888,
                        "val_acc": 0.6184267241379311,
                        "val_ce_original": 0.9657713778813681,
                        "val_ce_sample_weighted": 0.9695763143999823
                      },
                      "21-30": {
                        "gradient_l2": 20.5674090385437,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.656141304347826,
                        "train_loss": 3.5194861876553505,
                        "val_acc": 0.6535560344827586,
                        "val_ce_original": 0.9085529673099518,
                        "val_ce_sample_weighted": 0.9143985999041592
                      },
                      "81-90": {
                        "gradient_l2": 18.832412815093996,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7171739130434782,
                        "train_loss": 2.9792649595901883,
                        "val_acc": 0.7015086206896551,
                        "val_ce_original": 0.8193130681912104,
                        "val_ce_sample_weighted": 0.8283437859395455
                      },
                      "91-100": {
                        "gradient_l2": 18.904772567749024,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7243478260869566,
                        "train_loss": 2.9059591963373386,
                        "val_acc": 0.7017241379310344,
                        "val_ce_original": 0.8132919430732727,
                        "val_ce_sample_weighted": 0.8219268391872274
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.373859405517578,
                      "learning_rate": 0.001,
                      "train_acc": 0.7192934782608695,
                      "train_loss": 2.935686333426114,
                      "val_acc": 0.7198275862068966,
                      "val_ce_original": 0.8036414186159769,
                      "val_ce_sample_weighted": 0.8128601929237103
                    },
                    "selected_epoch": 99,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Cw-BNCI2014001-seed8-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 19.347830963134765,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5252173913043479,
                        "train_loss": 4.433379963348651,
                        "val_acc": 0.5592672413793104,
                        "val_ce_original": 1.0751677270730338,
                        "val_ce_sample_weighted": 1.0816103908522376
                      },
                      "11-20": {
                        "gradient_l2": 21.114970779418947,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6311684782608695,
                        "train_loss": 3.683818092839471,
                        "val_acc": 0.6334051724137932,
                        "val_ce_original": 0.9146377305189768,
                        "val_ce_sample_weighted": 0.9229802127542166
                      },
                      "21-30": {
                        "gradient_l2": 22.04571752548218,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6580978260869565,
                        "train_loss": 3.4762704027110125,
                        "val_acc": 0.6653017241379311,
                        "val_ce_original": 0.8513158990939458,
                        "val_ce_sample_weighted": 0.8618879008909751
                      },
                      "81-90": {
                        "gradient_l2": 20.202336502075195,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7217934782608696,
                        "train_loss": 2.924554649714766,
                        "val_acc": 0.7089439655172415,
                        "val_ce_original": 0.7746761246522268,
                        "val_ce_sample_weighted": 0.7858750154232156
                      },
                      "91-100": {
                        "gradient_l2": 19.022749996185304,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7299456521739132,
                        "train_loss": 2.840468539657264,
                        "val_acc": 0.7076508620689655,
                        "val_ce_original": 0.7759556380907695,
                        "val_ce_sample_weighted": 0.7881116652283173
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.644662857055664,
                      "learning_rate": 0.001,
                      "train_acc": 0.7315217391304348,
                      "train_loss": 2.8498219416059296,
                      "val_acc": 0.7252155172413793,
                      "val_ce_original": 0.7769497632980347,
                      "val_ce_sample_weighted": 0.7895834466506695
                    },
                    "selected_epoch": 91,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Cw-BNCI2014001-seed9-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.888046169281004,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5159510869565218,
                        "train_loss": 4.479204435595151,
                        "val_acc": 0.5629310344827586,
                        "val_ce_original": 1.0778354215621948,
                        "val_ce_sample_weighted": 1.0856101387533648
                      },
                      "11-20": {
                        "gradient_l2": 19.711733627319337,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6310326086956521,
                        "train_loss": 3.69886478144547,
                        "val_acc": 0.6414870689655172,
                        "val_ce_original": 0.8982180982828142,
                        "val_ce_sample_weighted": 0.9113909366829642
                      },
                      "21-30": {
                        "gradient_l2": 18.182354640960693,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6652173913043479,
                        "train_loss": 3.4120264106783367,
                        "val_acc": 0.6676724137931035,
                        "val_ce_original": 0.8451592266559601,
                        "val_ce_sample_weighted": 0.859595721857301
                      },
                      "81-90": {
                        "gradient_l2": 20.373084354400635,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7223369565217392,
                        "train_loss": 2.917254949643694,
                        "val_acc": 0.7070043103448276,
                        "val_ce_original": 0.7780504343907039,
                        "val_ce_sample_weighted": 0.7943895724313013
                      },
                      "91-100": {
                        "gradient_l2": 22.220511054992677,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7310326086956522,
                        "train_loss": 2.863725664286778,
                        "val_acc": 0.701293103448276,
                        "val_ce_original": 0.7778688530127208,
                        "val_ce_sample_weighted": 0.7934278107922653
                      }
                    },
                    "selected": {
                      "gradient_l2": 21.059825897216797,
                      "learning_rate": 0.001,
                      "train_acc": 0.7182065217391305,
                      "train_loss": 2.9828033406158974,
                      "val_acc": 0.7165948275862069,
                      "val_ce_original": 0.7967354555924734,
                      "val_ce_sample_weighted": 0.8138201914984604
                    },
                    "selected_epoch": 71,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Cw-BNCI2014001-seed9-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.396186923980714,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5294293478260869,
                        "train_loss": 4.399368061690494,
                        "val_acc": 0.571551724137931,
                        "val_ce_original": 1.054262438217799,
                        "val_ce_sample_weighted": 1.0604472071960054
                      },
                      "11-20": {
                        "gradient_l2": 21.25677433013916,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6630434782608695,
                        "train_loss": 3.4801306921860267,
                        "val_acc": 0.6720905172413792,
                        "val_ce_original": 0.8478900043169657,
                        "val_ce_sample_weighted": 0.8589661460498285
                      },
                      "21-30": {
                        "gradient_l2": 19.235322952270508,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6890760869565218,
                        "train_loss": 3.200286449235061,
                        "val_acc": 0.7006465517241379,
                        "val_ce_original": 0.787075489560763,
                        "val_ce_sample_weighted": 0.7991611286483963
                      },
                      "81-90": {
                        "gradient_l2": 18.962560653686523,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7490760869565218,
                        "train_loss": 2.693060427081996,
                        "val_acc": 0.7425646551724138,
                        "val_ce_original": 0.7106779225667318,
                        "val_ce_sample_weighted": 0.7256079205151262
                      },
                      "91-100": {
                        "gradient_l2": 20.88076820373535,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7537771739130436,
                        "train_loss": 2.6410975071890603,
                        "val_acc": 0.7460129310344827,
                        "val_ce_original": 0.6973132155338924,
                        "val_ce_sample_weighted": 0.7119347622682308
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.956010818481445,
                      "learning_rate": 0.001,
                      "train_acc": 0.7565217391304347,
                      "train_loss": 2.6502382549746284,
                      "val_acc": 0.7586206896551724,
                      "val_ce_original": 0.6909152706464131,
                      "val_ce_sample_weighted": 0.7068946248498457
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Cw-BNCI2014001-seed9-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.191229248046874,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.49600543478260856,
                        "train_loss": 4.590070624187075,
                        "val_acc": 0.5382543103448275,
                        "val_ce_original": 1.119439815680186,
                        "val_ce_sample_weighted": 1.1264100212475348
                      },
                      "11-20": {
                        "gradient_l2": 19.813046646118163,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6172282608695653,
                        "train_loss": 3.8005371151299316,
                        "val_acc": 0.6249999999999999,
                        "val_ce_original": 0.9467813338836034,
                        "val_ce_sample_weighted": 0.9599691293362914
                      },
                      "21-30": {
                        "gradient_l2": 19.12052001953125,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6474728260869566,
                        "train_loss": 3.54452304346808,
                        "val_acc": 0.6483836206896552,
                        "val_ce_original": 0.8940559289852779,
                        "val_ce_sample_weighted": 0.9085621676568326
                      },
                      "81-90": {
                        "gradient_l2": 19.78745517730713,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7110326086956522,
                        "train_loss": 3.016155081370781,
                        "val_acc": 0.678125,
                        "val_ce_original": 0.8230385152498881,
                        "val_ce_sample_weighted": 0.8407348646172161
                      },
                      "91-100": {
                        "gradient_l2": 21.294160652160645,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7129347826086956,
                        "train_loss": 2.9865871610312626,
                        "val_acc": 0.6729525862068966,
                        "val_ce_original": 0.8253810010353725,
                        "val_ce_sample_weighted": 0.842616616857463
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.394845962524414,
                      "learning_rate": 0.001,
                      "train_acc": 0.71875,
                      "train_loss": 2.9646598511728746,
                      "val_acc": 0.6896551724137931,
                      "val_ce_original": 0.8099526206652323,
                      "val_ce_sample_weighted": 0.8285879883272894
                    },
                    "selected_epoch": 87,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Cw-BNCI2014001-seed9-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 18.796753120422363,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5254076086956523,
                        "train_loss": 4.438035347543913,
                        "val_acc": 0.5585129310344827,
                        "val_ce_original": 1.078565548658371,
                        "val_ce_sample_weighted": 1.0847900853074828
                      },
                      "11-20": {
                        "gradient_l2": 20.22564916610718,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6452989130434783,
                        "train_loss": 3.5953765063450254,
                        "val_acc": 0.6587284482758622,
                        "val_ce_original": 0.8772897446155549,
                        "val_ce_sample_weighted": 0.8893544406726441
                      },
                      "21-30": {
                        "gradient_l2": 20.006787300109863,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6773097826086957,
                        "train_loss": 3.3127811953939235,
                        "val_acc": 0.690301724137931,
                        "val_ce_original": 0.8212056801716487,
                        "val_ce_sample_weighted": 0.834358381300137
                      },
                      "81-90": {
                        "gradient_l2": 21.381724452972414,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7394565217391305,
                        "train_loss": 2.773379474056178,
                        "val_acc": 0.7244612068965518,
                        "val_ce_original": 0.7439110824465752,
                        "val_ce_sample_weighted": 0.7599259038937503
                      },
                      "91-100": {
                        "gradient_l2": 25.249581718444823,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7389945652173913,
                        "train_loss": 2.765153394279809,
                        "val_acc": 0.7233836206896551,
                        "val_ce_original": 0.7436710741122563,
                        "val_ce_sample_weighted": 0.7593453945784733
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.939525604248047,
                      "learning_rate": 0.001,
                      "train_acc": 0.7448369565217391,
                      "train_loss": 2.735295686228522,
                      "val_acc": 0.7424568965517241,
                      "val_ce_original": 0.7283330023288727,
                      "val_ce_sample_weighted": 0.7448269426822662
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Cw-BNCI2014001-seed9-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.238989639282227,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5173641304347826,
                        "train_loss": 4.462419708021756,
                        "val_acc": 0.5630387931034483,
                        "val_ce_original": 1.0773089277744294,
                        "val_ce_sample_weighted": 1.0841685506804235
                      },
                      "11-20": {
                        "gradient_l2": 20.736073684692382,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6465217391304348,
                        "train_loss": 3.601879249770066,
                        "val_acc": 0.6574353448275863,
                        "val_ce_original": 0.8829492529233296,
                        "val_ce_sample_weighted": 0.894577360769798
                      },
                      "21-30": {
                        "gradient_l2": 20.292123985290527,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6761684782608697,
                        "train_loss": 3.330415420285587,
                        "val_acc": 0.6811422413793102,
                        "val_ce_original": 0.8359159481525422,
                        "val_ce_sample_weighted": 0.8485772889235925
                      },
                      "81-90": {
                        "gradient_l2": 19.92825241088867,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7397826086956522,
                        "train_loss": 2.7560517339870847,
                        "val_acc": 0.7176724137931035,
                        "val_ce_original": 0.7618650968869527,
                        "val_ce_sample_weighted": 0.7767598483069189
                      },
                      "91-100": {
                        "gradient_l2": 22.85870418548584,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7446739130434782,
                        "train_loss": 2.7267945624631027,
                        "val_acc": 0.7177801724137931,
                        "val_ce_original": 0.7515051746368409,
                        "val_ce_sample_weighted": 0.7657613299016295
                      }
                    },
                    "selected": {
                      "gradient_l2": 23.333389282226562,
                      "learning_rate": 0.001,
                      "train_acc": 0.7372282608695652,
                      "train_loss": 2.7530605957425873,
                      "val_acc": 0.7295258620689655,
                      "val_ce_original": 0.755096576611201,
                      "val_ce_sample_weighted": 0.7701102217723583
                    },
                    "selected_epoch": 88,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Cw-BNCI2014001-seed9-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.131599617004394,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5282065217391304,
                        "train_loss": 4.394598719991487,
                        "val_acc": 0.5654094827586207,
                        "val_ce_original": 1.0685058935483298,
                        "val_ce_sample_weighted": 1.0765656939868269
                      },
                      "11-20": {
                        "gradient_l2": 19.313651466369627,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.653695652173913,
                        "train_loss": 3.513139418075825,
                        "val_acc": 0.6647629310344828,
                        "val_ce_original": 0.8568091426293055,
                        "val_ce_sample_weighted": 0.8686242885630706
                      },
                      "21-30": {
                        "gradient_l2": 19.619239330291748,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6839402173913044,
                        "train_loss": 3.2259683707664757,
                        "val_acc": 0.6932112068965518,
                        "val_ce_original": 0.7942784706751506,
                        "val_ce_sample_weighted": 0.806619336481752
                      },
                      "81-90": {
                        "gradient_l2": 19.80075693130493,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7486413043478262,
                        "train_loss": 2.63794997313927,
                        "val_acc": 0.7383620689655173,
                        "val_ce_original": 0.6843387756745021,
                        "val_ce_sample_weighted": 0.6982747392407779
                      },
                      "91-100": {
                        "gradient_l2": 22.221900367736815,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7531521739130435,
                        "train_loss": 2.614597647354521,
                        "val_acc": 0.7384698275862068,
                        "val_ce_original": 0.6850736917058626,
                        "val_ce_sample_weighted": 0.6992198025871967
                      }
                    },
                    "selected": {
                      "gradient_l2": 22.85616111755371,
                      "learning_rate": 0.001,
                      "train_acc": 0.7684782608695652,
                      "train_loss": 2.563202835362533,
                      "val_acc": 0.7510775862068966,
                      "val_ce_original": 0.6837467610836029,
                      "val_ce_sample_weighted": 0.6959672457185285
                    },
                    "selected_epoch": 92,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Cw-BNCI2014001-seed9-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 18.843741512298585,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5187228260869565,
                        "train_loss": 4.476683055121323,
                        "val_acc": 0.5534482758620689,
                        "val_ce_original": 1.0909572184085845,
                        "val_ce_sample_weighted": 1.0991605834714295
                      },
                      "11-20": {
                        "gradient_l2": 20.935037326812743,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6304076086956522,
                        "train_loss": 3.707520882425637,
                        "val_acc": 0.6418103448275863,
                        "val_ce_original": 0.9123192671934766,
                        "val_ce_sample_weighted": 0.9241690103350015
                      },
                      "21-30": {
                        "gradient_l2": 18.022047805786134,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6595652173913042,
                        "train_loss": 3.4431738820569264,
                        "val_acc": 0.6616379310344829,
                        "val_ce_original": 0.8689458813269931,
                        "val_ce_sample_weighted": 0.8827139388898322
                      },
                      "81-90": {
                        "gradient_l2": 18.497601890563963,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7240489130434783,
                        "train_loss": 2.903338914698568,
                        "val_acc": 0.6984913793103448,
                        "val_ce_original": 0.7729474088549615,
                        "val_ce_sample_weighted": 0.7901527941740791
                      },
                      "91-100": {
                        "gradient_l2": 20.19021816253662,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7252989130434783,
                        "train_loss": 2.878712781955456,
                        "val_acc": 0.6994612068965517,
                        "val_ce_original": 0.7725493747989336,
                        "val_ce_sample_weighted": 0.7891184244176437
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.39964485168457,
                      "learning_rate": 0.001,
                      "train_acc": 0.7288043478260869,
                      "train_loss": 2.8989213705062866,
                      "val_acc": 0.7144396551724138,
                      "val_ce_original": 0.772778699795405,
                      "val_ce_sample_weighted": 0.7888576974128855
                    },
                    "selected_epoch": 85,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Cw-BNCI2014001-seed9-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 20.409116077423096,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5124728260869565,
                        "train_loss": 4.503486445032316,
                        "val_acc": 0.5467672413793103,
                        "val_ce_original": 1.0934294672807057,
                        "val_ce_sample_weighted": 1.1009901079638253
                      },
                      "11-20": {
                        "gradient_l2": 22.836745262145996,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6238315217391304,
                        "train_loss": 3.77429841962354,
                        "val_acc": 0.6349137931034483,
                        "val_ce_original": 0.9231680436929066,
                        "val_ce_sample_weighted": 0.9341411097296353
                      },
                      "21-30": {
                        "gradient_l2": 19.43460636138916,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6514673913043477,
                        "train_loss": 3.537638995565217,
                        "val_acc": 0.6572198275862068,
                        "val_ce_original": 0.8696871709823608,
                        "val_ce_sample_weighted": 0.8822913011600232
                      },
                      "81-90": {
                        "gradient_l2": 18.97609214782715,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7210597826086957,
                        "train_loss": 2.960515377439301,
                        "val_acc": 0.6952586206896553,
                        "val_ce_original": 0.7789075338840484,
                        "val_ce_sample_weighted": 0.7948888925642803
                      },
                      "91-100": {
                        "gradient_l2": 21.07232837677002,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7217119565217391,
                        "train_loss": 2.9279898540727025,
                        "val_acc": 0.6980603448275862,
                        "val_ce_original": 0.7797176996866862,
                        "val_ce_sample_weighted": 0.7943577496142223
                      }
                    },
                    "selected": {
                      "gradient_l2": 25.4348201751709,
                      "learning_rate": 0.001,
                      "train_acc": 0.7010869565217391,
                      "train_loss": 3.1568850073321113,
                      "val_acc": 0.7133620689655172,
                      "val_ce_original": 0.7821059465408325,
                      "val_ce_sample_weighted": 0.7972881804252493
                    },
                    "selected_epoch": 57,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-Cw-BNCI2014001-seed9-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 20.914407825469972,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.509945652173913,
                        "train_loss": 4.496519903478951,
                        "val_acc": 0.5579741379310346,
                        "val_ce_original": 1.0882839771111805,
                        "val_ce_sample_weighted": 1.0938799333983453
                      },
                      "11-20": {
                        "gradient_l2": 24.309476852416992,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6291304347826087,
                        "train_loss": 3.7295635313823303,
                        "val_acc": 0.6391163793103449,
                        "val_ce_original": 0.9162209490935009,
                        "val_ce_sample_weighted": 0.9251112539192725
                      },
                      "21-30": {
                        "gradient_l2": 19.811016273498534,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6553260869565218,
                        "train_loss": 3.506467457064267,
                        "val_acc": 0.6594827586206897,
                        "val_ce_original": 0.8712209014097849,
                        "val_ce_sample_weighted": 0.8812188413636438
                      },
                      "81-90": {
                        "gradient_l2": 19.750646018981932,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7211413043478261,
                        "train_loss": 2.954251210853971,
                        "val_acc": 0.6947198275862069,
                        "val_ce_original": 0.7916632916529973,
                        "val_ce_sample_weighted": 0.8021162043357718
                      },
                      "91-100": {
                        "gradient_l2": 19.844232654571535,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7227717391304348,
                        "train_loss": 2.903430208255505,
                        "val_acc": 0.6994612068965518,
                        "val_ce_original": 0.7861479596296946,
                        "val_ce_sample_weighted": 0.7960953977601282
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.1107234954834,
                      "learning_rate": 0.001,
                      "train_acc": 0.7361413043478261,
                      "train_loss": 2.8733270579370958,
                      "val_acc": 0.7101293103448276,
                      "val_ce_original": 0.7715770522753398,
                      "val_ce_sample_weighted": 0.7803377118603937
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed8-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 18.84383659362793,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5338043478260869,
                        "train_loss": 4.385358576939024,
                        "val_acc": 0.5509698275862069,
                        "val_ce_original": 1.0887366485595702,
                        "val_ce_sample_weighted": 1.0910237686387423
                      },
                      "11-20": {
                        "gradient_l2": 19.826906394958495,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.645,
                        "train_loss": 3.6189060757900107,
                        "val_acc": 0.6483836206896552,
                        "val_ce_original": 0.9065264413754145,
                        "val_ce_sample_weighted": 0.9147669159132858
                      },
                      "21-30": {
                        "gradient_l2": 18.92782793045044,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6718750000000001,
                        "train_loss": 3.366191182876455,
                        "val_acc": 0.6751077586206896,
                        "val_ce_original": 0.8546320019165675,
                        "val_ce_sample_weighted": 0.8642062592095343
                      },
                      "81-90": {
                        "gradient_l2": 18.98677263259888,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7339945652173914,
                        "train_loss": 2.8290409371770666,
                        "val_acc": 0.7227370689655173,
                        "val_ce_original": 0.756424898703893,
                        "val_ce_sample_weighted": 0.7697149237682079
                      },
                      "91-100": {
                        "gradient_l2": 20.814956283569337,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7377173913043478,
                        "train_loss": 2.7725386017355427,
                        "val_acc": 0.725,
                        "val_ce_original": 0.7522047463059426,
                        "val_ce_sample_weighted": 0.764807350471102
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.947830200195312,
                      "learning_rate": 0.001,
                      "train_acc": 0.7472826086956522,
                      "train_loss": 2.763864463773267,
                      "val_acc": 0.7446120689655172,
                      "val_ce_original": 0.7363556037346523,
                      "val_ce_sample_weighted": 0.7490221426404756
                    },
                    "selected_epoch": 91,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed8-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.4323522567749,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5511956521739131,
                        "train_loss": 4.2632856369018555,
                        "val_acc": 0.5784482758620689,
                        "val_ce_original": 1.0543168699741363,
                        "val_ce_sample_weighted": 1.0535131450357107
                      },
                      "11-20": {
                        "gradient_l2": 18.984682178497316,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6671739130434783,
                        "train_loss": 3.4285562100081606,
                        "val_acc": 0.6621767241379309,
                        "val_ce_original": 0.8755748724937439,
                        "val_ce_sample_weighted": 0.8794949987839008
                      },
                      "21-30": {
                        "gradient_l2": 19.169678688049316,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6965217391304348,
                        "train_loss": 3.167846160921557,
                        "val_acc": 0.6942887931034483,
                        "val_ce_original": 0.8119736852248509,
                        "val_ce_sample_weighted": 0.8176635076259744
                      },
                      "81-90": {
                        "gradient_l2": 18.754623222351075,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.758804347826087,
                        "train_loss": 2.634364896396111,
                        "val_acc": 0.7445043103448276,
                        "val_ce_original": 0.7070625046888988,
                        "val_ce_sample_weighted": 0.7165257421033135
                      },
                      "91-100": {
                        "gradient_l2": 20.59436149597168,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7611684782608696,
                        "train_loss": 2.590706144324664,
                        "val_acc": 0.7490301724137931,
                        "val_ce_original": 0.7061792498826981,
                        "val_ce_sample_weighted": 0.7156839544403143
                      }
                    },
                    "selected": {
                      "gradient_l2": 29.34041976928711,
                      "learning_rate": 0.001,
                      "train_acc": 0.7589673913043479,
                      "train_loss": 2.5781253000785567,
                      "val_acc": 0.759698275862069,
                      "val_ce_original": 0.7113289117813111,
                      "val_ce_sample_weighted": 0.72282023265444
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed8-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.07062759399414,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5139673913043479,
                        "train_loss": 4.506818659963278,
                        "val_acc": 0.540625,
                        "val_ce_original": 1.1051700234413147,
                        "val_ce_sample_weighted": 1.1072174748470043
                      },
                      "11-20": {
                        "gradient_l2": 19.435880661010742,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6250543478260869,
                        "train_loss": 3.749670823278099,
                        "val_acc": 0.6261853448275863,
                        "val_ce_original": 0.9374593094984691,
                        "val_ce_sample_weighted": 0.9448689631346998
                      },
                      "21-30": {
                        "gradient_l2": 18.47018356323242,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6524184782608694,
                        "train_loss": 3.5178116025595827,
                        "val_acc": 0.6608836206896551,
                        "val_ce_original": 0.8815987982352574,
                        "val_ce_sample_weighted": 0.8903985687370959
                      },
                      "81-90": {
                        "gradient_l2": 18.972953224182127,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7149728260869564,
                        "train_loss": 2.973205954864108,
                        "val_acc": 0.7024784482758621,
                        "val_ce_original": 0.7856700923045477,
                        "val_ce_sample_weighted": 0.7961487566602641
                      },
                      "91-100": {
                        "gradient_l2": 21.237137031555175,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7251358695652174,
                        "train_loss": 2.9137426777132625,
                        "val_acc": 0.7079741379310345,
                        "val_ce_original": 0.7862635407845178,
                        "val_ce_sample_weighted": 0.796077582137338
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.78894805908203,
                      "learning_rate": 0.001,
                      "train_acc": 0.7206521739130435,
                      "train_loss": 2.9727158546447754,
                      "val_acc": 0.7219827586206896,
                      "val_ce_original": 0.7803721030553182,
                      "val_ce_sample_weighted": 0.7888249713799049
                    },
                    "selected_epoch": 88,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed8-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 18.433405303955077,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5386141304347827,
                        "train_loss": 4.3572863048520585,
                        "val_acc": 0.5675646551724138,
                        "val_ce_original": 1.0705527869860334,
                        "val_ce_sample_weighted": 1.0713378425302176
                      },
                      "11-20": {
                        "gradient_l2": 19.47127676010132,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.656195652173913,
                        "train_loss": 3.523084426748342,
                        "val_acc": 0.6609913793103448,
                        "val_ce_original": 0.8896246492862702,
                        "val_ce_sample_weighted": 0.8951153991551235
                      },
                      "21-30": {
                        "gradient_l2": 19.926478767395018,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6898913043478261,
                        "train_loss": 3.25577247225005,
                        "val_acc": 0.697198275862069,
                        "val_ce_original": 0.8241231328248977,
                        "val_ce_sample_weighted": 0.8306423680535678
                      },
                      "81-90": {
                        "gradient_l2": 17.463934326171874,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7456250000000001,
                        "train_loss": 2.7349649044974096,
                        "val_acc": 0.7316810344827586,
                        "val_ce_original": 0.7399649405479432,
                        "val_ce_sample_weighted": 0.7498691338917304
                      },
                      "91-100": {
                        "gradient_l2": 21.41713171005249,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7498913043478261,
                        "train_loss": 2.682239653940858,
                        "val_acc": 0.7348060344827586,
                        "val_ce_original": 0.7457280582189559,
                        "val_ce_sample_weighted": 0.7553127325814346
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.50419044494629,
                      "learning_rate": 0.001,
                      "train_acc": 0.7502717391304348,
                      "train_loss": 2.665776380177202,
                      "val_acc": 0.7478448275862069,
                      "val_ce_original": 0.732661881049474,
                      "val_ce_sample_weighted": 0.7436183824621397
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed8-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.06603193283081,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5286684782608696,
                        "train_loss": 4.39693829561102,
                        "val_acc": 0.5595905172413793,
                        "val_ce_original": 1.0848038311799368,
                        "val_ce_sample_weighted": 1.0849583617572125
                      },
                      "11-20": {
                        "gradient_l2": 17.3107967376709,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6512771739130435,
                        "train_loss": 3.5369477592665577,
                        "val_acc": 0.6571120689655172,
                        "val_ce_original": 0.8942018860578538,
                        "val_ce_sample_weighted": 0.899171372528734
                      },
                      "21-30": {
                        "gradient_l2": 20.29221115112305,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6819565217391304,
                        "train_loss": 3.261851675757046,
                        "val_acc": 0.6867456896551724,
                        "val_ce_original": 0.8327572820583979,
                        "val_ce_sample_weighted": 0.8385159913835855
                      },
                      "81-90": {
                        "gradient_l2": 16.47977237701416,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7481521739130435,
                        "train_loss": 2.6937860832132143,
                        "val_acc": 0.7438577586206896,
                        "val_ce_original": 0.7173924352725347,
                        "val_ce_sample_weighted": 0.7270123562936125
                      },
                      "91-100": {
                        "gradient_l2": 19.765810203552245,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7535597826086957,
                        "train_loss": 2.653640760224441,
                        "val_acc": 0.740301724137931,
                        "val_ce_original": 0.7202222164471944,
                        "val_ce_sample_weighted": 0.7288575518747856
                      }
                    },
                    "selected": {
                      "gradient_l2": 23.224430084228516,
                      "learning_rate": 0.001,
                      "train_acc": 0.7429347826086956,
                      "train_loss": 2.7422404124819,
                      "val_acc": 0.7586206896551724,
                      "val_ce_original": 0.7135611116886139,
                      "val_ce_sample_weighted": 0.7210567593574524
                    },
                    "selected_epoch": 78,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed8-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.92737808227539,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5494293478260869,
                        "train_loss": 4.270660027142229,
                        "val_acc": 0.5682112068965516,
                        "val_ce_original": 1.052784816424052,
                        "val_ce_sample_weighted": 1.0547334407937936
                      },
                      "11-20": {
                        "gradient_l2": 18.07884225845337,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6627445652173913,
                        "train_loss": 3.444686514344709,
                        "val_acc": 0.6658405172413793,
                        "val_ce_original": 0.8539206806818644,
                        "val_ce_sample_weighted": 0.859627525559787
                      },
                      "21-30": {
                        "gradient_l2": 20.745814037322997,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6910326086956522,
                        "train_loss": 3.1798187153092745,
                        "val_acc": 0.7030172413793103,
                        "val_ce_original": 0.7795214744408926,
                        "val_ce_sample_weighted": 0.785683810710907
                      },
                      "81-90": {
                        "gradient_l2": 18.00119295120239,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.754891304347826,
                        "train_loss": 2.6026309829333734,
                        "val_acc": 0.7515086206896552,
                        "val_ce_original": 0.65838080316782,
                        "val_ce_sample_weighted": 0.6664284062796625
                      },
                      "91-100": {
                        "gradient_l2": 23.009112930297853,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7607065217391306,
                        "train_loss": 2.556634684472248,
                        "val_acc": 0.750646551724138,
                        "val_ce_original": 0.6570877438783645,
                        "val_ce_sample_weighted": 0.664545566974015
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.185020446777344,
                      "learning_rate": 0.001,
                      "train_acc": 0.7546195652173913,
                      "train_loss": 2.6138347531187125,
                      "val_acc": 0.7661637931034483,
                      "val_ce_original": 0.6442566454410553,
                      "val_ce_sample_weighted": 0.65347987516173
                    },
                    "selected_epoch": 81,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed8-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 14.68624324798584,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5294021739130435,
                        "train_loss": 4.409010318229938,
                        "val_acc": 0.5561422413793105,
                        "val_ce_original": 1.0899955372015635,
                        "val_ce_sample_weighted": 1.0915077026548057
                      },
                      "11-20": {
                        "gradient_l2": 18.97543601989746,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6459510869565218,
                        "train_loss": 3.5970808070281457,
                        "val_acc": 0.6447198275862068,
                        "val_ce_original": 0.9129417328039805,
                        "val_ce_sample_weighted": 0.919104462245415
                      },
                      "21-30": {
                        "gradient_l2": 20.154026794433594,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6745923913043479,
                        "train_loss": 3.341912225608168,
                        "val_acc": 0.6735991379310345,
                        "val_ce_original": 0.8596022560199102,
                        "val_ce_sample_weighted": 0.8660208821296692
                      },
                      "81-90": {
                        "gradient_l2": 16.24550266265869,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7304891304347827,
                        "train_loss": 2.852520436665108,
                        "val_acc": 0.7172413793103447,
                        "val_ce_original": 0.7753825337688129,
                        "val_ce_sample_weighted": 0.7848500913587111
                      },
                      "91-100": {
                        "gradient_l2": 18.897425270080568,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7379619565217391,
                        "train_loss": 2.780495310446312,
                        "val_acc": 0.721228448275862,
                        "val_ce_original": 0.7751260693868002,
                        "val_ce_sample_weighted": 0.784627010493443
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.58832550048828,
                      "learning_rate": 0.001,
                      "train_acc": 0.7448369565217391,
                      "train_loss": 2.7635345130131164,
                      "val_acc": 0.7424568965517241,
                      "val_ce_original": 0.7599233190218607,
                      "val_ce_sample_weighted": 0.7712928426676783
                    },
                    "selected_epoch": 97,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed8-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.275335693359375,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5211684782608696,
                        "train_loss": 4.446070460615487,
                        "val_acc": 0.5471982758620689,
                        "val_ce_original": 1.1077876746654511,
                        "val_ce_sample_weighted": 1.1084240046040765
                      },
                      "11-20": {
                        "gradient_l2": 19.632374382019044,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6327717391304348,
                        "train_loss": 3.702883758216069,
                        "val_acc": 0.6168103448275861,
                        "val_ce_original": 0.9620125416914622,
                        "val_ce_sample_weighted": 0.9669731152468714
                      },
                      "21-30": {
                        "gradient_l2": 20.10295009613037,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6611684782608697,
                        "train_loss": 3.4674467037464005,
                        "val_acc": 0.6566810344827586,
                        "val_ce_original": 0.901038416226705,
                        "val_ce_sample_weighted": 0.9079197045030265
                      },
                      "81-90": {
                        "gradient_l2": 18.24573221206665,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.721875,
                        "train_loss": 2.9229028654509577,
                        "val_acc": 0.7036637931034483,
                        "val_ce_original": 0.8005879080295563,
                        "val_ce_sample_weighted": 0.8100900119748611
                      },
                      "91-100": {
                        "gradient_l2": 20.07423629760742,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7285054347826087,
                        "train_loss": 2.8541302699467233,
                        "val_acc": 0.6987068965517242,
                        "val_ce_original": 0.8083648324012757,
                        "val_ce_sample_weighted": 0.8170587280700946
                      }
                    },
                    "selected": {
                      "gradient_l2": 23.47357940673828,
                      "learning_rate": 0.001,
                      "train_acc": 0.7127717391304348,
                      "train_loss": 2.9626174219723405,
                      "val_acc": 0.7198275862068966,
                      "val_ce_original": 0.782502547899882,
                      "val_ce_sample_weighted": 0.7930874701203972
                    },
                    "selected_epoch": 89,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed8-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 20.119120597839355,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5245380434782609,
                        "train_loss": 4.4323245295162845,
                        "val_acc": 0.5545258620689655,
                        "val_ce_original": 1.0734232525030771,
                        "val_ce_sample_weighted": 1.0791318227504862
                      },
                      "11-20": {
                        "gradient_l2": 21.52132978439331,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6352445652173913,
                        "train_loss": 3.6490450830295167,
                        "val_acc": 0.6429956896551724,
                        "val_ce_original": 0.8991933768987656,
                        "val_ce_sample_weighted": 0.9083979249000549
                      },
                      "21-30": {
                        "gradient_l2": 22.09121379852295,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6654076086956522,
                        "train_loss": 3.4147075077583056,
                        "val_acc": 0.6705818965517241,
                        "val_ce_original": 0.8457179943720499,
                        "val_ce_sample_weighted": 0.8559138911551443
                      },
                      "81-90": {
                        "gradient_l2": 18.803575038909912,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7308967391304348,
                        "train_loss": 2.849474083760689,
                        "val_acc": 0.7168103448275862,
                        "val_ce_original": 0.7585479909181595,
                        "val_ce_sample_weighted": 0.7700676187359053
                      },
                      "91-100": {
                        "gradient_l2": 17.37581663131714,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7344836956521739,
                        "train_loss": 2.7917401295283746,
                        "val_acc": 0.7151939655172412,
                        "val_ce_original": 0.7582877701520921,
                        "val_ce_sample_weighted": 0.7709019137867565
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.862260818481445,
                      "learning_rate": 0.001,
                      "train_acc": 0.7402173913043478,
                      "train_loss": 2.8085266269486526,
                      "val_acc": 0.7273706896551724,
                      "val_ce_original": 0.7441483835379282,
                      "val_ce_sample_weighted": 0.7564808890737337
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed9-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 18.07443685531616,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5263043478260869,
                        "train_loss": 4.400948746862082,
                        "val_acc": 0.5717672413793105,
                        "val_ce_original": 1.0568704477945965,
                        "val_ce_sample_weighted": 1.0654367479784734
                      },
                      "11-20": {
                        "gradient_l2": 19.579209899902345,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6383695652173913,
                        "train_loss": 3.635300097383302,
                        "val_acc": 0.6487068965517241,
                        "val_ce_original": 0.8872321728865306,
                        "val_ce_sample_weighted": 0.9002419140832177
                      },
                      "21-30": {
                        "gradient_l2": 18.153920936584473,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6696195652173913,
                        "train_loss": 3.378540781448627,
                        "val_acc": 0.6735991379310344,
                        "val_ce_original": 0.8360531514883041,
                        "val_ce_sample_weighted": 0.850688734856145
                      },
                      "81-90": {
                        "gradient_l2": 17.117761898040772,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7286141304347826,
                        "train_loss": 2.8420252952082405,
                        "val_acc": 0.7091594827586208,
                        "val_ce_original": 0.7711571818590164,
                        "val_ce_sample_weighted": 0.7876790185426843
                      },
                      "91-100": {
                        "gradient_l2": 19.64813346862793,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7345380434782609,
                        "train_loss": 2.8082720768862757,
                        "val_acc": 0.6991379310344827,
                        "val_ce_original": 0.7914565455913544,
                        "val_ce_sample_weighted": 0.8073560218358861
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.199512481689453,
                      "learning_rate": 0.001,
                      "train_acc": 0.7258152173913044,
                      "train_loss": 2.9225301619233757,
                      "val_acc": 0.7219827586206896,
                      "val_ce_original": 0.7740328113238016,
                      "val_ce_sample_weighted": 0.791812873092191
                    },
                    "selected_epoch": 71,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed9-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.80637969970703,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5370108695652174,
                        "train_loss": 4.354745082197518,
                        "val_acc": 0.5761853448275863,
                        "val_ce_original": 1.0441003441810608,
                        "val_ce_sample_weighted": 1.0500986111575161
                      },
                      "11-20": {
                        "gradient_l2": 19.819736766815186,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6647554347826088,
                        "train_loss": 3.439028388878395,
                        "val_acc": 0.6753232758620691,
                        "val_ce_original": 0.8378601813316345,
                        "val_ce_sample_weighted": 0.8481765391497775
                      },
                      "21-30": {
                        "gradient_l2": 19.397315406799315,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6965760869565217,
                        "train_loss": 3.155181795564191,
                        "val_acc": 0.7077586206896551,
                        "val_ce_original": 0.7781976107756297,
                        "val_ce_sample_weighted": 0.7892829851857548
                      },
                      "81-90": {
                        "gradient_l2": 17.373416423797607,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7541304347826088,
                        "train_loss": 2.6415492668234073,
                        "val_acc": 0.7455818965517241,
                        "val_ce_original": 0.7028882916768391,
                        "val_ce_sample_weighted": 0.7158203308952266
                      },
                      "91-100": {
                        "gradient_l2": 19.127797889709473,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7552717391304349,
                        "train_loss": 2.615783362553038,
                        "val_acc": 0.7491379310344828,
                        "val_ce_original": 0.7045199994246165,
                        "val_ce_sample_weighted": 0.7166647687040527
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.484792709350586,
                      "learning_rate": 0.001,
                      "train_acc": 0.752445652173913,
                      "train_loss": 2.6381676669778495,
                      "val_acc": 0.7640086206896551,
                      "val_ce_original": 0.6910542011260986,
                      "val_ce_sample_weighted": 0.7022101581096649
                    },
                    "selected_epoch": 84,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed9-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.584557151794435,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.50625,
                        "train_loss": 4.528239343495204,
                        "val_acc": 0.5487068965517241,
                        "val_ce_original": 1.1085274553298952,
                        "val_ce_sample_weighted": 1.1155765724593194
                      },
                      "11-20": {
                        "gradient_l2": 18.716465282440186,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6222826086956521,
                        "train_loss": 3.7613420334355583,
                        "val_acc": 0.6247844827586206,
                        "val_ce_original": 0.9405063662926356,
                        "val_ce_sample_weighted": 0.9531542949635406
                      },
                      "21-30": {
                        "gradient_l2": 18.560467624664305,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6543206521739131,
                        "train_loss": 3.4866193479505077,
                        "val_acc": 0.6480603448275863,
                        "val_ce_original": 0.8930523506800334,
                        "val_ce_sample_weighted": 0.9077957459564867
                      },
                      "81-90": {
                        "gradient_l2": 17.568689155578614,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7158695652173913,
                        "train_loss": 2.954264115054032,
                        "val_acc": 0.6829741379310346,
                        "val_ce_original": 0.8195092842976253,
                        "val_ce_sample_weighted": 0.8369806677103044
                      },
                      "91-100": {
                        "gradient_l2": 19.977880477905273,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7189945652173912,
                        "train_loss": 2.9235213945651877,
                        "val_acc": 0.6782327586206897,
                        "val_ce_original": 0.8173688906431199,
                        "val_ce_sample_weighted": 0.8347622206498837
                      }
                    },
                    "selected": {
                      "gradient_l2": 21.24249839782715,
                      "learning_rate": 0.001,
                      "train_acc": 0.7195652173913043,
                      "train_loss": 2.9189822591584305,
                      "val_acc": 0.6950431034482759,
                      "val_ce_original": 0.8127328515052795,
                      "val_ce_sample_weighted": 0.8291288357356499
                    },
                    "selected_epoch": 86,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed9-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.677763080596925,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5282880434782607,
                        "train_loss": 4.411427396330341,
                        "val_acc": 0.5699353448275861,
                        "val_ce_original": 1.0663471376895903,
                        "val_ce_sample_weighted": 1.0726605067993031
                      },
                      "11-20": {
                        "gradient_l2": 19.160122680664063,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6563586956521739,
                        "train_loss": 3.544780792039016,
                        "val_acc": 0.6621767241379309,
                        "val_ce_original": 0.8685038673877715,
                        "val_ce_sample_weighted": 0.8803093071641592
                      },
                      "21-30": {
                        "gradient_l2": 19.37094030380249,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6864402173913045,
                        "train_loss": 3.2510292123103968,
                        "val_acc": 0.6873922413793103,
                        "val_ce_original": 0.8144818093379339,
                        "val_ce_sample_weighted": 0.827553249124823
                      },
                      "81-90": {
                        "gradient_l2": 19.833854389190673,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7422826086956522,
                        "train_loss": 2.7563073388461405,
                        "val_acc": 0.7207974137931034,
                        "val_ce_original": 0.7516408461332322,
                        "val_ce_sample_weighted": 0.7682880135445759
                      },
                      "91-100": {
                        "gradient_l2": 20.502339363098145,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7421739130434784,
                        "train_loss": 2.7133481461426308,
                        "val_acc": 0.7202586206896552,
                        "val_ce_original": 0.7512147213021914,
                        "val_ce_sample_weighted": 0.7673992884056322
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.97500991821289,
                      "learning_rate": 0.001,
                      "train_acc": 0.7497282608695652,
                      "train_loss": 2.76156642108128,
                      "val_acc": 0.7316810344827587,
                      "val_ce_original": 0.7406369209289551,
                      "val_ce_sample_weighted": 0.7572303085491575
                    },
                    "selected_epoch": 81,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed9-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.956225490570068,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5187228260869565,
                        "train_loss": 4.443164901897825,
                        "val_acc": 0.5602370689655174,
                        "val_ce_original": 1.0758651661872864,
                        "val_ce_sample_weighted": 1.082498358241443
                      },
                      "11-20": {
                        "gradient_l2": 18.728369808197023,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6516576086956523,
                        "train_loss": 3.570046100534242,
                        "val_acc": 0.6573275862068966,
                        "val_ce_original": 0.8821052227417627,
                        "val_ce_sample_weighted": 0.8939744154954778
                      },
                      "21-30": {
                        "gradient_l2": 19.157251644134522,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6808423913043479,
                        "train_loss": 3.2784637422397216,
                        "val_acc": 0.6780172413793104,
                        "val_ce_original": 0.8267285019159317,
                        "val_ce_sample_weighted": 0.8396129627679956
                      },
                      "81-90": {
                        "gradient_l2": 18.236621952056886,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7459239130434783,
                        "train_loss": 2.704391913167362,
                        "val_acc": 0.7174568965517241,
                        "val_ce_original": 0.7499536814292271,
                        "val_ce_sample_weighted": 0.7655084083820212
                      },
                      "91-100": {
                        "gradient_l2": 19.951832389831544,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7501630434782609,
                        "train_loss": 2.6675136858019335,
                        "val_acc": 0.7151939655172415,
                        "val_ce_original": 0.7471589534481367,
                        "val_ce_sample_weighted": 0.7630464345730584
                      }
                    },
                    "selected": {
                      "gradient_l2": 21.853544235229492,
                      "learning_rate": 0.001,
                      "train_acc": 0.747554347826087,
                      "train_loss": 2.7361905328158675,
                      "val_acc": 0.7338362068965517,
                      "val_ce_original": 0.739339417219162,
                      "val_ce_sample_weighted": 0.7536026866271578
                    },
                    "selected_epoch": 81,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed9-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.92568941116333,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5331521739130436,
                        "train_loss": 4.359309043144358,
                        "val_acc": 0.5709051724137931,
                        "val_ce_original": 1.0602795430024465,
                        "val_ce_sample_weighted": 1.068528967068113
                      },
                      "11-20": {
                        "gradient_l2": 19.760540771484376,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6564402173913043,
                        "train_loss": 3.4717977486807725,
                        "val_acc": 0.6719827586206896,
                        "val_ce_original": 0.8479713877042135,
                        "val_ce_sample_weighted": 0.8597534598975345
                      },
                      "21-30": {
                        "gradient_l2": 18.860109901428224,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6947282608695652,
                        "train_loss": 3.1569921756612844,
                        "val_acc": 0.7005387931034482,
                        "val_ce_original": 0.783601625363032,
                        "val_ce_sample_weighted": 0.796841364071287
                      },
                      "81-90": {
                        "gradient_l2": 20.328133964538573,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7560326086956521,
                        "train_loss": 2.5836388731824944,
                        "val_acc": 0.7377155172413794,
                        "val_ce_original": 0.6924795358379682,
                        "val_ce_sample_weighted": 0.7078576639294625
                      },
                      "91-100": {
                        "gradient_l2": 20.21176242828369,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7564673913043479,
                        "train_loss": 2.543596245502603,
                        "val_acc": 0.7383620689655173,
                        "val_ce_original": 0.6938930147886275,
                        "val_ce_sample_weighted": 0.7098308935247619
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.135072708129883,
                      "learning_rate": 0.001,
                      "train_acc": 0.7595108695652174,
                      "train_loss": 2.558212707782614,
                      "val_acc": 0.7564655172413793,
                      "val_ce_original": 0.6940632621447246,
                      "val_ce_sample_weighted": 0.7085127121415632
                    },
                    "selected_epoch": 85,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed9-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 19.353457736968995,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5291304347826087,
                        "train_loss": 4.388434829794128,
                        "val_acc": 0.56875,
                        "val_ce_original": 1.0715465287367503,
                        "val_ce_sample_weighted": 1.0800449583037146
                      },
                      "11-20": {
                        "gradient_l2": 19.933198261260987,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6431521739130435,
                        "train_loss": 3.624127501454846,
                        "val_acc": 0.6491379310344828,
                        "val_ce_original": 0.8996689967314401,
                        "val_ce_sample_weighted": 0.9114415144098216
                      },
                      "21-30": {
                        "gradient_l2": 18.48862781524658,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6723369565217391,
                        "train_loss": 3.3722913655741458,
                        "val_acc": 0.6717672413793102,
                        "val_ce_original": 0.8582520588239033,
                        "val_ce_sample_weighted": 0.8718053466287152
                      },
                      "81-90": {
                        "gradient_l2": 20.082661819458007,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7328804347826087,
                        "train_loss": 2.8425571920542883,
                        "val_acc": 0.7052801724137931,
                        "val_ce_original": 0.7790666071573894,
                        "val_ce_sample_weighted": 0.7945004879400648
                      },
                      "91-100": {
                        "gradient_l2": 20.055783653259276,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7329076086956522,
                        "train_loss": 2.803294460321294,
                        "val_acc": 0.7103448275862069,
                        "val_ce_original": 0.7764724659919738,
                        "val_ce_sample_weighted": 0.7912144857233969
                      }
                    },
                    "selected": {
                      "gradient_l2": 23.662254333496094,
                      "learning_rate": 0.001,
                      "train_acc": 0.7331521739130434,
                      "train_loss": 2.7778656523803185,
                      "val_acc": 0.7262931034482759,
                      "val_ce_original": 0.7590267697970072,
                      "val_ce_sample_weighted": 0.772995846024875
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed9-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 18.850039196014404,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.52125,
                        "train_loss": 4.463732880970528,
                        "val_acc": 0.5581896551724139,
                        "val_ce_original": 1.0868710307280223,
                        "val_ce_sample_weighted": 1.0947092732478834
                      },
                      "11-20": {
                        "gradient_l2": 20.941851234436037,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.630733695652174,
                        "train_loss": 3.7253906636402525,
                        "val_acc": 0.6394396551724137,
                        "val_ce_original": 0.9140027908484141,
                        "val_ce_sample_weighted": 0.9250697248968585
                      },
                      "21-30": {
                        "gradient_l2": 20.260799217224122,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6611141304347827,
                        "train_loss": 3.4695748222285303,
                        "val_acc": 0.6599137931034482,
                        "val_ce_original": 0.8624709977706274,
                        "val_ce_sample_weighted": 0.8755781330938996
                      },
                      "81-90": {
                        "gradient_l2": 19.995847129821776,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7287228260869564,
                        "train_loss": 2.8843968331813814,
                        "val_acc": 0.7011853448275862,
                        "val_ce_original": 0.7788986041148505,
                        "val_ce_sample_weighted": 0.7956633335557477
                      },
                      "91-100": {
                        "gradient_l2": 22.773245429992677,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7321195652173913,
                        "train_loss": 2.859949597408032,
                        "val_acc": 0.6997844827586208,
                        "val_ce_original": 0.7782782925168673,
                        "val_ce_sample_weighted": 0.7945212860045763
                      }
                    },
                    "selected": {
                      "gradient_l2": 21.080846786499023,
                      "learning_rate": 0.001,
                      "train_acc": 0.7105978260869565,
                      "train_loss": 3.078933160880516,
                      "val_acc": 0.7219827586206896,
                      "val_ce_original": 0.7753308435281118,
                      "val_ce_sample_weighted": 0.7917788429506893
                    },
                    "selected_epoch": 61,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed9-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 19.49579038619995,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5170108695652174,
                        "train_loss": 4.470464263702262,
                        "val_acc": 0.5577586206896551,
                        "val_ce_original": 1.088120093345642,
                        "val_ce_sample_weighted": 1.0939091032948987
                      },
                      "11-20": {
                        "gradient_l2": 23.539542865753173,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6361141304347827,
                        "train_loss": 3.675297353596523,
                        "val_acc": 0.642456896551724,
                        "val_ce_original": 0.9070892465114595,
                        "val_ce_sample_weighted": 0.9165209801032626
                      },
                      "21-30": {
                        "gradient_l2": 19.726791763305663,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6635326086956522,
                        "train_loss": 3.413721750111416,
                        "val_acc": 0.6545258620689655,
                        "val_ce_original": 0.8598008147875469,
                        "val_ce_sample_weighted": 0.870245290419151
                      },
                      "81-90": {
                        "gradient_l2": 18.16042537689209,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7278804347826087,
                        "train_loss": 2.864900242460185,
                        "val_acc": 0.7001077586206896,
                        "val_ce_original": 0.7853344720602037,
                        "val_ce_sample_weighted": 0.7968653618261732
                      },
                      "91-100": {
                        "gradient_l2": 22.04811534881592,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7326358695652175,
                        "train_loss": 2.8191568310918482,
                        "val_acc": 0.6992456896551725,
                        "val_ce_original": 0.7799654994408289,
                        "val_ce_sample_weighted": 0.7908775403581816
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.39855194091797,
                      "learning_rate": 0.001,
                      "train_acc": 0.7366847826086956,
                      "train_loss": 2.8016125210400284,
                      "val_acc": 0.709051724137931,
                      "val_ce_original": 0.7735394795735677,
                      "val_ce_sample_weighted": 0.785679422575852
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed8-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.930779314041137,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4790489130434782,
                        "train_loss": 4.781667547801446,
                        "val_acc": 0.5484913793103449,
                        "val_ce_original": 1.1223709209760033,
                        "val_ce_sample_weighted": 1.1292564478413811
                      },
                      "11-20": {
                        "gradient_l2": 11.94320707321167,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.601304347826087,
                        "train_loss": 4.091068137925246,
                        "val_acc": 0.640625,
                        "val_ce_original": 0.93020949780941,
                        "val_ce_sample_weighted": 0.9430661354599328
                      },
                      "21-30": {
                        "gradient_l2": 15.00839204788208,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6347826086956522,
                        "train_loss": 3.82546113729477,
                        "val_acc": 0.6695043103448276,
                        "val_ce_original": 0.8658403495947521,
                        "val_ce_sample_weighted": 0.8794927346295325
                      },
                      "81-90": {
                        "gradient_l2": 14.0472843170166,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6961684782608695,
                        "train_loss": 3.318241928774735,
                        "val_acc": 0.722198275862069,
                        "val_ce_original": 0.7548581256469091,
                        "val_ce_sample_weighted": 0.7691517518512134
                      },
                      "91-100": {
                        "gradient_l2": 15.449808025360108,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6979347826086957,
                        "train_loss": 3.297634347142844,
                        "val_acc": 0.7197198275862069,
                        "val_ce_original": 0.7537849388519923,
                        "val_ce_sample_weighted": 0.7673937535491483
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.519373893737793,
                      "learning_rate": 0.001,
                      "train_acc": 0.691304347826087,
                      "train_loss": 3.315025280261862,
                      "val_acc": 0.7349137931034483,
                      "val_ce_original": 0.749429589509964,
                      "val_ce_sample_weighted": 0.7638266877881412
                    },
                    "selected_epoch": 86,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed8-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.480146741867065,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5090489130434783,
                        "train_loss": 4.621741779919328,
                        "val_acc": 0.577801724137931,
                        "val_ce_original": 1.0844201401869458,
                        "val_ce_sample_weighted": 1.0884603905266728
                      },
                      "11-20": {
                        "gradient_l2": 12.912735843658448,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6281793478260871,
                        "train_loss": 3.8992625096748617,
                        "val_acc": 0.6640086206896552,
                        "val_ce_original": 0.8913544859488806,
                        "val_ce_sample_weighted": 0.8989112724517956
                      },
                      "21-30": {
                        "gradient_l2": 14.766374683380127,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6629619565217391,
                        "train_loss": 3.627591025418249,
                        "val_acc": 0.6957974137931034,
                        "val_ce_original": 0.8252698584397633,
                        "val_ce_sample_weighted": 0.8329291752700148
                      },
                      "81-90": {
                        "gradient_l2": 14.471842861175537,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7252717391304347,
                        "train_loss": 3.1030117963922437,
                        "val_acc": 0.755926724137931,
                        "val_ce_original": 0.7066656178236007,
                        "val_ce_sample_weighted": 0.7155670258505591
                      },
                      "91-100": {
                        "gradient_l2": 17.02269811630249,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.730679347826087,
                        "train_loss": 3.0691467963415997,
                        "val_acc": 0.7535560344827587,
                        "val_ce_original": 0.7031953932841619,
                        "val_ce_sample_weighted": 0.712294321019074
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.33259391784668,
                      "learning_rate": 0.001,
                      "train_acc": 0.7285326086956522,
                      "train_loss": 3.0979235377804986,
                      "val_acc": 0.7672413793103449,
                      "val_ce_original": 0.7025357762972514,
                      "val_ce_sample_weighted": 0.7132526101737187
                    },
                    "selected_epoch": 86,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed8-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.390137958526612,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.47124999999999995,
                        "train_loss": 4.8239203654486555,
                        "val_acc": 0.5393318965517241,
                        "val_ce_original": 1.1322895431518554,
                        "val_ce_sample_weighted": 1.1391318999487776
                      },
                      "11-20": {
                        "gradient_l2": 12.839723587036133,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5822282608695653,
                        "train_loss": 4.190599149260028,
                        "val_acc": 0.6234913793103447,
                        "val_ce_original": 0.9586532962322236,
                        "val_ce_sample_weighted": 0.9714656088886588
                      },
                      "21-30": {
                        "gradient_l2": 14.184535026550293,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6184239130434782,
                        "train_loss": 3.942892062664032,
                        "val_acc": 0.6550646551724139,
                        "val_ce_original": 0.8889227966467541,
                        "val_ce_sample_weighted": 0.9030295753273471
                      },
                      "81-90": {
                        "gradient_l2": 13.459675312042236,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6842391304347827,
                        "train_loss": 3.4150345140490037,
                        "val_acc": 0.7119612068965516,
                        "val_ce_original": 0.7720764493942261,
                        "val_ce_sample_weighted": 0.7852143598013912
                      },
                      "91-100": {
                        "gradient_l2": 15.78115005493164,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6911413043478261,
                        "train_loss": 3.364457301024733,
                        "val_acc": 0.7129310344827585,
                        "val_ce_original": 0.7622403819362323,
                        "val_ce_sample_weighted": 0.7755806829394964
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.423434257507324,
                      "learning_rate": 0.001,
                      "train_acc": 0.6807065217391305,
                      "train_loss": 3.4054620348173996,
                      "val_acc": 0.7241379310344828,
                      "val_ce_original": 0.762219117085139,
                      "val_ce_sample_weighted": 0.7760541716526295
                    },
                    "selected_epoch": 86,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed8-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.537553644180297,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5011413043478261,
                        "train_loss": 4.644378118268375,
                        "val_acc": 0.5733836206896551,
                        "val_ce_original": 1.0830562289555867,
                        "val_ce_sample_weighted": 1.0889232647830043
                      },
                      "11-20": {
                        "gradient_l2": 14.220047283172608,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6167119565217392,
                        "train_loss": 3.9594675651912032,
                        "val_acc": 0.6598060344827585,
                        "val_ce_original": 0.8993073560794196,
                        "val_ce_sample_weighted": 0.910119199341741
                      },
                      "21-30": {
                        "gradient_l2": 14.007168292999268,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6484510869565218,
                        "train_loss": 3.711871972577325,
                        "val_acc": 0.685021551724138,
                        "val_ce_original": 0.8397565718491873,
                        "val_ce_sample_weighted": 0.8500718142451911
                      },
                      "81-90": {
                        "gradient_l2": 12.177524852752686,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7141576086956523,
                        "train_loss": 3.2074710089584877,
                        "val_acc": 0.7324353448275862,
                        "val_ce_original": 0.731483167608579,
                        "val_ce_sample_weighted": 0.7411982027621105
                      },
                      "91-100": {
                        "gradient_l2": 17.393554592132567,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7176086956521739,
                        "train_loss": 3.177715372628179,
                        "val_acc": 0.7326508620689655,
                        "val_ce_original": 0.7295285119613011,
                        "val_ce_sample_weighted": 0.7391575661198846
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.217032432556152,
                      "learning_rate": 0.001,
                      "train_acc": 0.7168478260869565,
                      "train_loss": 3.212025087455223,
                      "val_acc": 0.7478448275862069,
                      "val_ce_original": 0.7207835455735524,
                      "val_ce_sample_weighted": 0.7305486921606392
                    },
                    "selected_epoch": 87,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed8-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.946824073791504,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4983423913043478,
                        "train_loss": 4.620595648370939,
                        "val_acc": 0.560344827586207,
                        "val_ce_original": 1.0916992938518524,
                        "val_ce_sample_weighted": 1.0960816662887045
                      },
                      "11-20": {
                        "gradient_l2": 11.851835441589355,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6065760869565218,
                        "train_loss": 3.961101191619347,
                        "val_acc": 0.6474137931034483,
                        "val_ce_original": 0.9116538387537002,
                        "val_ce_sample_weighted": 0.9213415203423334
                      },
                      "21-30": {
                        "gradient_l2": 12.717872714996338,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6420108695652174,
                        "train_loss": 3.71397623316995,
                        "val_acc": 0.6795258620689655,
                        "val_ce_original": 0.8455995887517929,
                        "val_ce_sample_weighted": 0.8559693803047311
                      },
                      "81-90": {
                        "gradient_l2": 11.991759204864502,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7132065217391305,
                        "train_loss": 3.13973858685329,
                        "val_acc": 0.7300646551724137,
                        "val_ce_original": 0.7290270829200745,
                        "val_ce_sample_weighted": 0.7383490724810239
                      },
                      "91-100": {
                        "gradient_l2": 16.519145488739014,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7159782608695653,
                        "train_loss": 3.1148441886079725,
                        "val_acc": 0.7366379310344827,
                        "val_ce_original": 0.7231478769580523,
                        "val_ce_sample_weighted": 0.7316011347647371
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.6013822555542,
                      "learning_rate": 0.001,
                      "train_acc": 0.7127717391304348,
                      "train_loss": 3.1302365927860656,
                      "val_acc": 0.7478448275862069,
                      "val_ce_original": 0.7192486882209778,
                      "val_ce_sample_weighted": 0.7265132932827391
                    },
                    "selected_epoch": 99,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed8-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.22808904647827,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4995652173913044,
                        "train_loss": 4.638515980490323,
                        "val_acc": 0.5622844827586206,
                        "val_ce_original": 1.0898149840037026,
                        "val_ce_sample_weighted": 1.0959994106457152
                      },
                      "11-20": {
                        "gradient_l2": 12.606811618804931,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6201630434782609,
                        "train_loss": 3.909211613392008,
                        "val_acc": 0.6711206896551725,
                        "val_ce_original": 0.8787356529633203,
                        "val_ce_sample_weighted": 0.8898668928393002
                      },
                      "21-30": {
                        "gradient_l2": 16.032191944122314,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6566576086956523,
                        "train_loss": 3.6008461685016235,
                        "val_acc": 0.7061422413793104,
                        "val_ce_original": 0.7926682462294897,
                        "val_ce_sample_weighted": 0.8040513630571038
                      },
                      "81-90": {
                        "gradient_l2": 13.817532634735107,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7248641304347825,
                        "train_loss": 3.056050241404566,
                        "val_acc": 0.7619612068965516,
                        "val_ce_original": 0.6705328220129012,
                        "val_ce_sample_weighted": 0.6810579745933928
                      },
                      "91-100": {
                        "gradient_l2": 19.96296501159668,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7273097826086957,
                        "train_loss": 3.027213127448641,
                        "val_acc": 0.7602370689655171,
                        "val_ce_original": 0.6657662322123846,
                        "val_ce_sample_weighted": 0.6760728956296527
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.659070014953613,
                      "learning_rate": 0.001,
                      "train_acc": 0.71875,
                      "train_loss": 3.062896264010462,
                      "val_acc": 0.7801724137931034,
                      "val_ce_original": 0.66430311302344,
                      "val_ce_sample_weighted": 0.676882220753308
                    },
                    "selected_epoch": 89,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed8-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.73594264984131,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.48312499999999997,
                        "train_loss": 4.685124082811948,
                        "val_acc": 0.5389008620689656,
                        "val_ce_original": 1.1187890748182931,
                        "val_ce_sample_weighted": 1.123830588110562
                      },
                      "11-20": {
                        "gradient_l2": 11.618896102905273,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.597608695652174,
                        "train_loss": 4.0641765590371755,
                        "val_acc": 0.6251077586206897,
                        "val_ce_original": 0.9548931185404459,
                        "val_ce_sample_weighted": 0.9662407066287665
                      },
                      "21-30": {
                        "gradient_l2": 12.156855392456055,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.632445652173913,
                        "train_loss": 3.8209118358020127,
                        "val_acc": 0.6561422413793103,
                        "val_ce_original": 0.8899870427449544,
                        "val_ce_sample_weighted": 0.9016819072180782
                      },
                      "81-90": {
                        "gradient_l2": 12.715198230743407,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6948913043478261,
                        "train_loss": 3.2947735909757947,
                        "val_acc": 0.721228448275862,
                        "val_ce_original": 0.7711949097116788,
                        "val_ce_sample_weighted": 0.7812448698898841
                      },
                      "91-100": {
                        "gradient_l2": 15.64662036895752,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.703125,
                        "train_loss": 3.243498912350885,
                        "val_acc": 0.725323275862069,
                        "val_ce_original": 0.7670605659484864,
                        "val_ce_sample_weighted": 0.7766214733493738
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.30542278289795,
                      "learning_rate": 0.001,
                      "train_acc": 0.6980978260869565,
                      "train_loss": 3.235342292950071,
                      "val_acc": 0.7381465517241379,
                      "val_ce_original": 0.7572744309902191,
                      "val_ce_sample_weighted": 0.7666622821626992
                    },
                    "selected_epoch": 94,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed8-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.747810173034669,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.47114130434782603,
                        "train_loss": 4.801610457897186,
                        "val_acc": 0.5317887931034482,
                        "val_ce_original": 1.1516456445058185,
                        "val_ce_sample_weighted": 1.1563777898919994
                      },
                      "11-20": {
                        "gradient_l2": 12.300880336761475,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5885054347826087,
                        "train_loss": 4.166686533237326,
                        "val_acc": 0.6211206896551724,
                        "val_ce_original": 0.9882157417138415,
                        "val_ce_sample_weighted": 0.9985438005677585
                      },
                      "21-30": {
                        "gradient_l2": 13.282001495361328,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6275271739130435,
                        "train_loss": 3.8933580497215536,
                        "val_acc": 0.6545258620689655,
                        "val_ce_original": 0.9137174322207768,
                        "val_ce_sample_weighted": 0.9265198535960296
                      },
                      "81-90": {
                        "gradient_l2": 13.42151107788086,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6938858695652174,
                        "train_loss": 3.369510319315154,
                        "val_acc": 0.7116379310344827,
                        "val_ce_original": 0.7887043553590776,
                        "val_ce_sample_weighted": 0.7994014601255286
                      },
                      "91-100": {
                        "gradient_l2": 15.610607051849366,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6981793478260869,
                        "train_loss": 3.323988928466007,
                        "val_acc": 0.7157327586206897,
                        "val_ce_original": 0.783425938685735,
                        "val_ce_sample_weighted": 0.7944946965266919
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.46864891052246,
                      "learning_rate": 0.001,
                      "train_acc": 0.6991847826086957,
                      "train_loss": 3.337868304088198,
                      "val_acc": 0.7273706896551724,
                      "val_ce_original": 0.7777183373769124,
                      "val_ce_sample_weighted": 0.7880218029022217
                    },
                    "selected_epoch": 87,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed8-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.29827675819397,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4810326086956522,
                        "train_loss": 4.7504417472872245,
                        "val_acc": 0.5491379310344827,
                        "val_ce_original": 1.1142866460482277,
                        "val_ce_sample_weighted": 1.1205759095734562
                      },
                      "11-20": {
                        "gradient_l2": 14.433280277252198,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5934782608695652,
                        "train_loss": 4.120275598147819,
                        "val_acc": 0.6252155172413794,
                        "val_ce_original": 0.9541294219096501,
                        "val_ce_sample_weighted": 0.9629734610689098
                      },
                      "21-30": {
                        "gradient_l2": 14.802916717529296,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6250271739130435,
                        "train_loss": 3.868938385207077,
                        "val_acc": 0.659051724137931,
                        "val_ce_original": 0.8826724328597386,
                        "val_ce_sample_weighted": 0.8931303760101054
                      },
                      "81-90": {
                        "gradient_l2": 14.897883129119872,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6908967391304348,
                        "train_loss": 3.332666842279763,
                        "val_acc": 0.7160560344827586,
                        "val_ce_original": 0.7754847975571951,
                        "val_ce_sample_weighted": 0.7858919200198404
                      },
                      "91-100": {
                        "gradient_l2": 13.48970012664795,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6973641304347826,
                        "train_loss": 3.293775063136528,
                        "val_acc": 0.7193965517241379,
                        "val_ce_original": 0.7713669806718826,
                        "val_ce_sample_weighted": 0.782395234601251
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.784280776977539,
                      "learning_rate": 0.001,
                      "train_acc": 0.6885869565217392,
                      "train_loss": 3.3490170857001997,
                      "val_acc": 0.7370689655172413,
                      "val_ce_original": 0.7773036777973175,
                      "val_ce_sample_weighted": 0.7893524570711727
                    },
                    "selected_epoch": 78,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed9-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.794470596313477,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.48442934782608693,
                        "train_loss": 4.765070198733231,
                        "val_acc": 0.5349137931034482,
                        "val_ce_original": 1.122729912996292,
                        "val_ce_sample_weighted": 1.131509337754085
                      },
                      "11-20": {
                        "gradient_l2": 12.835605049133301,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5955978260869565,
                        "train_loss": 4.1111572742462155,
                        "val_acc": 0.6275862068965516,
                        "val_ce_original": 0.940972744822502,
                        "val_ce_sample_weighted": 0.955285733424384
                      },
                      "21-30": {
                        "gradient_l2": 12.657347679138184,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6349728260869565,
                        "train_loss": 3.815455001387103,
                        "val_acc": 0.656573275862069,
                        "val_ce_original": 0.8735131708780924,
                        "val_ce_sample_weighted": 0.8889819710419096
                      },
                      "81-90": {
                        "gradient_l2": 13.482818031311036,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.697445652173913,
                        "train_loss": 3.316249574463943,
                        "val_acc": 0.7082974137931035,
                        "val_ce_original": 0.7715075687567393,
                        "val_ce_sample_weighted": 0.7866842521675702
                      },
                      "91-100": {
                        "gradient_l2": 14.872426414489746,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6989130434782609,
                        "train_loss": 3.30321131862443,
                        "val_acc": 0.7011853448275862,
                        "val_ce_original": 0.775048331618309,
                        "val_ce_sample_weighted": 0.7905677052407429
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.118518829345703,
                      "learning_rate": 0.001,
                      "train_acc": 0.6972826086956522,
                      "train_loss": 3.308105777049887,
                      "val_acc": 0.7241379310344828,
                      "val_ce_original": 0.7703173299630482,
                      "val_ce_sample_weighted": 0.7835907761392922
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed9-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.903837108612061,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5038315217391304,
                        "train_loss": 4.636394292732765,
                        "val_acc": 0.5508620689655173,
                        "val_ce_original": 1.0926618707180025,
                        "val_ce_sample_weighted": 1.0999598318132862
                      },
                      "11-20": {
                        "gradient_l2": 12.100828742980957,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6181793478260869,
                        "train_loss": 3.9257879976568546,
                        "val_acc": 0.6589439655172413,
                        "val_ce_original": 0.8968501927455266,
                        "val_ce_sample_weighted": 0.9079357666188272
                      },
                      "21-30": {
                        "gradient_l2": 13.340542984008788,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6569836956521738,
                        "train_loss": 3.6364279899103886,
                        "val_acc": 0.6961206896551724,
                        "val_ce_original": 0.8228802281618119,
                        "val_ce_sample_weighted": 0.8342753446307676
                      },
                      "81-90": {
                        "gradient_l2": 14.440014266967774,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7249184782608695,
                        "train_loss": 3.0848112254307187,
                        "val_acc": 0.7440732758620691,
                        "val_ce_original": 0.7095616439978281,
                        "val_ce_sample_weighted": 0.7224727326426013
                      },
                      "91-100": {
                        "gradient_l2": 16.590079021453857,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.729483695652174,
                        "train_loss": 3.0682368521032664,
                        "val_acc": 0.747198275862069,
                        "val_ce_original": 0.7004737097024918,
                        "val_ce_sample_weighted": 0.7137726318219613
                      }
                    },
                    "selected": {
                      "gradient_l2": 22.46950340270996,
                      "learning_rate": 0.001,
                      "train_acc": 0.7271739130434782,
                      "train_loss": 3.116233833904924,
                      "val_acc": 0.7553879310344828,
                      "val_ce_original": 0.7043789088726043,
                      "val_ce_sample_weighted": 0.7183597961376453
                    },
                    "selected_epoch": 96,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed9-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.622941970825195,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4652717391304348,
                        "train_loss": 4.833072392693881,
                        "val_acc": 0.5103448275862069,
                        "val_ce_original": 1.1577223320802053,
                        "val_ce_sample_weighted": 1.1652259795830164
                      },
                      "11-20": {
                        "gradient_l2": 11.941553020477295,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.575163043478261,
                        "train_loss": 4.202052259034124,
                        "val_acc": 0.6157327586206897,
                        "val_ce_original": 0.9789072652657828,
                        "val_ce_sample_weighted": 0.9919185239693213
                      },
                      "21-30": {
                        "gradient_l2": 12.997924041748046,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.615570652173913,
                        "train_loss": 3.931602959386234,
                        "val_acc": 0.6436422413793104,
                        "val_ce_original": 0.9105395551522573,
                        "val_ce_sample_weighted": 0.9252671104052972
                      },
                      "81-90": {
                        "gradient_l2": 12.849937915802002,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6801086956521739,
                        "train_loss": 3.4117129202546743,
                        "val_acc": 0.6885775862068966,
                        "val_ce_original": 0.800725964307785,
                        "val_ce_sample_weighted": 0.8176968612547577
                      },
                      "91-100": {
                        "gradient_l2": 16.216664695739745,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6852445652173913,
                        "train_loss": 3.395854874314933,
                        "val_acc": 0.6858836206896551,
                        "val_ce_original": 0.7990135629971823,
                        "val_ce_sample_weighted": 0.8157444722693542
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.926724433898926,
                      "learning_rate": 0.001,
                      "train_acc": 0.6845108695652173,
                      "train_loss": 3.387017324053008,
                      "val_acc": 0.7047413793103449,
                      "val_ce_original": 0.7917881111303965,
                      "val_ce_sample_weighted": 0.8096286027595915
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed9-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.794429349899293,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4908152173913044,
                        "train_loss": 4.680171629067125,
                        "val_acc": 0.5403017241379311,
                        "val_ce_original": 1.107197015285492,
                        "val_ce_sample_weighted": 1.1151051985806433
                      },
                      "11-20": {
                        "gradient_l2": 12.811169338226318,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6148913043478261,
                        "train_loss": 3.946562311567109,
                        "val_acc": 0.644396551724138,
                        "val_ce_original": 0.9118643355369567,
                        "val_ce_sample_weighted": 0.9240757494137204
                      },
                      "21-30": {
                        "gradient_l2": 12.505388164520264,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6495108695652174,
                        "train_loss": 3.6670680514697374,
                        "val_acc": 0.6748922413793103,
                        "val_ce_original": 0.8474391434590022,
                        "val_ce_sample_weighted": 0.8604197083876052
                      },
                      "81-90": {
                        "gradient_l2": 14.387476921081543,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7135869565217391,
                        "train_loss": 3.178698825836182,
                        "val_acc": 0.7210129310344827,
                        "val_ce_original": 0.7455567326148352,
                        "val_ce_sample_weighted": 0.7578487575054169
                      },
                      "91-100": {
                        "gradient_l2": 17.177637100219727,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7162771739130435,
                        "train_loss": 3.1468996874217323,
                        "val_acc": 0.7234913793103448,
                        "val_ce_original": 0.7435029141108196,
                        "val_ce_sample_weighted": 0.7559418182948542
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.94775104522705,
                      "learning_rate": 0.001,
                      "train_acc": 0.7065217391304348,
                      "train_loss": 3.1471747488811097,
                      "val_acc": 0.7392241379310345,
                      "val_ce_original": 0.7406222085158031,
                      "val_ce_sample_weighted": 0.7520399350544502
                    },
                    "selected_epoch": 97,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed9-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.452078723907471,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4929076086956522,
                        "train_loss": 4.666674930062787,
                        "val_acc": 0.5369612068965518,
                        "val_ce_original": 1.1094278339544934,
                        "val_ce_sample_weighted": 1.115440261363983
                      },
                      "11-20": {
                        "gradient_l2": 11.873956775665283,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6093478260869566,
                        "train_loss": 3.9450689718641088,
                        "val_acc": 0.6386853448275861,
                        "val_ce_original": 0.9193203580379488,
                        "val_ce_sample_weighted": 0.9292662112877286
                      },
                      "21-30": {
                        "gradient_l2": 12.93679895401001,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6423097826086956,
                        "train_loss": 3.6749386470893333,
                        "val_acc": 0.6701508620689656,
                        "val_ce_original": 0.8481726074218751,
                        "val_ce_sample_weighted": 0.8597947114500506
                      },
                      "81-90": {
                        "gradient_l2": 12.654305934906006,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7130434782608696,
                        "train_loss": 3.149947704940007,
                        "val_acc": 0.7219827586206897,
                        "val_ce_original": 0.7358103088537853,
                        "val_ce_sample_weighted": 0.7481900220287258
                      },
                      "91-100": {
                        "gradient_l2": 17.145337867736817,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7153260869565218,
                        "train_loss": 3.1081294442045277,
                        "val_acc": 0.7275862068965517,
                        "val_ce_original": 0.7284059655666352,
                        "val_ce_sample_weighted": 0.7402637522796105
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.134288787841797,
                      "learning_rate": 0.001,
                      "train_acc": 0.721195652173913,
                      "train_loss": 3.12208525065718,
                      "val_acc": 0.7435344827586207,
                      "val_ce_original": 0.718677673737208,
                      "val_ce_sample_weighted": 0.731360556750462
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed9-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.779706764221192,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.49624999999999997,
                        "train_loss": 4.672748483460525,
                        "val_acc": 0.5422413793103448,
                        "val_ce_original": 1.107456310590108,
                        "val_ce_sample_weighted": 1.116438532286677
                      },
                      "11-20": {
                        "gradient_l2": 15.06733684539795,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6209782608695653,
                        "train_loss": 3.8994885613178383,
                        "val_acc": 0.6650862068965517,
                        "val_ce_original": 0.8895192035039265,
                        "val_ce_sample_weighted": 0.9022868888131503
                      },
                      "21-30": {
                        "gradient_l2": 14.353590488433838,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6531793478260869,
                        "train_loss": 3.6048910350635133,
                        "val_acc": 0.6938577586206897,
                        "val_ce_original": 0.8122511565685272,
                        "val_ce_sample_weighted": 0.8262426542824712
                      },
                      "81-90": {
                        "gradient_l2": 16.593087577819823,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7244836956521739,
                        "train_loss": 3.056409513128215,
                        "val_acc": 0.7452586206896552,
                        "val_ce_original": 0.6936173469821612,
                        "val_ce_sample_weighted": 0.7068324577705614
                      },
                      "91-100": {
                        "gradient_l2": 17.272401428222658,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7292934782608695,
                        "train_loss": 3.0264385124732707,
                        "val_acc": 0.7496767241379311,
                        "val_ce_original": 0.6847565343976021,
                        "val_ce_sample_weighted": 0.6984551575163315
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.21791648864746,
                      "learning_rate": 0.001,
                      "train_acc": 0.7347826086956522,
                      "train_loss": 3.0408097998849275,
                      "val_acc": 0.7629310344827587,
                      "val_ce_original": 0.6702055553595225,
                      "val_ce_sample_weighted": 0.683137933755743
                    },
                    "selected_epoch": 100,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed9-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.676756858825684,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.48557065217391304,
                        "train_loss": 4.6927497802109555,
                        "val_acc": 0.5326508620689655,
                        "val_ce_original": 1.118283765713374,
                        "val_ce_sample_weighted": 1.125915479454501
                      },
                      "11-20": {
                        "gradient_l2": 12.077294635772706,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5952989130434783,
                        "train_loss": 4.025265105428367,
                        "val_acc": 0.6229525862068966,
                        "val_ce_original": 0.9460486487547557,
                        "val_ce_sample_weighted": 0.9583690489160602
                      },
                      "21-30": {
                        "gradient_l2": 12.58017578125,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6279076086956523,
                        "train_loss": 3.7752073810018345,
                        "val_acc": 0.6605603448275861,
                        "val_ce_original": 0.8775945214430492,
                        "val_ce_sample_weighted": 0.8912325875512485
                      },
                      "81-90": {
                        "gradient_l2": 14.683825588226318,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6952445652173913,
                        "train_loss": 3.2743523975898476,
                        "val_acc": 0.712823275862069,
                        "val_ce_original": 0.7651979265610377,
                        "val_ce_sample_weighted": 0.7801316685717681
                      },
                      "91-100": {
                        "gradient_l2": 15.716620826721192,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6980434782608695,
                        "train_loss": 3.251875483167582,
                        "val_acc": 0.7145474137931035,
                        "val_ce_original": 0.7621818751096725,
                        "val_ce_sample_weighted": 0.7764848478909196
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.204654693603516,
                      "learning_rate": 0.001,
                      "train_acc": 0.7013586956521739,
                      "train_loss": 3.271528881171654,
                      "val_acc": 0.728448275862069,
                      "val_ce_original": 0.7509799043337504,
                      "val_ce_sample_weighted": 0.7651704179829565
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed9-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.489014816284179,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.45665760869565214,
                        "train_loss": 4.860203293685255,
                        "val_acc": 0.5120689655172413,
                        "val_ce_original": 1.1587324110666912,
                        "val_ce_sample_weighted": 1.1650508520932035
                      },
                      "11-20": {
                        "gradient_l2": 12.280917167663574,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5700271739130436,
                        "train_loss": 4.244282369778075,
                        "val_acc": 0.6078663793103448,
                        "val_ce_original": 0.9841165765126547,
                        "val_ce_sample_weighted": 0.9947470432725446
                      },
                      "21-30": {
                        "gradient_l2": 13.765532302856446,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6111141304347827,
                        "train_loss": 3.9543697406505713,
                        "val_acc": 0.647521551724138,
                        "val_ce_original": 0.9046807378530503,
                        "val_ce_sample_weighted": 0.9169506222009659
                      },
                      "81-90": {
                        "gradient_l2": 15.637348651885986,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6962771739130436,
                        "train_loss": 3.3846141256135085,
                        "val_acc": 0.7039870689655172,
                        "val_ce_original": 0.7828606551885604,
                        "val_ce_sample_weighted": 0.7967238945179972
                      },
                      "91-100": {
                        "gradient_l2": 18.091099643707274,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6960597826086957,
                        "train_loss": 3.3426034861597516,
                        "val_acc": 0.7049568965517242,
                        "val_ce_original": 0.7752381116151809,
                        "val_ce_sample_weighted": 0.7894981739849879
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.011735916137695,
                      "learning_rate": 0.001,
                      "train_acc": 0.6980978260869565,
                      "train_loss": 3.3168399333953857,
                      "val_acc": 0.7176724137931034,
                      "val_ce_original": 0.763243720928828,
                      "val_ce_sample_weighted": 0.7762884086576002
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-BNCI2014001-seed9-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.14602279663086,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4779619565217391,
                        "train_loss": 4.76289787703547,
                        "val_acc": 0.528448275862069,
                        "val_ce_original": 1.1304551537831624,
                        "val_ce_sample_weighted": 1.1378062496925223
                      },
                      "11-20": {
                        "gradient_l2": 12.862154579162597,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5897010869565218,
                        "train_loss": 4.137671515448341,
                        "val_acc": 0.6225215517241379,
                        "val_ce_original": 0.9580933765570323,
                        "val_ce_sample_weighted": 0.969640552175456
                      },
                      "21-30": {
                        "gradient_l2": 13.430227470397949,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.614375,
                        "train_loss": 3.8955697939313696,
                        "val_acc": 0.6445043103448276,
                        "val_ce_original": 0.9041447347402572,
                        "val_ce_sample_weighted": 0.9165608618793817
                      },
                      "81-90": {
                        "gradient_l2": 14.78819522857666,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6910597826086956,
                        "train_loss": 3.3383565224450207,
                        "val_acc": 0.690301724137931,
                        "val_ce_original": 0.7873883759975433,
                        "val_ce_sample_weighted": 0.7993347851366832
                      },
                      "91-100": {
                        "gradient_l2": 18.409715270996095,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.691304347826087,
                        "train_loss": 3.3124719245680447,
                        "val_acc": 0.6951508620689656,
                        "val_ce_original": 0.7825524274508158,
                        "val_ce_sample_weighted": 0.7938820410391381
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.173421859741211,
                      "learning_rate": 0.001,
                      "train_acc": 0.6845108695652173,
                      "train_loss": 3.3305442826501253,
                      "val_acc": 0.7047413793103449,
                      "val_ce_original": 0.7702425062656403,
                      "val_ce_sample_weighted": 0.7813441332044273
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed8-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 13.719888925552368,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5067119565217392,
                        "train_loss": 4.7256438596495265,
                        "val_acc": 0.5564655172413794,
                        "val_ce_original": 1.1018239355087283,
                        "val_ce_sample_weighted": 1.1069440921832776
                      },
                      "11-20": {
                        "gradient_l2": 16.509153842926025,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.624891304347826,
                        "train_loss": 3.9908988623783506,
                        "val_acc": 0.6517241379310346,
                        "val_ce_original": 0.9089677888154982,
                        "val_ce_sample_weighted": 0.9194169535719116
                      },
                      "21-30": {
                        "gradient_l2": 17.295247650146486,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6609510869565216,
                        "train_loss": 3.700117824406459,
                        "val_acc": 0.6852370689655173,
                        "val_ce_original": 0.8406939486662548,
                        "val_ce_sample_weighted": 0.8522734704716453
                      },
                      "81-90": {
                        "gradient_l2": 16.90320415496826,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7187228260869565,
                        "train_loss": 3.1952984501575603,
                        "val_acc": 0.7302801724137932,
                        "val_ce_original": 0.7482332173983256,
                        "val_ce_sample_weighted": 0.76129331927875
                      },
                      "91-100": {
                        "gradient_l2": 16.641479396820067,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7241847826086957,
                        "train_loss": 3.151970266473705,
                        "val_acc": 0.7311422413793103,
                        "val_ce_original": 0.7443670663237572,
                        "val_ce_sample_weighted": 0.7576559561079945
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.64951229095459,
                      "learning_rate": 0.001,
                      "train_acc": 0.7383152173913043,
                      "train_loss": 3.106241217974959,
                      "val_acc": 0.7435344827586207,
                      "val_ce_original": 0.7260561098655065,
                      "val_ce_sample_weighted": 0.7393266969713671
                    },
                    "selected_epoch": 91,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed8-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 12.790930366516113,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5318478260869565,
                        "train_loss": 4.582864320689235,
                        "val_acc": 0.5771551724137931,
                        "val_ce_original": 1.0684647103150686,
                        "val_ce_sample_weighted": 1.0712264940656466
                      },
                      "11-20": {
                        "gradient_l2": 14.486792373657227,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6569021739130434,
                        "train_loss": 3.7686372761068676,
                        "val_acc": 0.6735991379310343,
                        "val_ce_original": 0.8697810085614522,
                        "val_ce_sample_weighted": 0.876711099928823
                      },
                      "21-30": {
                        "gradient_l2": 16.745285987854004,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.68375,
                        "train_loss": 3.4947725941394934,
                        "val_acc": 0.6993534482758621,
                        "val_ce_original": 0.8116349895795185,
                        "val_ce_sample_weighted": 0.8178027864160209
                      },
                      "81-90": {
                        "gradient_l2": 14.677963924407958,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7459239130434783,
                        "train_loss": 2.97577946268279,
                        "val_acc": 0.7563577586206897,
                        "val_ce_original": 0.705807326634725,
                        "val_ce_sample_weighted": 0.7134436039061381
                      },
                      "91-100": {
                        "gradient_l2": 18.28574409484863,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7528260869565218,
                        "train_loss": 2.940551953685695,
                        "val_acc": 0.7564655172413792,
                        "val_ce_original": 0.6987204897403716,
                        "val_ce_sample_weighted": 0.706072007684872
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.874547958374023,
                      "learning_rate": 0.001,
                      "train_acc": 0.7529891304347827,
                      "train_loss": 2.9574068455860534,
                      "val_acc": 0.7683189655172413,
                      "val_ce_original": 0.6990058859189351,
                      "val_ce_sample_weighted": 0.7073961773823048
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed8-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 12.424999141693116,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4970108695652174,
                        "train_loss": 4.768838528929085,
                        "val_acc": 0.5433189655172415,
                        "val_ce_original": 1.117346682548523,
                        "val_ce_sample_weighted": 1.121483486274193
                      },
                      "11-20": {
                        "gradient_l2": 14.468376445770264,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6103260869565217,
                        "train_loss": 4.070680602665605,
                        "val_acc": 0.630603448275862,
                        "val_ce_original": 0.9356099820137025,
                        "val_ce_sample_weighted": 0.9450890362262726
                      },
                      "21-30": {
                        "gradient_l2": 15.48746452331543,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6424728260869565,
                        "train_loss": 3.799699350883221,
                        "val_acc": 0.6628232758620689,
                        "val_ce_original": 0.8724325688680012,
                        "val_ce_sample_weighted": 0.8828612664650226
                      },
                      "81-90": {
                        "gradient_l2": 14.67532720565796,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7029891304347826,
                        "train_loss": 3.3123800359923266,
                        "val_acc": 0.7206896551724138,
                        "val_ce_original": 0.7675306175152461,
                        "val_ce_sample_weighted": 0.7780639311362958
                      },
                      "91-100": {
                        "gradient_l2": 18.25666399002075,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7107608695652173,
                        "train_loss": 3.266431096504475,
                        "val_acc": 0.7140086206896552,
                        "val_ce_original": 0.7673683049281438,
                        "val_ce_sample_weighted": 0.7784556855415475
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.693625450134277,
                      "learning_rate": 0.001,
                      "train_acc": 0.6967391304347826,
                      "train_loss": 3.3162408080594292,
                      "val_acc": 0.7316810344827587,
                      "val_ce_original": 0.7525166412194569,
                      "val_ce_sample_weighted": 0.7629978235425621
                    },
                    "selected_epoch": 85,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed8-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 13.76649193763733,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5324728260869566,
                        "train_loss": 4.572937470468981,
                        "val_acc": 0.5813577586206897,
                        "val_ce_original": 1.0643697474400202,
                        "val_ce_sample_weighted": 1.0673495282386911
                      },
                      "11-20": {
                        "gradient_l2": 15.41611967086792,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6458423913043478,
                        "train_loss": 3.8234776739416447,
                        "val_acc": 0.6663793103448276,
                        "val_ce_original": 0.87968080163002,
                        "val_ce_sample_weighted": 0.886570385201224
                      },
                      "21-30": {
                        "gradient_l2": 17.05782070159912,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6727989130434783,
                        "train_loss": 3.5753019682292284,
                        "val_acc": 0.6913793103448276,
                        "val_ce_original": 0.8303691625595093,
                        "val_ce_sample_weighted": 0.8357811342025625
                      },
                      "81-90": {
                        "gradient_l2": 14.132222652435303,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7309239130434781,
                        "train_loss": 3.0806587515206174,
                        "val_acc": 0.7399784482758621,
                        "val_ce_original": 0.7335304868221283,
                        "val_ce_sample_weighted": 0.7413827758410882
                      },
                      "91-100": {
                        "gradient_l2": 17.545511531829835,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7363858695652173,
                        "train_loss": 3.0568160348925097,
                        "val_acc": 0.7376077586206896,
                        "val_ce_original": 0.7310024617115656,
                        "val_ce_sample_weighted": 0.7382966060062934
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.592092514038086,
                      "learning_rate": 0.001,
                      "train_acc": 0.7377717391304348,
                      "train_loss": 3.0657026274450896,
                      "val_acc": 0.75,
                      "val_ce_original": 0.7337524990240732,
                      "val_ce_sample_weighted": 0.7385423286207791
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed8-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.369185161590575,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5196195652173914,
                        "train_loss": 4.59882572642688,
                        "val_acc": 0.569719827586207,
                        "val_ce_original": 1.080551079114278,
                        "val_ce_sample_weighted": 1.0835585008407462
                      },
                      "11-20": {
                        "gradient_l2": 13.102138805389405,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6399184782608696,
                        "train_loss": 3.8485831162025184,
                        "val_acc": 0.6626077586206895,
                        "val_ce_original": 0.8992408011356989,
                        "val_ce_sample_weighted": 0.9047655868119205
                      },
                      "21-30": {
                        "gradient_l2": 15.986836147308349,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6708695652173913,
                        "train_loss": 3.5753529758288947,
                        "val_acc": 0.6894396551724139,
                        "val_ce_original": 0.8334561842679976,
                        "val_ce_sample_weighted": 0.840688321302677
                      },
                      "81-90": {
                        "gradient_l2": 13.777512359619141,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7316576086956521,
                        "train_loss": 3.062808917719742,
                        "val_acc": 0.7418103448275862,
                        "val_ce_original": 0.7183724124232927,
                        "val_ce_sample_weighted": 0.7261798220461813
                      },
                      "91-100": {
                        "gradient_l2": 17.53635663986206,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.739891304347826,
                        "train_loss": 3.0150495177712937,
                        "val_acc": 0.7411637931034483,
                        "val_ce_original": 0.7188598585128785,
                        "val_ce_sample_weighted": 0.7260247651872964
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.40048885345459,
                      "learning_rate": 0.001,
                      "train_acc": 0.7372282608695652,
                      "train_loss": 3.0537118254036737,
                      "val_acc": 0.7586206896551724,
                      "val_ce_original": 0.7183713535467784,
                      "val_ce_sample_weighted": 0.7253152460887514
                    },
                    "selected_epoch": 88,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed8-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.843155860900879,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5260597826086956,
                        "train_loss": 4.572914105859296,
                        "val_acc": 0.5782327586206896,
                        "val_ce_original": 1.0674363631010055,
                        "val_ce_sample_weighted": 1.0723147388162284
                      },
                      "11-20": {
                        "gradient_l2": 14.472960662841796,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6488858695652173,
                        "train_loss": 3.784515554740511,
                        "val_acc": 0.6744612068965516,
                        "val_ce_original": 0.8601295914252599,
                        "val_ce_sample_weighted": 0.8675802232890295
                      },
                      "21-30": {
                        "gradient_l2": 19.098553943634034,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6799456521739131,
                        "train_loss": 3.521181132053507,
                        "val_acc": 0.7090517241379309,
                        "val_ce_original": 0.7853711529572804,
                        "val_ce_sample_weighted": 0.7929559360290396
                      },
                      "81-90": {
                        "gradient_l2": 15.974884510040283,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.742663043478261,
                        "train_loss": 2.977333941952935,
                        "val_acc": 0.752478448275862,
                        "val_ce_original": 0.661047799885273,
                        "val_ce_sample_weighted": 0.6707630085534062
                      },
                      "91-100": {
                        "gradient_l2": 19.607966232299805,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7480163043478261,
                        "train_loss": 2.9358623486140676,
                        "val_acc": 0.7551724137931034,
                        "val_ce_original": 0.6591337974866232,
                        "val_ce_sample_weighted": 0.6663026843605371
                      }
                    },
                    "selected": {
                      "gradient_l2": 42.34010696411133,
                      "learning_rate": 0.001,
                      "train_acc": 0.7451086956521739,
                      "train_loss": 2.9407164516120123,
                      "val_acc": 0.7758620689655172,
                      "val_ce_original": 0.6510492404301961,
                      "val_ce_sample_weighted": 0.6589243874467653
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed8-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.377941465377807,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5159782608695653,
                        "train_loss": 4.638198369124841,
                        "val_acc": 0.5592672413793103,
                        "val_ce_original": 1.1004685819149018,
                        "val_ce_sample_weighted": 1.104209062970918
                      },
                      "11-20": {
                        "gradient_l2": 14.036677646636964,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6313043478260869,
                        "train_loss": 3.9295343612802442,
                        "val_acc": 0.6443965517241379,
                        "val_ce_original": 0.9202719978491466,
                        "val_ce_sample_weighted": 0.9281869232654572
                      },
                      "21-30": {
                        "gradient_l2": 15.547661113739014,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6572282608695652,
                        "train_loss": 3.674470912588054,
                        "val_acc": 0.6738146551724137,
                        "val_ce_original": 0.8669243840376536,
                        "val_ce_sample_weighted": 0.8738844602272428
                      },
                      "81-90": {
                        "gradient_l2": 14.072969150543212,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.720108695652174,
                        "train_loss": 3.165454011127866,
                        "val_acc": 0.7271551724137932,
                        "val_ce_original": 0.7622973239421844,
                        "val_ce_sample_weighted": 0.770680030255482
                      },
                      "91-100": {
                        "gradient_l2": 17.737890911102294,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7236684782608696,
                        "train_loss": 3.1210525849769857,
                        "val_acc": 0.7285560344827585,
                        "val_ce_original": 0.7617578947544098,
                        "val_ce_sample_weighted": 0.7685672864831726
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.25209617614746,
                      "learning_rate": 0.001,
                      "train_acc": 0.7271739130434782,
                      "train_loss": 3.1372846077228416,
                      "val_acc": 0.740301724137931,
                      "val_ce_original": 0.760431565841039,
                      "val_ce_sample_weighted": 0.7646750622782214
                    },
                    "selected_epoch": 94,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed8-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 12.09916124343872,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.49932065217391297,
                        "train_loss": 4.76057950381575,
                        "val_acc": 0.5474137931034482,
                        "val_ce_original": 1.127770886818568,
                        "val_ce_sample_weighted": 1.131377239473935
                      },
                      "11-20": {
                        "gradient_l2": 14.010634231567384,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.619483695652174,
                        "train_loss": 4.054439104836562,
                        "val_acc": 0.6352370689655172,
                        "val_ce_original": 0.9551979597409567,
                        "val_ce_sample_weighted": 0.9610687705977208
                      },
                      "21-30": {
                        "gradient_l2": 16.670431709289552,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6469293478260869,
                        "train_loss": 3.77900573138533,
                        "val_acc": 0.6642241379310344,
                        "val_ce_original": 0.8883498855431874,
                        "val_ce_sample_weighted": 0.8960739180959504
                      },
                      "81-90": {
                        "gradient_l2": 15.451885890960693,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7183695652173914,
                        "train_loss": 3.226595208562654,
                        "val_acc": 0.7085129310344829,
                        "val_ce_original": 0.7833727836608887,
                        "val_ce_sample_weighted": 0.794989656990972
                      },
                      "91-100": {
                        "gradient_l2": 17.081521606445314,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7202173913043477,
                        "train_loss": 3.1897318642714927,
                        "val_acc": 0.7099137931034483,
                        "val_ce_original": 0.7785276198387147,
                        "val_ce_sample_weighted": 0.7895749420955264
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.22110652923584,
                      "learning_rate": 0.001,
                      "train_acc": 0.7315217391304348,
                      "train_loss": 3.191531140228798,
                      "val_acc": 0.7262931034482759,
                      "val_ce_original": 0.7672108908494314,
                      "val_ce_sample_weighted": 0.7780622521351124
                    },
                    "selected_epoch": 87,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed8-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 13.401605033874512,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5083423913043478,
                        "train_loss": 4.712541916452605,
                        "val_acc": 0.569719827586207,
                        "val_ce_original": 1.0872181101640066,
                        "val_ce_sample_weighted": 1.0940956617223805
                      },
                      "11-20": {
                        "gradient_l2": 16.646336174011232,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.623695652173913,
                        "train_loss": 3.994247348555203,
                        "val_acc": 0.6447198275862067,
                        "val_ce_original": 0.9156916288534799,
                        "val_ce_sample_weighted": 0.9241407067611298
                      },
                      "21-30": {
                        "gradient_l2": 17.861199569702148,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.649891304347826,
                        "train_loss": 3.754240742223016,
                        "val_acc": 0.6677801724137931,
                        "val_ce_original": 0.8622442213694255,
                        "val_ce_sample_weighted": 0.872794295179433
                      },
                      "81-90": {
                        "gradient_l2": 15.576218414306641,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7144565217391304,
                        "train_loss": 3.229839773835807,
                        "val_acc": 0.7257543103448276,
                        "val_ce_original": 0.7533861209948858,
                        "val_ce_sample_weighted": 0.7641178277032129
                      },
                      "91-100": {
                        "gradient_l2": 16.545793533325195,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7187771739130435,
                        "train_loss": 3.1807883270855606,
                        "val_acc": 0.7270474137931034,
                        "val_ce_original": 0.7447937542200088,
                        "val_ce_sample_weighted": 0.7559700757265091
                      }
                    },
                    "selected": {
                      "gradient_l2": 21.50327491760254,
                      "learning_rate": 0.001,
                      "train_acc": 0.7296195652173914,
                      "train_loss": 3.156356745752795,
                      "val_acc": 0.7370689655172413,
                      "val_ce_original": 0.7440064430236817,
                      "val_ce_sample_weighted": 0.7570540884445454
                    },
                    "selected_epoch": 87,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed9-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 12.68794674873352,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4972282608695653,
                        "train_loss": 4.773038131615211,
                        "val_acc": 0.5518318965517242,
                        "val_ce_original": 1.1054530855019886,
                        "val_ce_sample_weighted": 1.1144819533002788
                      },
                      "11-20": {
                        "gradient_l2": 15.755884552001953,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.618125,
                        "train_loss": 4.046501786133339,
                        "val_acc": 0.6405172413793104,
                        "val_ce_original": 0.9087563246488571,
                        "val_ce_sample_weighted": 0.92275086569375
                      },
                      "21-30": {
                        "gradient_l2": 13.827577114105225,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6490217391304347,
                        "train_loss": 3.7387508692412537,
                        "val_acc": 0.6704741379310344,
                        "val_ce_original": 0.8472007379929224,
                        "val_ce_sample_weighted": 0.8621770043825281
                      },
                      "81-90": {
                        "gradient_l2": 16.256958484649658,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7165489130434783,
                        "train_loss": 3.213296925199443,
                        "val_acc": 0.7079741379310345,
                        "val_ce_original": 0.7546496007839839,
                        "val_ce_sample_weighted": 0.7712212796868949
                      },
                      "91-100": {
                        "gradient_l2": 15.774881649017335,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7203260869565218,
                        "train_loss": 3.194213472152579,
                        "val_acc": 0.7110991379310345,
                        "val_ce_original": 0.7547471352418265,
                        "val_ce_sample_weighted": 0.7706736334438982
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.576396942138672,
                      "learning_rate": 0.001,
                      "train_acc": 0.7220108695652174,
                      "train_loss": 3.1931719821074913,
                      "val_acc": 0.7252155172413793,
                      "val_ce_original": 0.7403377771377564,
                      "val_ce_sample_weighted": 0.7561682442138935
                    },
                    "selected_epoch": 92,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed9-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 12.42808027267456,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5264945652173914,
                        "train_loss": 4.5891234677413415,
                        "val_acc": 0.585021551724138,
                        "val_ce_original": 1.0579152158896128,
                        "val_ce_sample_weighted": 1.064342694035892
                      },
                      "11-20": {
                        "gradient_l2": 16.230964279174806,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6472010869565217,
                        "train_loss": 3.8263421909562476,
                        "val_acc": 0.6765086206896551,
                        "val_ce_original": 0.8521858614683151,
                        "val_ce_sample_weighted": 0.8619967998101792
                      },
                      "21-30": {
                        "gradient_l2": 16.05244188308716,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6769021739130435,
                        "train_loss": 3.5460159647053686,
                        "val_acc": 0.7026939655172413,
                        "val_ce_original": 0.7942867414156595,
                        "val_ce_sample_weighted": 0.804014740524621
                      },
                      "81-90": {
                        "gradient_l2": 15.771609115600587,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7460054347826086,
                        "train_loss": 2.9908580660820006,
                        "val_acc": 0.7476293103448276,
                        "val_ce_original": 0.6981133466959,
                        "val_ce_sample_weighted": 0.7101336022903179
                      },
                      "91-100": {
                        "gradient_l2": 19.475531673431398,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7486141304347826,
                        "train_loss": 2.9519159497885874,
                        "val_acc": 0.7523706896551724,
                        "val_ce_original": 0.6886429206530253,
                        "val_ce_sample_weighted": 0.6998838859385458
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.144506454467773,
                      "learning_rate": 0.001,
                      "train_acc": 0.7385869565217391,
                      "train_loss": 3.0571225717149932,
                      "val_acc": 0.7650862068965517,
                      "val_ce_original": 0.6948558946450551,
                      "val_ce_sample_weighted": 0.7058296409146539
                    },
                    "selected_epoch": 84,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed9-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 12.242646884918212,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4889402173913043,
                        "train_loss": 4.782566021228659,
                        "val_acc": 0.5363146551724138,
                        "val_ce_original": 1.1266494135061897,
                        "val_ce_sample_weighted": 1.135167694091797
                      },
                      "11-20": {
                        "gradient_l2": 15.65920810699463,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6082336956521739,
                        "train_loss": 4.098875298171208,
                        "val_acc": 0.6320043103448276,
                        "val_ce_original": 0.941684956351916,
                        "val_ce_sample_weighted": 0.9549739000098458
                      },
                      "21-30": {
                        "gradient_l2": 15.420286560058594,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6391576086956522,
                        "train_loss": 3.8294457608255845,
                        "val_acc": 0.653125,
                        "val_ce_original": 0.8843140921990077,
                        "val_ce_sample_weighted": 0.8979032028338005
                      },
                      "81-90": {
                        "gradient_l2": 14.77088098526001,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7082880434782608,
                        "train_loss": 3.2965717870613624,
                        "val_acc": 0.6924568965517242,
                        "val_ce_original": 0.7903976207971574,
                        "val_ce_sample_weighted": 0.80647835741783
                      },
                      "91-100": {
                        "gradient_l2": 18.689366817474365,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7098369565217392,
                        "train_loss": 3.280811536312103,
                        "val_acc": 0.6927801724137931,
                        "val_ce_original": 0.7975146363178889,
                        "val_ce_sample_weighted": 0.8132382384661969
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.712921142578125,
                      "learning_rate": 0.001,
                      "train_acc": 0.7144021739130435,
                      "train_loss": 3.259421607543682,
                      "val_acc": 0.7047413793103449,
                      "val_ce_original": 0.7915025174617767,
                      "val_ce_sample_weighted": 0.8075721253608835
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed9-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 12.827938842773438,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5197010869565217,
                        "train_loss": 4.633480455546543,
                        "val_acc": 0.5669181034482758,
                        "val_ce_original": 1.0754382332166037,
                        "val_ce_sample_weighted": 1.0842313022449097
                      },
                      "11-20": {
                        "gradient_l2": 15.54388074874878,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6460326086956523,
                        "train_loss": 3.854525767934734,
                        "val_acc": 0.6714439655172415,
                        "val_ce_original": 0.8659210544824599,
                        "val_ce_sample_weighted": 0.8782344434795709
                      },
                      "21-30": {
                        "gradient_l2": 16.088512420654297,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6738043478260869,
                        "train_loss": 3.590393946088594,
                        "val_acc": 0.6881465517241379,
                        "val_ce_original": 0.8229967133204144,
                        "val_ce_sample_weighted": 0.8361434058896426
                      },
                      "81-90": {
                        "gradient_l2": 16.363509845733642,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7313315217391304,
                        "train_loss": 3.102547285885646,
                        "val_acc": 0.7232758620689654,
                        "val_ce_original": 0.7484321753184,
                        "val_ce_sample_weighted": 0.7618923133817211
                      },
                      "91-100": {
                        "gradient_l2": 21.433198070526124,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7329347826086957,
                        "train_loss": 3.078809740214512,
                        "val_acc": 0.7224137931034482,
                        "val_ce_original": 0.7507448275883992,
                        "val_ce_sample_weighted": 0.7639458217497529
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.677102088928223,
                      "learning_rate": 0.001,
                      "train_acc": 0.7293478260869565,
                      "train_loss": 3.063131126864203,
                      "val_acc": 0.7381465517241379,
                      "val_ce_original": 0.7364888509114583,
                      "val_ce_sample_weighted": 0.748862102113921
                    },
                    "selected_epoch": 100,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed9-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 12.3732346534729,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5135597826086956,
                        "train_loss": 4.6211806938566005,
                        "val_acc": 0.5696120689655173,
                        "val_ce_original": 1.0772163367271423,
                        "val_ce_sample_weighted": 1.0844801473206487
                      },
                      "11-20": {
                        "gradient_l2": 16.083374500274658,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6375271739130435,
                        "train_loss": 3.870588627765918,
                        "val_acc": 0.6647629310344827,
                        "val_ce_original": 0.8727571688095728,
                        "val_ce_sample_weighted": 0.8843513863867726
                      },
                      "21-30": {
                        "gradient_l2": 15.644662380218506,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.669483695652174,
                        "train_loss": 3.5986719965934753,
                        "val_acc": 0.684698275862069,
                        "val_ce_original": 0.8197097198168437,
                        "val_ce_sample_weighted": 0.8327895589943589
                      },
                      "81-90": {
                        "gradient_l2": 15.905233097076415,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7370923913043479,
                        "train_loss": 3.059532835976831,
                        "val_acc": 0.7295258620689655,
                        "val_ce_original": 0.7290445989370345,
                        "val_ce_sample_weighted": 0.7420329500888955
                      },
                      "91-100": {
                        "gradient_l2": 18.05420389175415,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7369836956521739,
                        "train_loss": 3.0256386658241015,
                        "val_acc": 0.7289870689655172,
                        "val_ce_original": 0.7238792965809504,
                        "val_ce_sample_weighted": 0.736913783077536
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.876262664794922,
                      "learning_rate": 0.001,
                      "train_acc": 0.7285326086956522,
                      "train_loss": 3.035371389882318,
                      "val_acc": 0.7413793103448276,
                      "val_ce_original": 0.7174883882204691,
                      "val_ce_sample_weighted": 0.73153791345399
                    },
                    "selected_epoch": 87,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed9-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 12.356813907623291,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5189673913043478,
                        "train_loss": 4.625569533890692,
                        "val_acc": 0.5658405172413794,
                        "val_ce_original": 1.0783736566702526,
                        "val_ce_sample_weighted": 1.0870803865893133
                      },
                      "11-20": {
                        "gradient_l2": 18.50065460205078,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6425000000000001,
                        "train_loss": 3.829764955208219,
                        "val_acc": 0.672521551724138,
                        "val_ce_original": 0.859603552420934,
                        "val_ce_sample_weighted": 0.8726616304496237
                      },
                      "21-30": {
                        "gradient_l2": 16.348760414123536,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6750815217391304,
                        "train_loss": 3.5333383371090066,
                        "val_acc": 0.7035560344827587,
                        "val_ce_original": 0.7927377321322759,
                        "val_ce_sample_weighted": 0.8068715727534788
                      },
                      "81-90": {
                        "gradient_l2": 18.56896381378174,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7408423913043478,
                        "train_loss": 2.9686349021977394,
                        "val_acc": 0.7407327586206897,
                        "val_ce_original": 0.6835032287240028,
                        "val_ce_sample_weighted": 0.6989083818834404
                      },
                      "91-100": {
                        "gradient_l2": 18.7868971824646,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7447554347826087,
                        "train_loss": 2.922150434707773,
                        "val_acc": 0.740625,
                        "val_ce_original": 0.6871157276630402,
                        "val_ce_sample_weighted": 0.702317537521494
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.349456787109375,
                      "learning_rate": 0.001,
                      "train_acc": 0.748641304347826,
                      "train_loss": 2.905924710734137,
                      "val_acc": 0.7521551724137931,
                      "val_ce_original": 0.6724484036366145,
                      "val_ce_sample_weighted": 0.6884973681178587
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed9-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 12.255612182617188,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5001630434782609,
                        "train_loss": 4.703596350242352,
                        "val_acc": 0.5538793103448276,
                        "val_ce_original": 1.1069650197029115,
                        "val_ce_sample_weighted": 1.1151662501795543
                      },
                      "11-20": {
                        "gradient_l2": 15.814167594909668,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6178260869565217,
                        "train_loss": 3.994158166030357,
                        "val_acc": 0.6504310344827586,
                        "val_ce_original": 0.9145972247918447,
                        "val_ce_sample_weighted": 0.9271534958790089
                      },
                      "21-30": {
                        "gradient_l2": 15.077817916870117,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6472010869565218,
                        "train_loss": 3.735030762902621,
                        "val_acc": 0.6733836206896553,
                        "val_ce_original": 0.8580559571584067,
                        "val_ce_sample_weighted": 0.8718896580153498
                      },
                      "81-90": {
                        "gradient_l2": 17.331654930114745,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7148641304347827,
                        "train_loss": 3.2009724329257834,
                        "val_acc": 0.7123922413793105,
                        "val_ce_original": 0.7633598200480143,
                        "val_ce_sample_weighted": 0.7809614498039772
                      },
                      "91-100": {
                        "gradient_l2": 17.700646305084227,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7206521739130435,
                        "train_loss": 3.1634963656293937,
                        "val_acc": 0.7185344827586208,
                        "val_ce_original": 0.7547040458520253,
                        "val_ce_sample_weighted": 0.7713031154254387
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.816619873046875,
                      "learning_rate": 0.001,
                      "train_acc": 0.716304347826087,
                      "train_loss": 3.1426745899792374,
                      "val_acc": 0.7316810344827587,
                      "val_ce_original": 0.7505998988946279,
                      "val_ce_sample_weighted": 0.7670883114995628
                    },
                    "selected_epoch": 94,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed9-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.672249794006348,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.49250000000000005,
                        "train_loss": 4.8052184680412555,
                        "val_acc": 0.5363146551724138,
                        "val_ce_original": 1.1224192448457084,
                        "val_ce_sample_weighted": 1.1287381858661258
                      },
                      "11-20": {
                        "gradient_l2": 16.62637052536011,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6114130434782609,
                        "train_loss": 4.105876864647043,
                        "val_acc": 0.6309267241379309,
                        "val_ce_original": 0.9355968181292216,
                        "val_ce_sample_weighted": 0.9450065092793827
                      },
                      "21-30": {
                        "gradient_l2": 17.333329296112062,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6416032608695652,
                        "train_loss": 3.834167343994667,
                        "val_acc": 0.6600215517241379,
                        "val_ce_original": 0.8769601380825043,
                        "val_ce_sample_weighted": 0.8888819548590432
                      },
                      "81-90": {
                        "gradient_l2": 15.583892917633056,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7147826086956522,
                        "train_loss": 3.2735573546639807,
                        "val_acc": 0.7014008620689655,
                        "val_ce_original": 0.7713864479462307,
                        "val_ce_sample_weighted": 0.7872372867732211
                      },
                      "91-100": {
                        "gradient_l2": 18.806017208099366,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7142663043478261,
                        "train_loss": 3.2489493222072205,
                        "val_acc": 0.7015086206896552,
                        "val_ce_original": 0.7701974153518677,
                        "val_ce_sample_weighted": 0.7855741894450681
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.649763107299805,
                      "learning_rate": 0.001,
                      "train_acc": 0.696195652173913,
                      "train_loss": 3.4072045704414107,
                      "val_acc": 0.7133620689655172,
                      "val_ce_original": 0.7930705547332764,
                      "val_ce_sample_weighted": 0.8082805522556963
                    },
                    "selected_epoch": 63,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-W-BNCI2014001-seed9-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 14.013050413131714,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5012228260869567,
                        "train_loss": 4.75671203383084,
                        "val_acc": 0.553771551724138,
                        "val_ce_original": 1.1082028758525848,
                        "val_ce_sample_weighted": 1.113832244996367
                      },
                      "11-20": {
                        "gradient_l2": 17.282014083862304,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6164130434782609,
                        "train_loss": 4.047385887441964,
                        "val_acc": 0.6419181034482758,
                        "val_ce_original": 0.9158321702480317,
                        "val_ce_sample_weighted": 0.9257631347097199
                      },
                      "21-30": {
                        "gradient_l2": 17.3559268951416,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6442663043478263,
                        "train_loss": 3.8019831949266893,
                        "val_acc": 0.6604525862068966,
                        "val_ce_original": 0.8615021248658499,
                        "val_ce_sample_weighted": 0.8727532047649909
                      },
                      "81-90": {
                        "gradient_l2": 16.423148155212402,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.711929347826087,
                        "train_loss": 3.227585146756008,
                        "val_acc": 0.7056034482758621,
                        "val_ce_original": 0.767915699283282,
                        "val_ce_sample_weighted": 0.7791331118550794
                      },
                      "91-100": {
                        "gradient_l2": 18.872244358062744,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.720163043478261,
                        "train_loss": 3.1913572907447816,
                        "val_acc": 0.7063577586206897,
                        "val_ce_original": 0.7624639854828517,
                        "val_ce_sample_weighted": 0.7736537856274638
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.31213665008545,
                      "learning_rate": 0.001,
                      "train_acc": 0.7157608695652173,
                      "train_loss": 3.2604461867233803,
                      "val_acc": 0.7165948275862069,
                      "val_ce_original": 0.7511664569377899,
                      "val_ce_sample_weighted": 0.7619457172936407
                    },
                    "selected_epoch": 86,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  }
                }
              },
              "disposition": "STOP_NO_WHOLE_UTILITY",
              "fold_metrics": {
                "seed8-outer0": {
                  "C": {
                    "brier": 0.4921594687924205,
                    "confusion": [
                      [
                        99,
                        20,
                        19,
                        6
                      ],
                      [
                        40,
                        95,
                        4,
                        5
                      ],
                      [
                        8,
                        8,
                        104,
                        24
                      ],
                      [
                        17,
                        3,
                        46,
                        78
                      ]
                    ],
                    "correct": 376,
                    "counts": [
                      164,
                      126,
                      173,
                      113
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.3472222222222222,
                      "cross_errors_saved": -70,
                      "feet_tongue_direct": 72.22222222222223,
                      "group_accuracy": 87.84722222222223,
                      "group_errors": 70,
                      "hand_pred_pct": 50.34722222222222,
                      "hand_to_other": 34,
                      "left_hits": 99,
                      "nll_group": 0.3142606078133188,
                      "nll_within": 0.6164015025846052,
                      "other_to_hand": 36,
                      "right_hits": 95,
                      "true_hand_direct": 76.04166666666667,
                      "within_auc": 80.78944830246914,
                      "within_blocked": 51,
                      "within_correct": 427,
                      "within_errors_saved": -130
                    },
                    "macro_f1_pct": 65.24290392924475,
                    "minimum_count_errors": 49,
                    "nll": 0.9306621103979241,
                    "pairwise_auc": {
                      "0-1": 0.8157310956790124,
                      "0-2": 0.9533179012345679,
                      "0-3": 0.9267457561728395,
                      "1-2": 0.9604552469135802,
                      "1-3": 0.9537037037037037,
                      "2-3": 0.8000578703703703
                    },
                    "recall_pct": {
                      "0": 68.75,
                      "1": 65.97222222222223,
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
                  "Cw": {
                    "brier": 0.504127159353722,
                    "confusion": [
                      [
                        84,
                        22,
                        29,
                        9
                      ],
                      [
                        43,
                        86,
                        10,
                        5
                      ],
                      [
                        6,
                        9,
                        103,
                        26
                      ],
                      [
                        8,
                        1,
                        42,
                        93
                      ]
                    ],
                    "correct": 366,
                    "counts": [
                      141,
                      118,
                      184,
                      133
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.034722222222222,
                      "cross_errors_saved": -77,
                      "feet_tongue_direct": 73.95833333333333,
                      "group_accuracy": 86.63194444444444,
                      "group_errors": 77,
                      "hand_pred_pct": 44.96527777777778,
                      "hand_to_other": 53,
                      "left_hits": 84,
                      "nll_group": 0.32966304904132493,
                      "nll_within": 0.60957186836921,
                      "other_to_hand": 24,
                      "right_hits": 86,
                      "true_hand_direct": 71.52777777777777,
                      "within_auc": 79.93344907407408,
                      "within_blocked": 53,
                      "within_correct": 419,
                      "within_errors_saved": -133
                    },
                    "macro_f1_pct": 63.6372789680246,
                    "minimum_count_errors": 40,
                    "nll": 0.9392349174105349,
                    "pairwise_auc": {
                      "0-1": 0.7996720679012346,
                      "0-2": 0.9403452932098766,
                      "0-3": 0.9373070987654321,
                      "1-2": 0.9550057870370371,
                      "1-3": 0.9673996913580247,
                      "2-3": 0.7989969135802469
                    },
                    "recall_pct": {
                      "0": 58.333333333333336,
                      "1": 59.72222222222222,
                      "2": 71.52777777777777,
                      "3": 64.58333333333333
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.5022085964466894,
                    "confusion": [
                      [
                        101,
                        21,
                        18,
                        4
                      ],
                      [
                        44,
                        94,
                        4,
                        2
                      ],
                      [
                        9,
                        9,
                        103,
                        23
                      ],
                      [
                        18,
                        3,
                        58,
                        65
                      ]
                    ],
                    "correct": 363,
                    "counts": [
                      172,
                      127,
                      183,
                      94
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.9097222222222223,
                      "cross_errors_saved": -67,
                      "feet_tongue_direct": 67.70833333333333,
                      "group_accuracy": 88.36805555555556,
                      "group_errors": 67,
                      "hand_pred_pct": 51.90972222222222,
                      "hand_to_other": 28,
                      "left_hits": 101,
                      "nll_group": 0.3117090000565032,
                      "nll_within": 0.6412447814547583,
                      "other_to_hand": 39,
                      "right_hits": 94,
                      "true_hand_direct": 75.0,
                      "within_auc": 80.98476080246914,
                      "within_blocked": 48,
                      "within_correct": 411,
                      "within_errors_saved": -146
                    },
                    "macro_f1_pct": 62.72888374884222,
                    "minimum_count_errors": 67,
                    "nll": 0.9529537815112614,
                    "pairwise_auc": {
                      "0-1": 0.8278838734567902,
                      "0-2": 0.9517746913580247,
                      "0-3": 0.9220679012345679,
                      "1-2": 0.9640239197530864,
                      "1-3": 0.9513888888888888,
                      "2-3": 0.7918113425925926
                    },
                    "recall_pct": {
                      "0": 70.13888888888889,
                      "1": 65.27777777777777,
                      "2": 71.52777777777777,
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
                    "brier": 0.4702488705251208,
                    "confusion": [
                      [
                        102,
                        16,
                        25,
                        1
                      ],
                      [
                        36,
                        96,
                        11,
                        1
                      ],
                      [
                        7,
                        7,
                        109,
                        21
                      ],
                      [
                        13,
                        2,
                        46,
                        83
                      ]
                    ],
                    "correct": 390,
                    "counts": [
                      158,
                      121,
                      191,
                      106
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.5625,
                      "cross_errors_saved": -67,
                      "feet_tongue_direct": 75.0,
                      "group_accuracy": 88.36805555555556,
                      "group_errors": 67,
                      "hand_pred_pct": 48.4375,
                      "hand_to_other": 38,
                      "left_hits": 102,
                      "nll_group": 0.3424145784416943,
                      "nll_within": 0.5238928799923724,
                      "other_to_hand": 29,
                      "right_hits": 96,
                      "true_hand_direct": 78.47222222222223,
                      "within_auc": 85.36120756172839,
                      "within_blocked": 52,
                      "within_correct": 442,
                      "within_errors_saved": -119
                    },
                    "macro_f1_pct": 67.86928148213077,
                    "minimum_count_errors": 61,
                    "nll": 0.8663074584340668,
                    "pairwise_auc": {
                      "0-1": 0.8916859567901234,
                      "0-2": 0.9420814043209876,
                      "0-3": 0.9505690586419753,
                      "1-2": 0.9587191358024691,
                      "1-3": 0.9714988425925926,
                      "2-3": 0.8155381944444444
                    },
                    "recall_pct": {
                      "0": 70.83333333333333,
                      "1": 66.66666666666667,
                      "2": 75.69444444444444,
                      "3": 57.638888888888886
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.48379834855982495,
                    "confusion": [
                      [
                        107,
                        14,
                        19,
                        4
                      ],
                      [
                        47,
                        87,
                        8,
                        2
                      ],
                      [
                        8,
                        5,
                        109,
                        22
                      ],
                      [
                        21,
                        2,
                        46,
                        75
                      ]
                    ],
                    "correct": 378,
                    "counts": [
                      183,
                      108,
                      182,
                      103
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.5208333333333334,
                      "cross_errors_saved": -69,
                      "feet_tongue_direct": 73.26388888888889,
                      "group_accuracy": 88.02083333333333,
                      "group_errors": 69,
                      "hand_pred_pct": 50.520833333333336,
                      "hand_to_other": 33,
                      "left_hits": 107,
                      "nll_group": 0.3239804455294213,
                      "nll_within": 0.5806236885170555,
                      "other_to_hand": 36,
                      "right_hits": 87,
                      "true_hand_direct": 74.65277777777777,
                      "within_auc": 83.24893904320987,
                      "within_blocked": 48,
                      "within_correct": 426,
                      "within_errors_saved": -129
                    },
                    "macro_f1_pct": 65.52273867687867,
                    "minimum_count_errors": 77,
                    "nll": 0.9046041340464767,
                    "pairwise_auc": {
                      "0-1": 0.8557098765432098,
                      "0-2": 0.9521122685185185,
                      "0-3": 0.9325810185185185,
                      "1-2": 0.9591049382716049,
                      "1-3": 0.9701967592592593,
                      "2-3": 0.8092689043209876
                    },
                    "recall_pct": {
                      "0": 74.30555555555556,
                      "1": 60.416666666666664,
                      "2": 75.69444444444444,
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
                "seed8-outer1": {
                  "C": {
                    "brier": 0.6733069372268898,
                    "confusion": [
                      [
                        34,
                        14,
                        77,
                        19
                      ],
                      [
                        15,
                        51,
                        57,
                        21
                      ],
                      [
                        6,
                        12,
                        106,
                        20
                      ],
                      [
                        7,
                        27,
                        34,
                        76
                      ]
                    ],
                    "correct": 267,
                    "counts": [
                      62,
                      104,
                      274,
                      136
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 21.180555555555557,
                      "cross_errors_saved": -226,
                      "feet_tongue_direct": 72.91666666666667,
                      "group_accuracy": 60.763888888888886,
                      "group_errors": 226,
                      "hand_pred_pct": 28.819444444444443,
                      "hand_to_other": 174,
                      "left_hits": 34,
                      "nll_group": 0.6989977011433959,
                      "nll_within": 0.5703959778451073,
                      "other_to_hand": 52,
                      "right_hits": 51,
                      "true_hand_direct": 64.93055555555556,
                      "within_auc": 78.98582175925925,
                      "within_blocked": 130,
                      "within_correct": 397,
                      "within_errors_saved": -83
                    },
                    "macro_f1_pct": 44.78553965773129,
                    "minimum_count_errors": 130,
                    "nll": 1.2693936789885032,
                    "pairwise_auc": {
                      "0-1": 0.7417534722222222,
                      "0-2": 0.7524112654320988,
                      "0-3": 0.8052662037037037,
                      "1-2": 0.765576774691358,
                      "1-3": 0.7493730709876543,
                      "2-3": 0.8379629629629629
                    },
                    "recall_pct": {
                      "0": 23.61111111111111,
                      "1": 35.416666666666664,
                      "2": 73.61111111111111,
                      "3": 52.77777777777778
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Cw": {
                    "brier": 0.6669830611640949,
                    "confusion": [
                      [
                        30,
                        9,
                        73,
                        32
                      ],
                      [
                        13,
                        39,
                        58,
                        34
                      ],
                      [
                        2,
                        5,
                        116,
                        21
                      ],
                      [
                        10,
                        12,
                        37,
                        85
                      ]
                    ],
                    "correct": 270,
                    "counts": [
                      55,
                      65,
                      284,
                      172
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 29.166666666666668,
                      "cross_errors_saved": -226,
                      "feet_tongue_direct": 74.30555555555556,
                      "group_accuracy": 60.763888888888886,
                      "group_errors": 226,
                      "hand_pred_pct": 20.833333333333332,
                      "hand_to_other": 197,
                      "left_hits": 30,
                      "nll_group": 0.7116117748024048,
                      "nll_within": 0.5461012085138143,
                      "other_to_hand": 29,
                      "right_hits": 39,
                      "true_hand_direct": 67.70833333333333,
                      "within_auc": 80.65441743827161,
                      "within_blocked": 139,
                      "within_correct": 409,
                      "within_errors_saved": -80
                    },
                    "macro_f1_pct": 43.868600940647376,
                    "minimum_count_errors": 168,
                    "nll": 1.257712983316219,
                    "pairwise_auc": {
                      "0-1": 0.7612364969135802,
                      "0-2": 0.7740162037037037,
                      "0-3": 0.7991898148148148,
                      "1-2": 0.7977912808641975,
                      "1-3": 0.7516878858024691,
                      "2-3": 0.8518518518518519
                    },
                    "recall_pct": {
                      "0": 20.833333333333332,
                      "1": 27.083333333333332,
                      "2": 80.55555555555556,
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
                    "brier": 0.6570871012315285,
                    "confusion": [
                      [
                        55,
                        6,
                        53,
                        30
                      ],
                      [
                        23,
                        33,
                        49,
                        39
                      ],
                      [
                        12,
                        4,
                        101,
                        27
                      ],
                      [
                        17,
                        11,
                        31,
                        85
                      ]
                    ],
                    "correct": 274,
                    "counts": [
                      107,
                      54,
                      234,
                      181
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 22.04861111111111,
                      "cross_errors_saved": -215,
                      "feet_tongue_direct": 73.26388888888889,
                      "group_accuracy": 62.673611111111114,
                      "group_errors": 215,
                      "hand_pred_pct": 27.95138888888889,
                      "hand_to_other": 171,
                      "left_hits": 55,
                      "nll_group": 0.6810661157679261,
                      "nll_within": 0.5540615519157209,
                      "other_to_hand": 44,
                      "right_hits": 33,
                      "true_hand_direct": 68.40277777777777,
                      "within_auc": 78.91589506172839,
                      "within_blocked": 134,
                      "within_correct": 408,
                      "within_errors_saved": -87
                    },
                    "macro_f1_pct": 45.72622006884956,
                    "minimum_count_errors": 127,
                    "nll": 1.2351276676836471,
                    "pairwise_auc": {
                      "0-1": 0.7438753858024691,
                      "0-2": 0.7550636574074074,
                      "0-3": 0.790991512345679,
                      "1-2": 0.7837577160493827,
                      "1-3": 0.7388599537037037,
                      "2-3": 0.8344425154320988
                    },
                    "recall_pct": {
                      "0": 38.19444444444444,
                      "1": 22.916666666666668,
                      "2": 70.13888888888889,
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
                    "brier": 0.7135823083651811,
                    "confusion": [
                      [
                        19,
                        15,
                        76,
                        34
                      ],
                      [
                        7,
                        30,
                        58,
                        49
                      ],
                      [
                        2,
                        4,
                        107,
                        31
                      ],
                      [
                        14,
                        13,
                        26,
                        91
                      ]
                    ],
                    "correct": 247,
                    "counts": [
                      42,
                      62,
                      267,
                      205
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 31.944444444444443,
                      "cross_errors_saved": -250,
                      "feet_tongue_direct": 74.65277777777777,
                      "group_accuracy": 56.59722222222222,
                      "group_errors": 250,
                      "hand_pred_pct": 18.055555555555557,
                      "hand_to_other": 217,
                      "left_hits": 19,
                      "nll_group": 0.7615335666415758,
                      "nll_within": 0.5880271267525764,
                      "other_to_hand": 33,
                      "right_hits": 30,
                      "true_hand_direct": 63.888888888888886,
                      "within_auc": 75.86564429012346,
                      "within_blocked": 152,
                      "within_correct": 399,
                      "within_errors_saved": -79
                    },
                    "macro_f1_pct": 38.443361193616624,
                    "minimum_count_errors": 184,
                    "nll": 1.349560693394152,
                    "pairwise_auc": {
                      "0-1": 0.7086226851851852,
                      "0-2": 0.7155189043209876,
                      "0-3": 0.6621817129629629,
                      "1-2": 0.7676986882716049,
                      "1-3": 0.6934317129629629,
                      "2-3": 0.8086902006172839
                    },
                    "recall_pct": {
                      "0": 13.194444444444445,
                      "1": 20.833333333333332,
                      "2": 74.30555555555556,
                      "3": 63.19444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.6764439714046728,
                    "confusion": [
                      [
                        39,
                        10,
                        58,
                        37
                      ],
                      [
                        12,
                        37,
                        49,
                        46
                      ],
                      [
                        4,
                        11,
                        95,
                        34
                      ],
                      [
                        14,
                        18,
                        20,
                        92
                      ]
                    ],
                    "correct": 263,
                    "counts": [
                      69,
                      76,
                      222,
                      209
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 24.82638888888889,
                      "cross_errors_saved": -237,
                      "feet_tongue_direct": 74.30555555555556,
                      "group_accuracy": 58.854166666666664,
                      "group_errors": 237,
                      "hand_pred_pct": 25.17361111111111,
                      "hand_to_other": 190,
                      "left_hits": 39,
                      "nll_group": 0.7086451550138942,
                      "nll_within": 0.549345201961622,
                      "other_to_hand": 47,
                      "right_hits": 37,
                      "true_hand_direct": 68.75,
                      "within_auc": 79.296875,
                      "within_blocked": 149,
                      "within_correct": 412,
                      "within_errors_saved": -76
                    },
                    "macro_f1_pct": 43.573324036146246,
                    "minimum_count_errors": 143,
                    "nll": 1.2579903569755162,
                    "pairwise_auc": {
                      "0-1": 0.7640335648148148,
                      "0-2": 0.7318672839506173,
                      "0-3": 0.7615258487654321,
                      "1-2": 0.7719907407407407,
                      "1-3": 0.7379436728395061,
                      "2-3": 0.8219039351851852
                    },
                    "recall_pct": {
                      "0": 27.083333333333332,
                      "1": 25.694444444444443,
                      "2": 65.97222222222223,
                      "3": 63.888888888888886
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed8-outer2": {
                  "C": {
                    "brier": 0.3193655250510241,
                    "confusion": [
                      [
                        121,
                        7,
                        6,
                        10
                      ],
                      [
                        26,
                        100,
                        15,
                        3
                      ],
                      [
                        10,
                        9,
                        116,
                        9
                      ],
                      [
                        5,
                        9,
                        8,
                        122
                      ]
                    ],
                    "correct": 459,
                    "counts": [
                      162,
                      125,
                      145,
                      144
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.1736111111111111,
                      "cross_errors_saved": -67,
                      "feet_tongue_direct": 91.66666666666667,
                      "group_accuracy": 88.36805555555556,
                      "group_errors": 67,
                      "hand_pred_pct": 49.826388888888886,
                      "hand_to_other": 34,
                      "left_hits": 121,
                      "nll_group": 0.3239146758686813,
                      "nll_within": 0.29373728997300563,
                      "other_to_hand": 33,
                      "right_hits": 100,
                      "true_hand_direct": 86.11111111111111,
                      "within_auc": 95.7175925925926,
                      "within_blocked": 53,
                      "within_correct": 512,
                      "within_errors_saved": -50
                    },
                    "macro_f1_pct": 79.60836213266559,
                    "minimum_count_errors": 19,
                    "nll": 0.6176519658416868,
                    "pairwise_auc": {
                      "0-1": 0.9426601080246914,
                      "0-2": 0.9783950617283951,
                      "0-3": 0.9725597993827161,
                      "1-2": 0.9748263888888888,
                      "1-3": 0.9763695987654321,
                      "2-3": 0.9716917438271605
                    },
                    "recall_pct": {
                      "0": 84.02777777777777,
                      "1": 69.44444444444444,
                      "2": 80.55555555555556,
                      "3": 84.72222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Cw": {
                    "brier": 0.3170055695259453,
                    "confusion": [
                      [
                        106,
                        9,
                        15,
                        14
                      ],
                      [
                        10,
                        111,
                        18,
                        5
                      ],
                      [
                        4,
                        6,
                        125,
                        9
                      ],
                      [
                        3,
                        7,
                        9,
                        125
                      ]
                    ],
                    "correct": 467,
                    "counts": [
                      123,
                      133,
                      167,
                      153
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.555555555555555,
                      "cross_errors_saved": -72,
                      "feet_tongue_direct": 92.01388888888889,
                      "group_accuracy": 87.5,
                      "group_errors": 72,
                      "hand_pred_pct": 44.44444444444444,
                      "hand_to_other": 52,
                      "left_hits": 106,
                      "nll_group": 0.33695029001197585,
                      "nll_within": 0.26864931508053413,
                      "other_to_hand": 20,
                      "right_hits": 111,
                      "true_hand_direct": 89.93055555555556,
                      "within_auc": 96.12991898148148,
                      "within_blocked": 57,
                      "within_correct": 524,
                      "within_errors_saved": -37
                    },
                    "macro_f1_pct": 81.02652241522918,
                    "minimum_count_errors": 32,
                    "nll": 0.60559960509251,
                    "pairwise_auc": {
                      "0-1": 0.9496045524691358,
                      "0-2": 0.9771894290123457,
                      "0-3": 0.9742959104938271,
                      "1-2": 0.9714988425925926,
                      "1-3": 0.9769483024691358,
                      "2-3": 0.9729938271604939
                    },
                    "recall_pct": {
                      "0": 73.61111111111111,
                      "1": 77.08333333333333,
                      "2": 86.80555555555556,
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
                    "brier": 0.32430845498929173,
                    "confusion": [
                      [
                        116,
                        8,
                        5,
                        15
                      ],
                      [
                        24,
                        104,
                        10,
                        6
                      ],
                      [
                        13,
                        9,
                        106,
                        16
                      ],
                      [
                        4,
                        8,
                        4,
                        128
                      ]
                    ],
                    "correct": 454,
                    "counts": [
                      157,
                      129,
                      125,
                      165
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.3472222222222222,
                      "cross_errors_saved": -70,
                      "feet_tongue_direct": 90.27777777777777,
                      "group_accuracy": 87.84722222222223,
                      "group_errors": 70,
                      "hand_pred_pct": 49.65277777777778,
                      "hand_to_other": 36,
                      "left_hits": 116,
                      "nll_group": 0.32615030390895566,
                      "nll_within": 0.2931073740196559,
                      "other_to_hand": 34,
                      "right_hits": 104,
                      "true_hand_direct": 85.41666666666667,
                      "within_auc": 95.7055362654321,
                      "within_blocked": 52,
                      "within_correct": 506,
                      "within_errors_saved": -52
                    },
                    "macro_f1_pct": 78.7312983781679,
                    "minimum_count_errors": 34,
                    "nll": 0.6192576779286116,
                    "pairwise_auc": {
                      "0-1": 0.9424672067901234,
                      "0-2": 0.9735725308641975,
                      "0-3": 0.9725597993827161,
                      "1-2": 0.9772376543209876,
                      "1-3": 0.9736207561728395,
                      "2-3": 0.9716435185185185
                    },
                    "recall_pct": {
                      "0": 80.55555555555556,
                      "1": 72.22222222222223,
                      "2": 73.61111111111111,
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
                    "brier": 0.32457022213116843,
                    "confusion": [
                      [
                        109,
                        8,
                        20,
                        7
                      ],
                      [
                        13,
                        115,
                        11,
                        5
                      ],
                      [
                        5,
                        3,
                        131,
                        5
                      ],
                      [
                        7,
                        7,
                        17,
                        113
                      ]
                    ],
                    "correct": 468,
                    "counts": [
                      134,
                      133,
                      179,
                      130
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.6458333333333335,
                      "cross_errors_saved": -65,
                      "feet_tongue_direct": 89.58333333333333,
                      "group_accuracy": 88.71527777777777,
                      "group_errors": 65,
                      "hand_pred_pct": 46.354166666666664,
                      "hand_to_other": 43,
                      "left_hits": 109,
                      "nll_group": 0.3366620452079288,
                      "nll_within": 0.29185476504405683,
                      "other_to_hand": 22,
                      "right_hits": 115,
                      "true_hand_direct": 91.31944444444444,
                      "within_auc": 96.75684799382717,
                      "within_blocked": 53,
                      "within_correct": 521,
                      "within_errors_saved": -43
                    },
                    "macro_f1_pct": 81.26151501754713,
                    "minimum_count_errors": 35,
                    "nll": 0.6285168102519856,
                    "pairwise_auc": {
                      "0-1": 0.962866512345679,
                      "0-2": 0.9735243055555556,
                      "0-3": 0.9711130401234568,
                      "1-2": 0.9891010802469136,
                      "1-3": 0.9800347222222222,
                      "2-3": 0.9722704475308642
                    },
                    "recall_pct": {
                      "0": 75.69444444444444,
                      "1": 79.86111111111111,
                      "2": 90.97222222222223,
                      "3": 78.47222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.3118730896219388,
                    "confusion": [
                      [
                        113,
                        3,
                        13,
                        15
                      ],
                      [
                        26,
                        92,
                        18,
                        8
                      ],
                      [
                        8,
                        3,
                        127,
                        6
                      ],
                      [
                        6,
                        4,
                        11,
                        123
                      ]
                    ],
                    "correct": 455,
                    "counts": [
                      153,
                      102,
                      169,
                      152
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.729166666666667,
                      "cross_errors_saved": -75,
                      "feet_tongue_direct": 92.36111111111111,
                      "group_accuracy": 86.97916666666667,
                      "group_errors": 75,
                      "hand_pred_pct": 44.270833333333336,
                      "hand_to_other": 54,
                      "left_hits": 113,
                      "nll_group": 0.32600199456816514,
                      "nll_within": 0.2710377693100417,
                      "other_to_hand": 21,
                      "right_hits": 92,
                      "true_hand_direct": 86.11111111111111,
                      "within_auc": 96.43614969135803,
                      "within_blocked": 59,
                      "within_correct": 514,
                      "within_errors_saved": -46
                    },
                    "macro_f1_pct": 78.78732297856821,
                    "minimum_count_errors": 42,
                    "nll": 0.5970397638782069,
                    "pairwise_auc": {
                      "0-1": 0.9550057870370371,
                      "0-2": 0.9787808641975309,
                      "0-3": 0.9714023919753086,
                      "1-2": 0.9839409722222222,
                      "1-3": 0.9763695987654321,
                      "2-3": 0.9737172067901234
                    },
                    "recall_pct": {
                      "0": 78.47222222222223,
                      "1": 63.888888888888886,
                      "2": 88.19444444444444,
                      "3": 85.41666666666667
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed8-outer3": {
                  "C": {
                    "brier": 0.5877797759553173,
                    "confusion": [
                      [
                        64,
                        26,
                        47,
                        7
                      ],
                      [
                        17,
                        85,
                        35,
                        7
                      ],
                      [
                        15,
                        26,
                        92,
                        11
                      ],
                      [
                        8,
                        34,
                        31,
                        71
                      ]
                    ],
                    "correct": 312,
                    "counts": [
                      104,
                      171,
                      205,
                      96
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.2569444444444446,
                      "cross_errors_saved": -179,
                      "feet_tongue_direct": 79.16666666666667,
                      "group_accuracy": 68.92361111111111,
                      "group_errors": 179,
                      "hand_pred_pct": 47.74305555555556,
                      "hand_to_other": 96,
                      "left_hits": 64,
                      "nll_group": 0.5751785803932972,
                      "nll_within": 0.48823813944647715,
                      "other_to_hand": 83,
                      "right_hits": 85,
                      "true_hand_direct": 77.43055555555556,
                      "within_auc": 85.77112268518519,
                      "within_blocked": 139,
                      "within_correct": 451,
                      "within_errors_saved": -85
                    },
                    "macro_f1_pct": 54.36747172449409,
                    "minimum_count_errors": 88,
                    "nll": 1.0634167198397744,
                    "pairwise_auc": {
                      "0-1": 0.8409529320987654,
                      "0-2": 0.7914255401234568,
                      "0-3": 0.9076967592592593,
                      "1-2": 0.8288001543209876,
                      "1-3": 0.8776523919753086,
                      "2-3": 0.8744695216049383
                    },
                    "recall_pct": {
                      "0": 44.44444444444444,
                      "1": 59.02777777777778,
                      "2": 63.888888888888886,
                      "3": 49.30555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Cw": {
                    "brier": 0.6007435954250296,
                    "confusion": [
                      [
                        75,
                        34,
                        31,
                        4
                      ],
                      [
                        18,
                        101,
                        22,
                        3
                      ],
                      [
                        23,
                        42,
                        71,
                        8
                      ],
                      [
                        12,
                        47,
                        26,
                        59
                      ]
                    ],
                    "correct": 306,
                    "counts": [
                      128,
                      224,
                      150,
                      74
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 11.11111111111111,
                      "cross_errors_saved": -184,
                      "feet_tongue_direct": 80.20833333333333,
                      "group_accuracy": 68.05555555555556,
                      "group_errors": 184,
                      "hand_pred_pct": 61.111111111111114,
                      "hand_to_other": 60,
                      "left_hits": 75,
                      "nll_group": 0.5857609475122383,
                      "nll_within": 0.507432477536862,
                      "other_to_hand": 124,
                      "right_hits": 101,
                      "true_hand_direct": 76.04166666666667,
                      "within_auc": 84.21103395061728,
                      "within_blocked": 144,
                      "within_correct": 450,
                      "within_errors_saved": -86
                    },
                    "macro_f1_pct": 53.116530816554786,
                    "minimum_count_errors": 86,
                    "nll": 1.0931934250491002,
                    "pairwise_auc": {
                      "0-1": 0.8288966049382716,
                      "0-2": 0.7822627314814815,
                      "0-3": 0.9091917438271605,
                      "1-2": 0.8145736882716049,
                      "1-3": 0.8645351080246914,
                      "2-3": 0.8553240740740741
                    },
                    "recall_pct": {
                      "0": 52.083333333333336,
                      "1": 70.13888888888889,
                      "2": 49.30555555555556,
                      "3": 40.97222222222222
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.5881052431103786,
                    "confusion": [
                      [
                        69,
                        33,
                        39,
                        3
                      ],
                      [
                        20,
                        94,
                        25,
                        5
                      ],
                      [
                        21,
                        36,
                        80,
                        7
                      ],
                      [
                        12,
                        42,
                        23,
                        67
                      ]
                    ],
                    "correct": 310,
                    "counts": [
                      122,
                      205,
                      167,
                      82
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 6.770833333333333,
                      "cross_errors_saved": -183,
                      "feet_tongue_direct": 81.25,
                      "group_accuracy": 68.22916666666667,
                      "group_errors": 183,
                      "hand_pred_pct": 56.770833333333336,
                      "hand_to_other": 72,
                      "left_hits": 69,
                      "nll_group": 0.5828677244483514,
                      "nll_within": 0.48293152820480717,
                      "other_to_hand": 111,
                      "right_hits": 94,
                      "true_hand_direct": 76.38888888888889,
                      "within_auc": 86.25578703703704,
                      "within_blocked": 144,
                      "within_correct": 454,
                      "within_errors_saved": -83
                    },
                    "macro_f1_pct": 54.12171870659446,
                    "minimum_count_errors": 84,
                    "nll": 1.0657992526531588,
                    "pairwise_auc": {
                      "0-1": 0.8462094907407407,
                      "0-2": 0.7863136574074074,
                      "0-3": 0.9118441358024691,
                      "1-2": 0.8197820216049383,
                      "1-3": 0.8725887345679012,
                      "2-3": 0.87890625
                    },
                    "recall_pct": {
                      "0": 47.916666666666664,
                      "1": 65.27777777777777,
                      "2": 55.55555555555556,
                      "3": 46.52777777777778
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.6122872731435359,
                    "confusion": [
                      [
                        34,
                        25,
                        73,
                        12
                      ],
                      [
                        8,
                        83,
                        47,
                        6
                      ],
                      [
                        11,
                        15,
                        104,
                        14
                      ],
                      [
                        4,
                        25,
                        36,
                        79
                      ]
                    ],
                    "correct": 300,
                    "counts": [
                      57,
                      148,
                      260,
                      111
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 14.409722222222221,
                      "cross_errors_saved": -193,
                      "feet_tongue_direct": 76.04166666666667,
                      "group_accuracy": 66.49305555555556,
                      "group_errors": 193,
                      "hand_pred_pct": 35.59027777777778,
                      "hand_to_other": 138,
                      "left_hits": 34,
                      "nll_group": 0.5887105297129896,
                      "nll_within": 0.526842128553394,
                      "other_to_hand": 55,
                      "right_hits": 83,
                      "true_hand_direct": 71.52777777777777,
                      "within_auc": 83.87104552469135,
                      "within_blocked": 125,
                      "within_correct": 425,
                      "within_errors_saved": -83
                    },
                    "macro_f1_pct": 51.031523417053606,
                    "minimum_count_errors": 120,
                    "nll": 1.1155526582663837,
                    "pairwise_auc": {
                      "0-1": 0.8311149691358025,
                      "0-2": 0.7675057870370371,
                      "0-3": 0.908179012345679,
                      "1-2": 0.8352623456790124,
                      "1-3": 0.8957851080246914,
                      "2-3": 0.8463059413580247
                    },
                    "recall_pct": {
                      "0": 23.61111111111111,
                      "1": 57.638888888888886,
                      "2": 72.22222222222223,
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
                    "brier": 0.6184495703654428,
                    "confusion": [
                      [
                        43,
                        54,
                        44,
                        3
                      ],
                      [
                        9,
                        107,
                        24,
                        4
                      ],
                      [
                        11,
                        43,
                        81,
                        9
                      ],
                      [
                        3,
                        58,
                        29,
                        54
                      ]
                    ],
                    "correct": 285,
                    "counts": [
                      66,
                      262,
                      178,
                      70
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 6.944444444444445,
                      "cross_errors_saved": -190,
                      "feet_tongue_direct": 78.125,
                      "group_accuracy": 67.01388888888889,
                      "group_errors": 190,
                      "hand_pred_pct": 56.94444444444444,
                      "hand_to_other": 75,
                      "left_hits": 43,
                      "nll_group": 0.5796987591929322,
                      "nll_within": 0.5469018195617341,
                      "other_to_hand": 115,
                      "right_hits": 107,
                      "true_hand_direct": 67.36111111111111,
                      "within_auc": 84.27131558641975,
                      "within_blocked": 134,
                      "within_correct": 419,
                      "within_errors_saved": -101
                    },
                    "macro_f1_pct": 48.609897321032406,
                    "minimum_count_errors": 152,
                    "nll": 1.1266005787546662,
                    "pairwise_auc": {
                      "0-1": 0.8211323302469136,
                      "0-2": 0.7628761574074074,
                      "0-3": 0.9208622685185185,
                      "1-2": 0.8220003858024691,
                      "1-3": 0.8784722222222222,
                      "2-3": 0.8642939814814815
                    },
                    "recall_pct": {
                      "0": 29.86111111111111,
                      "1": 74.30555555555556,
                      "2": 56.25,
                      "3": 37.5
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed8-outer4": {
                  "C": {
                    "brier": 0.7500156531037878,
                    "confusion": [
                      [
                        0,
                        144,
                        0,
                        0
                      ],
                      [
                        0,
                        144,
                        0,
                        0
                      ],
                      [
                        0,
                        144,
                        0,
                        0
                      ],
                      [
                        0,
                        144,
                        0,
                        0
                      ]
                    ],
                    "correct": 144,
                    "counts": [
                      0,
                      576,
                      0,
                      0
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 50.0,
                      "cross_errors_saved": -288,
                      "feet_tongue_direct": 50.0,
                      "group_accuracy": 50.0,
                      "group_errors": 288,
                      "hand_pred_pct": 100.0,
                      "hand_to_other": 0,
                      "left_hits": 0,
                      "nll_group": 0.69315347274513,
                      "nll_within": 0.693172352997149,
                      "other_to_hand": 288,
                      "right_hits": 144,
                      "true_hand_direct": 50.0,
                      "within_auc": 84.9585262345679,
                      "within_blocked": 144,
                      "within_correct": 288,
                      "within_errors_saved": -144
                    },
                    "macro_f1_pct": 10.0,
                    "minimum_count_errors": 432,
                    "nll": 1.3863258257422788,
                    "pairwise_auc": {
                      "0-1": 0.8922405478395061,
                      "0-2": 0.8337191358024691,
                      "0-3": 0.7254774305555556,
                      "1-2": 0.8249180169753086,
                      "1-3": 0.6046489197530864,
                      "2-3": 0.8069299768518519
                    },
                    "recall_pct": {
                      "0": 0.0,
                      "1": 100.0,
                      "2": 0.0,
                      "3": 0.0
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Cw": {
                    "brier": 0.623203504894962,
                    "confusion": [
                      [
                        134,
                        9,
                        0,
                        1
                      ],
                      [
                        15,
                        125,
                        2,
                        2
                      ],
                      [
                        61,
                        46,
                        36,
                        1
                      ],
                      [
                        62,
                        77,
                        0,
                        5
                      ]
                    ],
                    "correct": 300,
                    "counts": [
                      272,
                      257,
                      38,
                      9
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 41.84027777777778,
                      "cross_errors_saved": -251,
                      "feet_tongue_direct": 77.77777777777777,
                      "group_accuracy": 56.423611111111114,
                      "group_errors": 251,
                      "hand_pred_pct": 91.84027777777777,
                      "hand_to_other": 5,
                      "left_hits": 134,
                      "nll_group": 0.8186932349017143,
                      "nll_within": 0.3862954296394915,
                      "other_to_hand": 246,
                      "right_hits": 125,
                      "true_hand_direct": 91.31944444444444,
                      "within_auc": 92.91087962962963,
                      "within_blocked": 187,
                      "within_correct": 487,
                      "within_errors_saved": -25
                    },
                    "macro_f1_pct": 43.2159009617019,
                    "minimum_count_errors": 241,
                    "nll": 1.204988664541206,
                    "pairwise_auc": {
                      "0-1": 0.9510513117283951,
                      "0-2": 0.9380787037037037,
                      "0-3": 0.8415316358024691,
                      "1-2": 0.9072627314814815,
                      "1-3": 0.7830825617283951,
                      "2-3": 0.9071662808641975
                    },
                    "recall_pct": {
                      "0": 93.05555555555556,
                      "1": 86.80555555555556,
                      "2": 25.0,
                      "3": 3.4722222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.6175389033799064,
                    "confusion": [
                      [
                        132,
                        11,
                        0,
                        1
                      ],
                      [
                        20,
                        118,
                        2,
                        4
                      ],
                      [
                        59,
                        45,
                        39,
                        1
                      ],
                      [
                        65,
                        73,
                        0,
                        6
                      ]
                    ],
                    "correct": 295,
                    "counts": [
                      276,
                      247,
                      41,
                      12
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 40.798611111111114,
                      "cross_errors_saved": -249,
                      "feet_tongue_direct": 79.51388888888889,
                      "group_accuracy": 56.770833333333336,
                      "group_errors": 249,
                      "hand_pred_pct": 90.79861111111111,
                      "hand_to_other": 7,
                      "left_hits": 132,
                      "nll_group": 0.8028513866571774,
                      "nll_within": 0.3940776622125546,
                      "other_to_hand": 242,
                      "right_hits": 118,
                      "true_hand_direct": 88.88888888888889,
                      "within_auc": 92.5925925925926,
                      "within_blocked": 190,
                      "within_correct": 485,
                      "within_errors_saved": -32
                    },
                    "macro_f1_pct": 43.26741724439934,
                    "minimum_count_errors": 235,
                    "nll": 1.1969290488697322,
                    "pairwise_auc": {
                      "0-1": 0.9510995370370371,
                      "0-2": 0.933641975308642,
                      "0-3": 0.837866512345679,
                      "1-2": 0.8959780092592593,
                      "1-3": 0.7668788580246914,
                      "2-3": 0.9007523148148148
                    },
                    "recall_pct": {
                      "0": 91.66666666666667,
                      "1": 81.94444444444444,
                      "2": 27.083333333333332,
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
                    "brier": 0.7424673108878397,
                    "confusion": [
                      [
                        141,
                        3,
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
                        26,
                        8,
                        0
                      ],
                      [
                        124,
                        20,
                        0,
                        0
                      ]
                    ],
                    "correct": 242,
                    "counts": [
                      426,
                      142,
                      8,
                      0
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 48.611111111111114,
                      "cross_errors_saved": -280,
                      "feet_tongue_direct": 81.25,
                      "group_accuracy": 51.388888888888886,
                      "group_errors": 280,
                      "hand_pred_pct": 98.61111111111111,
                      "hand_to_other": 0,
                      "left_hits": 141,
                      "nll_group": 1.022787470524201,
                      "nll_within": 0.4345039535844244,
                      "other_to_hand": 280,
                      "right_hits": 93,
                      "true_hand_direct": 81.25,
                      "within_auc": 93.86574074074075,
                      "within_blocked": 226,
                      "within_correct": 468,
                      "within_errors_saved": -54
                    },
                    "macro_f1_pct": 31.258741258741253,
                    "minimum_count_errors": 282,
                    "nll": 1.4572914241086257,
                    "pairwise_auc": {
                      "0-1": 0.9593460648148148,
                      "0-2": 0.9350887345679012,
                      "0-3": 0.8003472222222222,
                      "1-2": 0.8996431327160493,
                      "1-3": 0.8078703703703703,
                      "2-3": 0.91796875
                    },
                    "recall_pct": {
                      "0": 97.91666666666667,
                      "1": 64.58333333333333,
                      "2": 5.555555555555555,
                      "3": 0.0
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.6098861515198677,
                    "confusion": [
                      [
                        135,
                        7,
                        0,
                        2
                      ],
                      [
                        26,
                        114,
                        2,
                        2
                      ],
                      [
                        68,
                        36,
                        38,
                        2
                      ],
                      [
                        73,
                        57,
                        0,
                        14
                      ]
                    ],
                    "correct": 301,
                    "counts": [
                      302,
                      214,
                      40,
                      20
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 39.583333333333336,
                      "cross_errors_saved": -240,
                      "feet_tongue_direct": 84.02777777777777,
                      "group_accuracy": 58.333333333333336,
                      "group_errors": 240,
                      "hand_pred_pct": 89.58333333333333,
                      "hand_to_other": 6,
                      "left_hits": 135,
                      "nll_group": 0.7505144481202373,
                      "nll_within": 0.39552357057171394,
                      "other_to_hand": 234,
                      "right_hits": 114,
                      "true_hand_direct": 88.19444444444444,
                      "within_auc": 93.36902006172839,
                      "within_blocked": 195,
                      "within_correct": 496,
                      "within_errors_saved": -35
                    },
                    "macro_f1_pct": 45.65069649692784,
                    "minimum_count_errors": 228,
                    "nll": 1.1460380186919512,
                    "pairwise_auc": {
                      "0-1": 0.9444926697530864,
                      "0-2": 0.9480131172839507,
                      "0-3": 0.8307291666666666,
                      "1-2": 0.9040316358024691,
                      "1-3": 0.8113908179012346,
                      "2-3": 0.9228877314814815
                    },
                    "recall_pct": {
                      "0": 93.75,
                      "1": 79.16666666666667,
                      "2": 26.38888888888889,
                      "3": 9.722222222222221
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed8-outer5": {
                  "C": {
                    "brier": 0.8131174492756558,
                    "confusion": [
                      [
                        50,
                        5,
                        39,
                        50
                      ],
                      [
                        11,
                        21,
                        59,
                        53
                      ],
                      [
                        6,
                        2,
                        104,
                        32
                      ],
                      [
                        11,
                        3,
                        34,
                        96
                      ]
                    ],
                    "correct": 271,
                    "counts": [
                      78,
                      31,
                      236,
                      231
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 31.07638888888889,
                      "cross_errors_saved": -223,
                      "feet_tongue_direct": 75.0,
                      "group_accuracy": 61.28472222222222,
                      "group_errors": 223,
                      "hand_pred_pct": 18.92361111111111,
                      "hand_to_other": 201,
                      "left_hits": 50,
                      "nll_group": 1.44153727699119,
                      "nll_within": 0.6323590327328935,
                      "other_to_hand": 22,
                      "right_hits": 21,
                      "true_hand_direct": 80.20833333333333,
                      "within_auc": 84.5847800925926,
                      "within_blocked": 176,
                      "within_correct": 447,
                      "within_errors_saved": -82
                    },
                    "macro_f1_pct": 43.74547178757705,
                    "minimum_count_errors": 179,
                    "nll": 2.0738963097240832,
                    "pairwise_auc": {
                      "0-1": 0.8748070987654321,
                      "0-2": 0.8757233796296297,
                      "0-3": 0.8362750771604939,
                      "1-2": 0.835985725308642,
                      "1-3": 0.8083043981481481,
                      "2-3": 0.8168885030864198
                    },
                    "recall_pct": {
                      "0": 34.72222222222222,
                      "1": 14.583333333333334,
                      "2": 72.22222222222223,
                      "3": 66.66666666666667
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Cw": {
                    "brier": 0.8416354809944018,
                    "confusion": [
                      [
                        37,
                        6,
                        44,
                        57
                      ],
                      [
                        10,
                        19,
                        58,
                        57
                      ],
                      [
                        4,
                        2,
                        108,
                        30
                      ],
                      [
                        6,
                        3,
                        34,
                        101
                      ]
                    ],
                    "correct": 265,
                    "counts": [
                      57,
                      30,
                      244,
                      245
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 34.895833333333336,
                      "cross_errors_saved": -231,
                      "feet_tongue_direct": 76.73611111111111,
                      "group_accuracy": 59.895833333333336,
                      "group_errors": 231,
                      "hand_pred_pct": 15.104166666666666,
                      "hand_to_other": 216,
                      "left_hits": 37,
                      "nll_group": 1.5653576200051784,
                      "nll_within": 0.6143110507768725,
                      "other_to_hand": 15,
                      "right_hits": 19,
                      "true_hand_direct": 78.125,
                      "within_auc": 84.60648148148148,
                      "within_blocked": 181,
                      "within_correct": 446,
                      "within_errors_saved": -80
                    },
                    "macro_f1_pct": 41.563281129029065,
                    "minimum_count_errors": 201,
                    "nll": 2.179668670782051,
                    "pairwise_auc": {
                      "0-1": 0.8663194444444444,
                      "0-2": 0.8723958333333334,
                      "0-3": 0.8260030864197531,
                      "1-2": 0.8306327160493827,
                      "1-3": 0.8057484567901234,
                      "2-3": 0.8258101851851852
                    },
                    "recall_pct": {
                      "0": 25.694444444444443,
                      "1": 13.194444444444445,
                      "2": 75.0,
                      "3": 70.13888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.8175297141761946,
                    "confusion": [
                      [
                        41,
                        8,
                        38,
                        57
                      ],
                      [
                        8,
                        24,
                        58,
                        54
                      ],
                      [
                        5,
                        3,
                        100,
                        36
                      ],
                      [
                        12,
                        2,
                        28,
                        102
                      ]
                    ],
                    "correct": 267,
                    "counts": [
                      66,
                      37,
                      224,
                      249
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 32.11805555555556,
                      "cross_errors_saved": -229,
                      "feet_tongue_direct": 76.04166666666667,
                      "group_accuracy": 60.24305555555556,
                      "group_errors": 229,
                      "hand_pred_pct": 17.881944444444443,
                      "hand_to_other": 207,
                      "left_hits": 41,
                      "nll_group": 1.434476228054465,
                      "nll_within": 0.6291829550368983,
                      "other_to_hand": 22,
                      "right_hits": 24,
                      "true_hand_direct": 78.47222222222223,
                      "within_auc": 84.26408179012346,
                      "within_blocked": 178,
                      "within_correct": 445,
                      "within_errors_saved": -80
                    },
                    "macro_f1_pct": 42.95579477442876,
                    "minimum_count_errors": 185,
                    "nll": 2.0636591830913633,
                    "pairwise_auc": {
                      "0-1": 0.8607253086419753,
                      "0-2": 0.8760609567901234,
                      "0-3": 0.828125,
                      "1-2": 0.8346836419753086,
                      "1-3": 0.7996238425925926,
                      "2-3": 0.8245563271604939
                    },
                    "recall_pct": {
                      "0": 28.47222222222222,
                      "1": 16.666666666666668,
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
                  "P": {
                    "brier": 0.8567787402007304,
                    "confusion": [
                      [
                        21,
                        5,
                        60,
                        58
                      ],
                      [
                        5,
                        16,
                        64,
                        59
                      ],
                      [
                        4,
                        2,
                        95,
                        43
                      ],
                      [
                        3,
                        0,
                        43,
                        98
                      ]
                    ],
                    "correct": 230,
                    "counts": [
                      33,
                      23,
                      262,
                      258
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 40.27777777777778,
                      "cross_errors_saved": -250,
                      "feet_tongue_direct": 68.40277777777777,
                      "group_accuracy": 56.59722222222222,
                      "group_errors": 250,
                      "hand_pred_pct": 9.722222222222221,
                      "hand_to_other": 241,
                      "left_hits": 21,
                      "nll_group": 1.655743896435047,
                      "nll_within": 0.5668406229226587,
                      "other_to_hand": 9,
                      "right_hits": 16,
                      "true_hand_direct": 80.90277777777777,
                      "within_auc": 83.84211033950618,
                      "within_blocked": 200,
                      "within_correct": 430,
                      "within_errors_saved": -96
                    },
                    "macro_f1_pct": 34.611184667037875,
                    "minimum_count_errors": 232,
                    "nll": 2.222584519357705,
                    "pairwise_auc": {
                      "0-1": 0.8805459104938271,
                      "0-2": 0.8962191358024691,
                      "0-3": 0.8425925925925926,
                      "1-2": 0.8403260030864198,
                      "1-3": 0.8013599537037037,
                      "2-3": 0.7962962962962963
                    },
                    "recall_pct": {
                      "0": 14.583333333333334,
                      "1": 11.11111111111111,
                      "2": 65.97222222222223,
                      "3": 68.05555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.7891936197614648,
                    "confusion": [
                      [
                        40,
                        8,
                        39,
                        57
                      ],
                      [
                        7,
                        29,
                        50,
                        58
                      ],
                      [
                        4,
                        5,
                        104,
                        31
                      ],
                      [
                        14,
                        2,
                        29,
                        99
                      ]
                    ],
                    "correct": 272,
                    "counts": [
                      65,
                      44,
                      222,
                      245
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 31.07638888888889,
                      "cross_errors_saved": -229,
                      "feet_tongue_direct": 76.38888888888889,
                      "group_accuracy": 60.24305555555556,
                      "group_errors": 229,
                      "hand_pred_pct": 18.92361111111111,
                      "hand_to_other": 204,
                      "left_hits": 40,
                      "nll_group": 1.3230428379432249,
                      "nll_within": 0.5871306738892148,
                      "other_to_hand": 25,
                      "right_hits": 29,
                      "true_hand_direct": 80.55555555555556,
                      "within_auc": 84.84519675925925,
                      "within_blocked": 180,
                      "within_correct": 452,
                      "within_errors_saved": -75
                    },
                    "macro_f1_pct": 44.214729953749284,
                    "minimum_count_errors": 179,
                    "nll": 1.9101735118324394,
                    "pairwise_auc": {
                      "0-1": 0.8711902006172839,
                      "0-2": 0.8907214506172839,
                      "0-3": 0.8271122685185185,
                      "1-2": 0.8399402006172839,
                      "1-3": 0.8097993827160493,
                      "2-3": 0.8257137345679012
                    },
                    "recall_pct": {
                      "0": 27.77777777777778,
                      "1": 20.13888888888889,
                      "2": 72.22222222222223,
                      "3": 68.75
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed8-outer6": {
                  "C": {
                    "brier": 0.4706140947286,
                    "confusion": [
                      [
                        128,
                        7,
                        8,
                        1
                      ],
                      [
                        30,
                        99,
                        6,
                        9
                      ],
                      [
                        46,
                        17,
                        76,
                        5
                      ],
                      [
                        38,
                        22,
                        4,
                        80
                      ]
                    ],
                    "correct": 383,
                    "counts": [
                      242,
                      145,
                      94,
                      95
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 17.1875,
                      "cross_errors_saved": -147,
                      "feet_tongue_direct": 89.58333333333333,
                      "group_accuracy": 74.47916666666667,
                      "group_errors": 147,
                      "hand_pred_pct": 67.1875,
                      "hand_to_other": 24,
                      "left_hits": 128,
                      "nll_group": 0.5504323591169766,
                      "nll_within": 0.32432991149843216,
                      "other_to_hand": 123,
                      "right_hits": 99,
                      "true_hand_direct": 84.02777777777777,
                      "within_auc": 94.55536265432099,
                      "within_blocked": 117,
                      "within_correct": 500,
                      "within_errors_saved": -46
                    },
                    "macro_f1_pct": 66.41112679075192,
                    "minimum_count_errors": 99,
                    "nll": 0.8747622706154089,
                    "pairwise_auc": {
                      "0-1": 0.9459394290123457,
                      "0-2": 0.8973765432098766,
                      "0-3": 0.9293981481481481,
                      "1-2": 0.9496045524691358,
                      "1-3": 0.8951099537037037,
                      "2-3": 0.9451678240740741
                    },
                    "recall_pct": {
                      "0": 88.88888888888889,
                      "1": 68.75,
                      "2": 52.77777777777778,
                      "3": 55.55555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Cw": {
                    "brier": 0.4655213385024799,
                    "confusion": [
                      [
                        121,
                        12,
                        11,
                        0
                      ],
                      [
                        20,
                        113,
                        3,
                        8
                      ],
                      [
                        35,
                        21,
                        84,
                        4
                      ],
                      [
                        38,
                        25,
                        12,
                        69
                      ]
                    ],
                    "correct": 387,
                    "counts": [
                      214,
                      171,
                      110,
                      81
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 16.84027777777778,
                      "cross_errors_saved": -141,
                      "feet_tongue_direct": 84.375,
                      "group_accuracy": 75.52083333333333,
                      "group_errors": 141,
                      "hand_pred_pct": 66.84027777777777,
                      "hand_to_other": 22,
                      "left_hits": 121,
                      "nll_group": 0.5320925403111254,
                      "nll_within": 0.3324448768152879,
                      "other_to_hand": 119,
                      "right_hits": 113,
                      "true_hand_direct": 86.45833333333333,
                      "within_auc": 94.43721064814815,
                      "within_blocked": 105,
                      "within_correct": 492,
                      "within_errors_saved": -48
                    },
                    "macro_f1_pct": 66.70471568148953,
                    "minimum_count_errors": 97,
                    "nll": 0.8645374171264133,
                    "pairwise_auc": {
                      "0-1": 0.9501832561728395,
                      "0-2": 0.9132426697530864,
                      "0-3": 0.9146412037037037,
                      "1-2": 0.9499903549382716,
                      "1-3": 0.8986304012345679,
                      "2-3": 0.9385609567901234
                    },
                    "recall_pct": {
                      "0": 84.02777777777777,
                      "1": 78.47222222222223,
                      "2": 58.333333333333336,
                      "3": 47.916666666666664
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.48388528954985943,
                    "confusion": [
                      [
                        132,
                        5,
                        6,
                        1
                      ],
                      [
                        30,
                        101,
                        5,
                        8
                      ],
                      [
                        48,
                        18,
                        74,
                        4
                      ],
                      [
                        46,
                        21,
                        5,
                        72
                      ]
                    ],
                    "correct": 379,
                    "counts": [
                      256,
                      145,
                      90,
                      85
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 19.618055555555557,
                      "cross_errors_saved": -153,
                      "feet_tongue_direct": 86.11111111111111,
                      "group_accuracy": 73.4375,
                      "group_errors": 153,
                      "hand_pred_pct": 69.61805555555556,
                      "hand_to_other": 20,
                      "left_hits": 132,
                      "nll_group": 0.5567190903411814,
                      "nll_within": 0.3377663547734533,
                      "other_to_hand": 133,
                      "right_hits": 101,
                      "true_hand_direct": 85.41666666666667,
                      "within_auc": 94.16232638888889,
                      "within_blocked": 115,
                      "within_correct": 494,
                      "within_errors_saved": -44
                    },
                    "macro_f1_pct": 65.50653827233964,
                    "minimum_count_errors": 113,
                    "nll": 0.8944854451146347,
                    "pairwise_auc": {
                      "0-1": 0.9439139660493827,
                      "0-2": 0.9025366512345679,
                      "0-3": 0.9198495370370371,
                      "1-2": 0.9442033179012346,
                      "1-3": 0.8885513117283951,
                      "2-3": 0.9393325617283951
                    },
                    "recall_pct": {
                      "0": 91.66666666666667,
                      "1": 70.13888888888889,
                      "2": 51.388888888888886,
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
                    "brier": 0.5532322810030461,
                    "confusion": [
                      [
                        130,
                        10,
                        4,
                        0
                      ],
                      [
                        23,
                        118,
                        2,
                        1
                      ],
                      [
                        59,
                        31,
                        53,
                        1
                      ],
                      [
                        59,
                        51,
                        6,
                        28
                      ]
                    ],
                    "correct": 329,
                    "counts": [
                      271,
                      210,
                      65,
                      30
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 33.50694444444444,
                      "cross_errors_saved": -207,
                      "feet_tongue_direct": 84.375,
                      "group_accuracy": 64.0625,
                      "group_errors": 207,
                      "hand_pred_pct": 83.50694444444444,
                      "hand_to_other": 7,
                      "left_hits": 130,
                      "nll_group": 0.6805033159843502,
                      "nll_within": 0.34945028861210287,
                      "other_to_hand": 200,
                      "right_hits": 118,
                      "true_hand_direct": 87.84722222222223,
                      "within_auc": 94.28288966049382,
                      "within_blocked": 167,
                      "within_correct": 496,
                      "within_errors_saved": -40
                    },
                    "macro_f1_pct": 53.05472011789113,
                    "minimum_count_errors": 193,
                    "nll": 1.0299536045964528,
                    "pairwise_auc": {
                      "0-1": 0.955054012345679,
                      "0-2": 0.8841628086419753,
                      "0-3": 0.8994020061728395,
                      "1-2": 0.9263599537037037,
                      "1-3": 0.9077932098765432,
                      "2-3": 0.9306037808641975
                    },
                    "recall_pct": {
                      "0": 90.27777777777777,
                      "1": 81.94444444444444,
                      "2": 36.80555555555556,
                      "3": 19.444444444444443
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.49879623942493784,
                    "confusion": [
                      [
                        122,
                        15,
                        6,
                        1
                      ],
                      [
                        15,
                        122,
                        1,
                        6
                      ],
                      [
                        46,
                        29,
                        66,
                        3
                      ],
                      [
                        40,
                        52,
                        8,
                        44
                      ]
                    ],
                    "correct": 354,
                    "counts": [
                      223,
                      218,
                      81,
                      54
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 26.5625,
                      "cross_errors_saved": -181,
                      "feet_tongue_direct": 85.06944444444444,
                      "group_accuracy": 68.57638888888889,
                      "group_errors": 181,
                      "hand_pred_pct": 76.5625,
                      "hand_to_other": 14,
                      "left_hits": 122,
                      "nll_group": 0.607261056476685,
                      "nll_within": 0.3198098714677834,
                      "other_to_hand": 167,
                      "right_hits": 122,
                      "true_hand_direct": 87.5,
                      "within_auc": 94.94116512345678,
                      "within_blocked": 143,
                      "within_correct": 497,
                      "within_errors_saved": -41
                    },
                    "macro_f1_pct": 59.249859913054095,
                    "minimum_count_errors": 153,
                    "nll": 0.9270709279444684,
                    "pairwise_auc": {
                      "0-1": 0.9582368827160493,
                      "0-2": 0.8955922067901234,
                      "0-3": 0.9287712191358025,
                      "1-2": 0.9370659722222222,
                      "1-3": 0.9036940586419753,
                      "2-3": 0.9405864197530864
                    },
                    "recall_pct": {
                      "0": 84.72222222222223,
                      "1": 84.72222222222223,
                      "2": 45.833333333333336,
                      "3": 30.555555555555557
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed8-outer7": {
                  "C": {
                    "brier": 0.419544620190331,
                    "confusion": [
                      [
                        77,
                        8,
                        21,
                        38
                      ],
                      [
                        2,
                        105,
                        6,
                        31
                      ],
                      [
                        5,
                        20,
                        86,
                        33
                      ],
                      [
                        0,
                        5,
                        11,
                        128
                      ]
                    ],
                    "correct": 396,
                    "counts": [
                      84,
                      138,
                      124,
                      230
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 11.458333333333334,
                      "cross_errors_saved": -126,
                      "feet_tongue_direct": 81.25,
                      "group_accuracy": 78.125,
                      "group_errors": 126,
                      "hand_pred_pct": 38.541666666666664,
                      "hand_to_other": 96,
                      "left_hits": 77,
                      "nll_group": 0.4487806984565715,
                      "nll_within": 0.3291758238053488,
                      "other_to_hand": 30,
                      "right_hits": 105,
                      "true_hand_direct": 90.625,
                      "within_auc": 94.76273148148148,
                      "within_blocked": 99,
                      "within_correct": 495,
                      "within_errors_saved": -54
                    },
                    "macro_f1_pct": 68.66006177352007,
                    "minimum_count_errors": 86,
                    "nll": 0.7779565222619202,
                    "pairwise_auc": {
                      "0-1": 0.9754533179012346,
                      "0-2": 0.923852237654321,
                      "0-3": 0.9751157407407407,
                      "1-2": 0.9377893518518519,
                      "1-3": 0.9617091049382716,
                      "2-3": 0.9198013117283951
                    },
                    "recall_pct": {
                      "0": 53.47222222222222,
                      "1": 72.91666666666667,
                      "2": 59.72222222222222,
                      "3": 88.88888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Cw": {
                    "brier": 0.4051937539381245,
                    "confusion": [
                      [
                        96,
                        7,
                        15,
                        26
                      ],
                      [
                        1,
                        115,
                        7,
                        21
                      ],
                      [
                        7,
                        31,
                        71,
                        35
                      ],
                      [
                        0,
                        8,
                        9,
                        127
                      ]
                    ],
                    "correct": 409,
                    "counts": [
                      104,
                      161,
                      102,
                      209
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.9930555555555554,
                      "cross_errors_saved": -115,
                      "feet_tongue_direct": 80.90277777777777,
                      "group_accuracy": 80.03472222222223,
                      "group_errors": 115,
                      "hand_pred_pct": 46.00694444444444,
                      "hand_to_other": 69,
                      "left_hits": 96,
                      "nll_group": 0.42515159864935304,
                      "nll_within": 0.3360940491569082,
                      "other_to_hand": 46,
                      "right_hits": 115,
                      "true_hand_direct": 90.625,
                      "within_auc": 95.07378472222223,
                      "within_blocked": 85,
                      "within_correct": 494,
                      "within_errors_saved": -52
                    },
                    "macro_f1_pct": 70.62686059025475,
                    "minimum_count_errors": 82,
                    "nll": 0.7612456478062614,
                    "pairwise_auc": {
                      "0-1": 0.9755497685185185,
                      "0-2": 0.9306037808641975,
                      "0-3": 0.9767071759259259,
                      "1-2": 0.9310378086419753,
                      "1-3": 0.9626736111111112,
                      "2-3": 0.9259259259259259
                    },
                    "recall_pct": {
                      "0": 66.66666666666667,
                      "1": 79.86111111111111,
                      "2": 49.30555555555556,
                      "3": 88.19444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.413070750095662,
                    "confusion": [
                      [
                        87,
                        5,
                        16,
                        36
                      ],
                      [
                        4,
                        108,
                        8,
                        24
                      ],
                      [
                        11,
                        26,
                        74,
                        33
                      ],
                      [
                        1,
                        7,
                        9,
                        127
                      ]
                    ],
                    "correct": 396,
                    "counts": [
                      103,
                      146,
                      107,
                      220
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 6.770833333333333,
                      "cross_errors_saved": -129,
                      "feet_tongue_direct": 82.29166666666667,
                      "group_accuracy": 77.60416666666667,
                      "group_errors": 129,
                      "hand_pred_pct": 43.229166666666664,
                      "hand_to_other": 84,
                      "left_hits": 87,
                      "nll_group": 0.4428279110368564,
                      "nll_within": 0.3289375663926828,
                      "other_to_hand": 45,
                      "right_hits": 108,
                      "true_hand_direct": 92.01388888888889,
                      "within_auc": 95.09307484567901,
                      "within_blocked": 106,
                      "within_correct": 502,
                      "within_errors_saved": -51
                    },
                    "macro_f1_pct": 68.41811648918971,
                    "minimum_count_errors": 78,
                    "nll": 0.7717654774295393,
                    "pairwise_auc": {
                      "0-1": 0.9755015432098766,
                      "0-2": 0.9201871141975309,
                      "0-3": 0.9724151234567902,
                      "1-2": 0.9390914351851852,
                      "1-3": 0.9620466820987654,
                      "2-3": 0.9263599537037037
                    },
                    "recall_pct": {
                      "0": 60.416666666666664,
                      "1": 75.0,
                      "2": 51.388888888888886,
                      "3": 88.19444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.37057968831769156,
                    "confusion": [
                      [
                        107,
                        6,
                        10,
                        21
                      ],
                      [
                        1,
                        114,
                        4,
                        25
                      ],
                      [
                        5,
                        32,
                        78,
                        29
                      ],
                      [
                        1,
                        5,
                        5,
                        133
                      ]
                    ],
                    "correct": 432,
                    "counts": [
                      114,
                      157,
                      97,
                      208
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.951388888888889,
                      "cross_errors_saved": -103,
                      "feet_tongue_direct": 84.72222222222223,
                      "group_accuracy": 82.11805555555556,
                      "group_errors": 103,
                      "hand_pred_pct": 47.048611111111114,
                      "hand_to_other": 60,
                      "left_hits": 107,
                      "nll_group": 0.41192672146600373,
                      "nll_within": 0.2786945370723426,
                      "other_to_hand": 43,
                      "right_hits": 114,
                      "true_hand_direct": 93.75,
                      "within_auc": 96.80266203703704,
                      "within_blocked": 82,
                      "within_correct": 514,
                      "within_errors_saved": -41
                    },
                    "macro_f1_pct": 74.74792925359243,
                    "minimum_count_errors": 77,
                    "nll": 0.6906212585383463,
                    "pairwise_auc": {
                      "0-1": 0.9847125771604939,
                      "0-2": 0.9405381944444444,
                      "0-3": 0.9782986111111112,
                      "1-2": 0.9416473765432098,
                      "1-3": 0.9709201388888888,
                      "2-3": 0.9513406635802469
                    },
                    "recall_pct": {
                      "0": 74.30555555555556,
                      "1": 79.16666666666667,
                      "2": 54.166666666666664,
                      "3": 92.36111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.40855211506136335,
                    "confusion": [
                      [
                        79,
                        10,
                        19,
                        36
                      ],
                      [
                        1,
                        111,
                        6,
                        26
                      ],
                      [
                        4,
                        28,
                        79,
                        33
                      ],
                      [
                        0,
                        4,
                        7,
                        133
                      ]
                    ],
                    "correct": 402,
                    "counts": [
                      84,
                      153,
                      111,
                      228
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 8.854166666666666,
                      "cross_errors_saved": -123,
                      "feet_tongue_direct": 83.68055555555556,
                      "group_accuracy": 78.64583333333333,
                      "group_errors": 123,
                      "hand_pred_pct": 41.145833333333336,
                      "hand_to_other": 87,
                      "left_hits": 79,
                      "nll_group": 0.4475664586316673,
                      "nll_within": 0.31430093349419086,
                      "other_to_hand": 36,
                      "right_hits": 111,
                      "true_hand_direct": 89.23611111111111,
                      "within_auc": 96.05999228395062,
                      "within_blocked": 96,
                      "within_correct": 498,
                      "within_errors_saved": -51
                    },
                    "macro_f1_pct": 69.37797025483034,
                    "minimum_count_errors": 93,
                    "nll": 0.7618673921258581,
                    "pairwise_auc": {
                      "0-1": 0.9756944444444444,
                      "0-2": 0.9327739197530864,
                      "0-3": 0.9749228395061729,
                      "1-2": 0.9403935185185185,
                      "1-3": 0.9639756944444444,
                      "2-3": 0.9455054012345679
                    },
                    "recall_pct": {
                      "0": 54.861111111111114,
                      "1": 77.08333333333333,
                      "2": 54.861111111111114,
                      "3": 92.36111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed8-outer8": {
                  "C": {
                    "brier": 0.5096673390896129,
                    "confusion": [
                      [
                        88,
                        46,
                        8,
                        2
                      ],
                      [
                        2,
                        85,
                        36,
                        21
                      ],
                      [
                        8,
                        22,
                        90,
                        24
                      ],
                      [
                        3,
                        3,
                        16,
                        122
                      ]
                    ],
                    "correct": 385,
                    "counts": [
                      101,
                      156,
                      150,
                      169
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.381944444444445,
                      "cross_errors_saved": -103,
                      "feet_tongue_direct": 82.98611111111111,
                      "group_accuracy": 82.11805555555556,
                      "group_errors": 103,
                      "hand_pred_pct": 44.61805555555556,
                      "hand_to_other": 67,
                      "left_hits": 88,
                      "nll_group": 0.6310606612542338,
                      "nll_within": 0.5452126511913905,
                      "other_to_hand": 36,
                      "right_hits": 85,
                      "true_hand_direct": 76.04166666666667,
                      "within_auc": 90.2174961419753,
                      "within_blocked": 73,
                      "within_correct": 458,
                      "within_errors_saved": -88
                    },
                    "macro_f1_pct": 66.92079068048945,
                    "minimum_count_errors": 43,
                    "nll": 1.1762733124456244,
                    "pairwise_auc": {
                      "0-1": 0.8960744598765432,
                      "0-2": 0.9618055555555556,
                      "0-3": 0.9946952160493827,
                      "1-2": 0.8194444444444444,
                      "1-3": 0.9435763888888888,
                      "2-3": 0.9082754629629629
                    },
                    "recall_pct": {
                      "0": 61.111111111111114,
                      "1": 59.02777777777778,
                      "2": 62.5,
                      "3": 84.72222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Cw": {
                    "brier": 0.5254993957984961,
                    "confusion": [
                      [
                        96,
                        39,
                        8,
                        1
                      ],
                      [
                        2,
                        80,
                        45,
                        17
                      ],
                      [
                        10,
                        19,
                        89,
                        26
                      ],
                      [
                        3,
                        2,
                        20,
                        119
                      ]
                    ],
                    "correct": 384,
                    "counts": [
                      111,
                      140,
                      162,
                      163
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 6.423611111111111,
                      "cross_errors_saved": -105,
                      "feet_tongue_direct": 80.20833333333333,
                      "group_accuracy": 81.77083333333333,
                      "group_errors": 105,
                      "hand_pred_pct": 43.576388888888886,
                      "hand_to_other": 71,
                      "left_hits": 96,
                      "nll_group": 0.6544677859213676,
                      "nll_within": 0.5693206878865701,
                      "other_to_hand": 34,
                      "right_hits": 80,
                      "true_hand_direct": 78.47222222222223,
                      "within_auc": 88.81172839506173,
                      "within_blocked": 73,
                      "within_correct": 457,
                      "within_errors_saved": -87
                    },
                    "macro_f1_pct": 66.83162760600563,
                    "minimum_count_errors": 37,
                    "nll": 1.2237884738079376,
                    "pairwise_auc": {
                      "0-1": 0.8989679783950617,
                      "0-2": 0.9636863425925926,
                      "0-3": 0.9948398919753086,
                      "1-2": 0.8050733024691358,
                      "1-3": 0.9468074845679012,
                      "2-3": 0.8772665895061729
                    },
                    "recall_pct": {
                      "0": 66.66666666666667,
                      "1": 55.55555555555556,
                      "2": 61.80555555555556,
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
                    "brier": 0.5130459960091689,
                    "confusion": [
                      [
                        81,
                        54,
                        7,
                        2
                      ],
                      [
                        2,
                        92,
                        32,
                        18
                      ],
                      [
                        8,
                        25,
                        89,
                        22
                      ],
                      [
                        3,
                        4,
                        20,
                        117
                      ]
                    ],
                    "correct": 379,
                    "counts": [
                      94,
                      175,
                      148,
                      159
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.298611111111111,
                      "cross_errors_saved": -99,
                      "feet_tongue_direct": 81.94444444444444,
                      "group_accuracy": 82.8125,
                      "group_errors": 99,
                      "hand_pred_pct": 46.701388888888886,
                      "hand_to_other": 59,
                      "left_hits": 81,
                      "nll_group": 0.5738456094395574,
                      "nll_within": 0.5598842949867184,
                      "other_to_hand": 40,
                      "right_hits": 92,
                      "true_hand_direct": 75.69444444444444,
                      "within_auc": 90.75520833333333,
                      "within_blocked": 75,
                      "within_correct": 454,
                      "within_errors_saved": -98
                    },
                    "macro_f1_pct": 65.98352613908041,
                    "minimum_count_errors": 50,
                    "nll": 1.1337299044262759,
                    "pairwise_auc": {
                      "0-1": 0.912085262345679,
                      "0-2": 0.9645061728395061,
                      "0-3": 0.9958043981481481,
                      "1-2": 0.8229166666666666,
                      "1-3": 0.9427083333333334,
                      "2-3": 0.9030189043209876
                    },
                    "recall_pct": {
                      "0": 56.25,
                      "1": 63.888888888888886,
                      "2": 61.80555555555556,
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
                    "brier": 0.4670402848946906,
                    "confusion": [
                      [
                        96,
                        41,
                        6,
                        1
                      ],
                      [
                        3,
                        87,
                        43,
                        11
                      ],
                      [
                        9,
                        24,
                        95,
                        16
                      ],
                      [
                        7,
                        3,
                        16,
                        118
                      ]
                    ],
                    "correct": 396,
                    "counts": [
                      115,
                      155,
                      160,
                      146
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.125,
                      "cross_errors_saved": -104,
                      "feet_tongue_direct": 87.5,
                      "group_accuracy": 81.94444444444444,
                      "group_errors": 104,
                      "hand_pred_pct": 46.875,
                      "hand_to_other": 61,
                      "left_hits": 96,
                      "nll_group": 0.5252781959311784,
                      "nll_within": 0.46614604517290015,
                      "other_to_hand": 43,
                      "right_hits": 87,
                      "true_hand_direct": 80.55555555555556,
                      "within_auc": 92.01147762345678,
                      "within_blocked": 88,
                      "within_correct": 484,
                      "within_errors_saved": -76
                    },
                    "macro_f1_pct": 69.05114110230302,
                    "minimum_count_errors": 29,
                    "nll": 0.9914242411040785,
                    "pairwise_auc": {
                      "0-1": 0.9165702160493827,
                      "0-2": 0.9679783950617284,
                      "0-3": 0.9954668209876543,
                      "1-2": 0.843701774691358,
                      "1-3": 0.9512924382716049,
                      "2-3": 0.9236593364197531
                    },
                    "recall_pct": {
                      "0": 66.66666666666667,
                      "1": 60.416666666666664,
                      "2": 65.97222222222223,
                      "3": 81.94444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.5123450632835487,
                    "confusion": [
                      [
                        88,
                        50,
                        5,
                        1
                      ],
                      [
                        2,
                        90,
                        35,
                        17
                      ],
                      [
                        9,
                        26,
                        86,
                        23
                      ],
                      [
                        6,
                        4,
                        18,
                        116
                      ]
                    ],
                    "correct": 380,
                    "counts": [
                      105,
                      170,
                      144,
                      157
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.2569444444444446,
                      "cross_errors_saved": -103,
                      "feet_tongue_direct": 83.33333333333333,
                      "group_accuracy": 82.11805555555556,
                      "group_errors": 103,
                      "hand_pred_pct": 47.74305555555556,
                      "hand_to_other": 58,
                      "left_hits": 88,
                      "nll_group": 0.5417648510008584,
                      "nll_within": 0.5620031474162913,
                      "other_to_hand": 45,
                      "right_hits": 90,
                      "true_hand_direct": 77.77777777777777,
                      "within_auc": 90.8154899691358,
                      "within_blocked": 84,
                      "within_correct": 464,
                      "within_errors_saved": -93
                    },
                    "macro_f1_pct": 66.20155146759528,
                    "minimum_count_errors": 39,
                    "nll": 1.1037679984171498,
                    "pairwise_auc": {
                      "0-1": 0.9122781635802469,
                      "0-2": 0.9656635802469136,
                      "0-3": 0.9968171296296297,
                      "1-2": 0.8443769290123457,
                      "1-3": 0.9493152006172839,
                      "2-3": 0.9040316358024691
                    },
                    "recall_pct": {
                      "0": 61.111111111111114,
                      "1": 62.5,
                      "2": 59.72222222222222,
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
                "seed9-outer0": {
                  "C": {
                    "brier": 0.5065987183033503,
                    "confusion": [
                      [
                        91,
                        14,
                        28,
                        11
                      ],
                      [
                        45,
                        82,
                        11,
                        6
                      ],
                      [
                        5,
                        8,
                        106,
                        25
                      ],
                      [
                        7,
                        2,
                        47,
                        88
                      ]
                    ],
                    "correct": 367,
                    "counts": [
                      148,
                      106,
                      192,
                      130
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.902777777777778,
                      "cross_errors_saved": -78,
                      "feet_tongue_direct": 72.56944444444444,
                      "group_accuracy": 86.45833333333333,
                      "group_errors": 78,
                      "hand_pred_pct": 44.09722222222222,
                      "hand_to_other": 56,
                      "left_hits": 91,
                      "nll_group": 0.3387457852949837,
                      "nll_within": 0.5697179407857758,
                      "other_to_hand": 22,
                      "right_hits": 82,
                      "true_hand_direct": 74.30555555555556,
                      "within_auc": 80.64477237654322,
                      "within_blocked": 56,
                      "within_correct": 423,
                      "within_errors_saved": -131
                    },
                    "macro_f1_pct": 63.81439546521539,
                    "minimum_count_errors": 52,
                    "nll": 0.9084637260807595,
                    "pairwise_auc": {
                      "0-1": 0.826195987654321,
                      "0-2": 0.9475308641975309,
                      "0-3": 0.9378858024691358,
                      "1-2": 0.9505690586419753,
                      "1-3": 0.9737654320987654,
                      "2-3": 0.7866994598765432
                    },
                    "recall_pct": {
                      "0": 63.19444444444444,
                      "1": 56.94444444444444,
                      "2": 73.61111111111111,
                      "3": 61.111111111111114
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Cw": {
                    "brier": 0.567469438319938,
                    "confusion": [
                      [
                        83,
                        10,
                        46,
                        5
                      ],
                      [
                        54,
                        57,
                        28,
                        5
                      ],
                      [
                        4,
                        3,
                        117,
                        20
                      ],
                      [
                        5,
                        1,
                        73,
                        65
                      ]
                    ],
                    "correct": 322,
                    "counts": [
                      146,
                      71,
                      264,
                      95
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 12.32638888888889,
                      "cross_errors_saved": -97,
                      "feet_tongue_direct": 66.31944444444444,
                      "group_accuracy": 83.15972222222223,
                      "group_errors": 97,
                      "hand_pred_pct": 37.673611111111114,
                      "hand_to_other": 84,
                      "left_hits": 83,
                      "nll_group": 0.3609067572275953,
                      "nll_within": 0.634762236379332,
                      "other_to_hand": 13,
                      "right_hits": 57,
                      "true_hand_direct": 68.40277777777777,
                      "within_auc": 79.43190586419753,
                      "within_blocked": 66,
                      "within_correct": 388,
                      "within_errors_saved": -157
                    },
                    "macro_f1_pct": 55.50272043502487,
                    "minimum_count_errors": 122,
                    "nll": 0.9956689936069273,
                    "pairwise_auc": {
                      "0-1": 0.8098476080246914,
                      "0-2": 0.9452160493827161,
                      "0-3": 0.9409722222222222,
                      "1-2": 0.9582851080246914,
                      "1-3": 0.9748263888888888,
                      "2-3": 0.7787905092592593
                    },
                    "recall_pct": {
                      "0": 57.638888888888886,
                      "1": 39.583333333333336,
                      "2": 81.25,
                      "3": 45.138888888888886
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.5448501103595892,
                    "confusion": [
                      [
                        91,
                        5,
                        40,
                        8
                      ],
                      [
                        56,
                        63,
                        21,
                        4
                      ],
                      [
                        4,
                        2,
                        114,
                        24
                      ],
                      [
                        6,
                        1,
                        69,
                        68
                      ]
                    ],
                    "correct": 336,
                    "counts": [
                      157,
                      71,
                      244,
                      104
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 10.416666666666666,
                      "cross_errors_saved": -86,
                      "feet_tongue_direct": 66.66666666666667,
                      "group_accuracy": 85.06944444444444,
                      "group_errors": 86,
                      "hand_pred_pct": 39.583333333333336,
                      "hand_to_other": 73,
                      "left_hits": 91,
                      "nll_group": 0.3439968187429817,
                      "nll_within": 0.6147190823436346,
                      "other_to_hand": 13,
                      "right_hits": 63,
                      "true_hand_direct": 70.48611111111111,
                      "within_auc": 80.50250771604938,
                      "within_blocked": 59,
                      "within_correct": 395,
                      "within_errors_saved": -154
                    },
                    "macro_f1_pct": 58.16784092930449,
                    "minimum_count_errors": 113,
                    "nll": 0.9587159010866162,
                    "pairwise_auc": {
                      "0-1": 0.8247010030864198,
                      "0-2": 0.9536072530864198,
                      "0-3": 0.9392843364197531,
                      "1-2": 0.9656153549382716,
                      "1-3": 0.9760320216049383,
                      "2-3": 0.7853491512345679
                    },
                    "recall_pct": {
                      "0": 63.19444444444444,
                      "1": 43.75,
                      "2": 79.16666666666667,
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
                    "brier": 0.4634094025338824,
                    "confusion": [
                      [
                        106,
                        25,
                        12,
                        1
                      ],
                      [
                        28,
                        111,
                        5,
                        0
                      ],
                      [
                        11,
                        13,
                        97,
                        23
                      ],
                      [
                        14,
                        3,
                        51,
                        76
                      ]
                    ],
                    "correct": 390,
                    "counts": [
                      159,
                      152,
                      165,
                      100
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.9930555555555554,
                      "cross_errors_saved": -59,
                      "feet_tongue_direct": 71.18055555555556,
                      "group_accuracy": 89.75694444444444,
                      "group_errors": 59,
                      "hand_pred_pct": 53.99305555555556,
                      "hand_to_other": 18,
                      "left_hits": 106,
                      "nll_group": 0.3250092509463878,
                      "nll_within": 0.5380873723768177,
                      "other_to_hand": 41,
                      "right_hits": 111,
                      "true_hand_direct": 80.20833333333333,
                      "within_auc": 83.95061728395062,
                      "within_blocked": 46,
                      "within_correct": 436,
                      "within_errors_saved": -127
                    },
                    "macro_f1_pct": 67.51131254697967,
                    "minimum_count_errors": 44,
                    "nll": 0.8630966233232056,
                    "pairwise_auc": {
                      "0-1": 0.8915412808641975,
                      "0-2": 0.9600694444444444,
                      "0-3": 0.9477719907407407,
                      "1-2": 0.9605999228395061,
                      "1-3": 0.9710648148148148,
                      "2-3": 0.7874710648148148
                    },
                    "recall_pct": {
                      "0": 73.61111111111111,
                      "1": 77.08333333333333,
                      "2": 67.36111111111111,
                      "3": 52.77777777777778
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.4997030504641362,
                    "confusion": [
                      [
                        90,
                        17,
                        32,
                        5
                      ],
                      [
                        39,
                        88,
                        12,
                        5
                      ],
                      [
                        5,
                        6,
                        111,
                        22
                      ],
                      [
                        14,
                        2,
                        55,
                        73
                      ]
                    ],
                    "correct": 362,
                    "counts": [
                      148,
                      113,
                      210,
                      105
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.6875,
                      "cross_errors_saved": -81,
                      "feet_tongue_direct": 71.18055555555556,
                      "group_accuracy": 85.9375,
                      "group_errors": 81,
                      "hand_pred_pct": 45.3125,
                      "hand_to_other": 54,
                      "left_hits": 90,
                      "nll_group": 0.3242813670946273,
                      "nll_within": 0.580017729895238,
                      "other_to_hand": 27,
                      "right_hits": 88,
                      "true_hand_direct": 75.69444444444444,
                      "within_auc": 82.04089506172839,
                      "within_blocked": 61,
                      "within_correct": 423,
                      "within_errors_saved": -133
                    },
                    "macro_f1_pct": 62.8681821120505,
                    "minimum_count_errors": 70,
                    "nll": 0.9042990969898652,
                    "pairwise_auc": {
                      "0-1": 0.8537808641975309,
                      "0-2": 0.9484953703703703,
                      "0-3": 0.9445891203703703,
                      "1-2": 0.960985725308642,
                      "1-3": 0.9689429012345679,
                      "2-3": 0.7870370370370371
                    },
                    "recall_pct": {
                      "0": 62.5,
                      "1": 61.111111111111114,
                      "2": 77.08333333333333,
                      "3": 50.69444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed9-outer1": {
                  "C": {
                    "brier": 0.6545510802702361,
                    "confusion": [
                      [
                        32,
                        14,
                        57,
                        41
                      ],
                      [
                        12,
                        50,
                        45,
                        37
                      ],
                      [
                        9,
                        11,
                        93,
                        31
                      ],
                      [
                        9,
                        22,
                        24,
                        89
                      ]
                    ],
                    "correct": 264,
                    "counts": [
                      62,
                      97,
                      219,
                      198
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 22.395833333333332,
                      "cross_errors_saved": -231,
                      "feet_tongue_direct": 75.0,
                      "group_accuracy": 59.895833333333336,
                      "group_errors": 231,
                      "hand_pred_pct": 27.604166666666668,
                      "hand_to_other": 180,
                      "left_hits": 32,
                      "nll_group": 0.6920779421853478,
                      "nll_within": 0.5420563929960652,
                      "other_to_hand": 51,
                      "right_hits": 50,
                      "true_hand_direct": 71.52777777777777,
                      "within_auc": 80.41087962962963,
                      "within_blocked": 158,
                      "within_correct": 422,
                      "within_errors_saved": -81
                    },
                    "macro_f1_pct": 43.96204753646927,
                    "minimum_count_errors": 129,
                    "nll": 1.2341343351814131,
                    "pairwise_auc": {
                      "0-1": 0.7644675925925926,
                      "0-2": 0.7534239969135802,
                      "0-3": 0.7661072530864198,
                      "1-2": 0.8019868827160493,
                      "1-3": 0.7487943672839507,
                      "2-3": 0.84375
                    },
                    "recall_pct": {
                      "0": 22.22222222222222,
                      "1": 34.72222222222222,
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
                  "Cw": {
                    "brier": 0.6594165688169669,
                    "confusion": [
                      [
                        36,
                        19,
                        42,
                        47
                      ],
                      [
                        9,
                        59,
                        35,
                        41
                      ],
                      [
                        10,
                        18,
                        84,
                        32
                      ],
                      [
                        9,
                        27,
                        19,
                        89
                      ]
                    ],
                    "correct": 268,
                    "counts": [
                      64,
                      123,
                      180,
                      209
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 17.53472222222222,
                      "cross_errors_saved": -229,
                      "feet_tongue_direct": 75.0,
                      "group_accuracy": 60.24305555555556,
                      "group_errors": 229,
                      "hand_pred_pct": 32.46527777777778,
                      "hand_to_other": 165,
                      "left_hits": 36,
                      "nll_group": 0.6773387613787024,
                      "nll_within": 0.5663275465941828,
                      "other_to_hand": 64,
                      "right_hits": 59,
                      "true_hand_direct": 70.13888888888889,
                      "within_auc": 78.60001929012346,
                      "within_blocked": 150,
                      "within_correct": 418,
                      "within_errors_saved": -79
                    },
                    "macro_f1_pct": 45.27173055000346,
                    "minimum_count_errors": 101,
                    "nll": 1.243666307972885,
                    "pairwise_auc": {
                      "0-1": 0.7424768518518519,
                      "0-2": 0.7537615740740741,
                      "0-3": 0.7707368827160493,
                      "1-2": 0.7769579475308642,
                      "1-3": 0.7362075617283951,
                      "2-3": 0.8295235339506173
                    },
                    "recall_pct": {
                      "0": 25.0,
                      "1": 40.97222222222222,
                      "2": 58.333333333333336,
                      "3": 61.80555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.6548015137446063,
                    "confusion": [
                      [
                        32,
                        21,
                        51,
                        40
                      ],
                      [
                        10,
                        55,
                        35,
                        44
                      ],
                      [
                        7,
                        11,
                        90,
                        36
                      ],
                      [
                        8,
                        26,
                        19,
                        91
                      ]
                    ],
                    "correct": 268,
                    "counts": [
                      57,
                      113,
                      195,
                      211
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 20.48611111111111,
                      "cross_errors_saved": -222,
                      "feet_tongue_direct": 75.34722222222223,
                      "group_accuracy": 61.458333333333336,
                      "group_errors": 222,
                      "hand_pred_pct": 29.51388888888889,
                      "hand_to_other": 170,
                      "left_hits": 32,
                      "nll_group": 0.6809229446626985,
                      "nll_within": 0.5552874182335278,
                      "other_to_hand": 52,
                      "right_hits": 55,
                      "true_hand_direct": 70.13888888888889,
                      "within_auc": 79.78877314814815,
                      "within_blocked": 151,
                      "within_correct": 419,
                      "within_errors_saved": -86
                    },
                    "macro_f1_pct": 44.75182580167004,
                    "minimum_count_errors": 118,
                    "nll": 1.2362103628962262,
                    "pairwise_auc": {
                      "0-1": 0.7567997685185185,
                      "0-2": 0.7565586419753086,
                      "0-3": 0.7573302469135802,
                      "1-2": 0.8055073302469136,
                      "1-3": 0.7522183641975309,
                      "2-3": 0.8389756944444444
                    },
                    "recall_pct": {
                      "0": 22.22222222222222,
                      "1": 38.19444444444444,
                      "2": 62.5,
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
                    "brier": 0.6983836896974626,
                    "confusion": [
                      [
                        26,
                        11,
                        66,
                        41
                      ],
                      [
                        3,
                        41,
                        54,
                        46
                      ],
                      [
                        5,
                        10,
                        101,
                        28
                      ],
                      [
                        16,
                        18,
                        28,
                        82
                      ]
                    ],
                    "correct": 250,
                    "counts": [
                      50,
                      80,
                      249,
                      197
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 27.430555555555557,
                      "cross_errors_saved": -256,
                      "feet_tongue_direct": 73.95833333333333,
                      "group_accuracy": 55.55555555555556,
                      "group_errors": 256,
                      "hand_pred_pct": 22.569444444444443,
                      "hand_to_other": 207,
                      "left_hits": 26,
                      "nll_group": 0.7422085549311517,
                      "nll_within": 0.5686614486075325,
                      "other_to_hand": 49,
                      "right_hits": 41,
                      "true_hand_direct": 64.23611111111111,
                      "within_auc": 78.10088734567901,
                      "within_blocked": 148,
                      "within_correct": 398,
                      "within_errors_saved": -70
                    },
                    "macro_f1_pct": 40.726149826214844,
                    "minimum_count_errors": 158,
                    "nll": 1.3108700035386844,
                    "pairwise_auc": {
                      "0-1": 0.7374614197530864,
                      "0-2": 0.7074170524691358,
                      "0-3": 0.6326678240740741,
                      "1-2": 0.7682773919753086,
                      "1-3": 0.6996527777777778,
                      "2-3": 0.8245563271604939
                    },
                    "recall_pct": {
                      "0": 18.055555555555557,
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
                  },
                  "W": {
                    "brier": 0.6602710307943452,
                    "confusion": [
                      [
                        30,
                        13,
                        54,
                        47
                      ],
                      [
                        12,
                        43,
                        39,
                        50
                      ],
                      [
                        4,
                        9,
                        101,
                        30
                      ],
                      [
                        11,
                        17,
                        22,
                        94
                      ]
                    ],
                    "correct": 268,
                    "counts": [
                      57,
                      82,
                      216,
                      221
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 25.868055555555557,
                      "cross_errors_saved": -231,
                      "feet_tongue_direct": 76.04166666666667,
                      "group_accuracy": 59.895833333333336,
                      "group_errors": 231,
                      "hand_pred_pct": 24.131944444444443,
                      "hand_to_other": 190,
                      "left_hits": 30,
                      "nll_group": 0.6974386068504186,
                      "nll_within": 0.5311479263611439,
                      "other_to_hand": 41,
                      "right_hits": 43,
                      "true_hand_direct": 70.83333333333333,
                      "within_auc": 81.41155478395062,
                      "within_blocked": 155,
                      "within_correct": 423,
                      "within_errors_saved": -77
                    },
                    "macro_f1_pct": 43.880451009992264,
                    "minimum_count_errors": 149,
                    "nll": 1.2285865332115629,
                    "pairwise_auc": {
                      "0-1": 0.7824074074074074,
                      "0-2": 0.7627314814814815,
                      "0-3": 0.7437789351851852,
                      "1-2": 0.7995756172839507,
                      "1-3": 0.7455150462962963,
                      "2-3": 0.8458236882716049
                    },
                    "recall_pct": {
                      "0": 20.833333333333332,
                      "1": 29.86111111111111,
                      "2": 70.13888888888889,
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
                "seed9-outer2": {
                  "C": {
                    "brier": 0.335885088478634,
                    "confusion": [
                      [
                        131,
                        3,
                        2,
                        8
                      ],
                      [
                        44,
                        83,
                        13,
                        4
                      ],
                      [
                        15,
                        3,
                        120,
                        6
                      ],
                      [
                        12,
                        7,
                        13,
                        112
                      ]
                    ],
                    "correct": 446,
                    "counts": [
                      202,
                      96,
                      148,
                      130
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.7361111111111112,
                      "cross_errors_saved": -64,
                      "feet_tongue_direct": 92.01388888888889,
                      "group_accuracy": 88.88888888888889,
                      "group_errors": 64,
                      "hand_pred_pct": 51.736111111111114,
                      "hand_to_other": 27,
                      "left_hits": 131,
                      "nll_group": 0.32284920871986816,
                      "nll_within": 0.31656618050346275,
                      "other_to_hand": 37,
                      "right_hits": 83,
                      "true_hand_direct": 80.20833333333333,
                      "within_auc": 95.44270833333333,
                      "within_blocked": 50,
                      "within_correct": 496,
                      "within_errors_saved": -66
                    },
                    "macro_f1_pct": 77.20820391467596,
                    "minimum_count_errors": 62,
                    "nll": 0.639415389223331,
                    "pairwise_auc": {
                      "0-1": 0.9363908179012346,
                      "0-2": 0.9741512345679012,
                      "0-3": 0.9708719135802469,
                      "1-2": 0.9733796296296297,
                      "1-3": 0.9745370370370371,
                      "2-3": 0.9724633487654321
                    },
                    "recall_pct": {
                      "0": 90.97222222222223,
                      "1": 57.638888888888886,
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
                  "Cw": {
                    "brier": 0.3507240545766599,
                    "confusion": [
                      [
                        131,
                        2,
                        6,
                        5
                      ],
                      [
                        53,
                        68,
                        15,
                        8
                      ],
                      [
                        14,
                        3,
                        119,
                        8
                      ],
                      [
                        11,
                        4,
                        10,
                        119
                      ]
                    ],
                    "correct": 437,
                    "counts": [
                      209,
                      77,
                      150,
                      140
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.3472222222222222,
                      "cross_errors_saved": -66,
                      "feet_tongue_direct": 91.66666666666667,
                      "group_accuracy": 88.54166666666667,
                      "group_errors": 66,
                      "hand_pred_pct": 49.65277777777778,
                      "hand_to_other": 34,
                      "left_hits": 131,
                      "nll_group": 0.3251966778878018,
                      "nll_within": 0.33750967653524416,
                      "other_to_hand": 32,
                      "right_hits": 68,
                      "true_hand_direct": 77.77777777777777,
                      "within_auc": 95.64766589506173,
                      "within_blocked": 51,
                      "within_correct": 488,
                      "within_errors_saved": -73
                    },
                    "macro_f1_pct": 75.12865564126386,
                    "minimum_count_errors": 71,
                    "nll": 0.662706354423046,
                    "pairwise_auc": {
                      "0-1": 0.9386574074074074,
                      "0-2": 0.98046875,
                      "0-3": 0.9778645833333334,
                      "1-2": 0.9727527006172839,
                      "1-3": 0.9729938271604939,
                      "2-3": 0.9742959104938271
                    },
                    "recall_pct": {
                      "0": 90.97222222222223,
                      "1": 47.22222222222222,
                      "2": 82.63888888888889,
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
                    "brier": 0.3305149944624597,
                    "confusion": [
                      [
                        127,
                        7,
                        6,
                        4
                      ],
                      [
                        32,
                        88,
                        20,
                        4
                      ],
                      [
                        16,
                        5,
                        118,
                        5
                      ],
                      [
                        12,
                        8,
                        11,
                        113
                      ]
                    ],
                    "correct": 446,
                    "counts": [
                      187,
                      108,
                      155,
                      126
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.2152777777777777,
                      "cross_errors_saved": -75,
                      "feet_tongue_direct": 92.70833333333333,
                      "group_accuracy": 86.97916666666667,
                      "group_errors": 75,
                      "hand_pred_pct": 51.21527777777778,
                      "hand_to_other": 34,
                      "left_hits": 127,
                      "nll_group": 0.3304202901885738,
                      "nll_within": 0.29947423180102944,
                      "other_to_hand": 41,
                      "right_hits": 88,
                      "true_hand_direct": 82.29166666666667,
                      "within_auc": 95.42582947530865,
                      "within_blocked": 58,
                      "within_correct": 504,
                      "within_errors_saved": -55
                    },
                    "macro_f1_pct": 77.30297488802678,
                    "minimum_count_errors": 54,
                    "nll": 0.6298945219896032,
                    "pairwise_auc": {
                      "0-1": 0.931616512345679,
                      "0-2": 0.9713541666666666,
                      "0-3": 0.9686053240740741,
                      "1-2": 0.9717881944444444,
                      "1-3": 0.9713541666666666,
                      "2-3": 0.9769000771604939
                    },
                    "recall_pct": {
                      "0": 88.19444444444444,
                      "1": 61.111111111111114,
                      "2": 81.94444444444444,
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
                    "brier": 0.3161728021951004,
                    "confusion": [
                      [
                        125,
                        6,
                        9,
                        4
                      ],
                      [
                        29,
                        99,
                        12,
                        4
                      ],
                      [
                        10,
                        2,
                        126,
                        6
                      ],
                      [
                        11,
                        6,
                        14,
                        113
                      ]
                    ],
                    "correct": 463,
                    "counts": [
                      175,
                      113,
                      161,
                      127
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.0,
                      "cross_errors_saved": -58,
                      "feet_tongue_direct": 90.625,
                      "group_accuracy": 89.93055555555556,
                      "group_errors": 58,
                      "hand_pred_pct": 50.0,
                      "hand_to_other": 29,
                      "left_hits": 125,
                      "nll_group": 0.3148453002933419,
                      "nll_within": 0.29026076810604057,
                      "other_to_hand": 29,
                      "right_hits": 99,
                      "true_hand_direct": 86.45833333333333,
                      "within_auc": 96.80266203703704,
                      "within_blocked": 47,
                      "within_correct": 510,
                      "within_errors_saved": -55
                    },
                    "macro_f1_pct": 80.35762307013619,
                    "minimum_count_errors": 48,
                    "nll": 0.6051060683993824,
                    "pairwise_auc": {
                      "0-1": 0.9642650462962963,
                      "0-2": 0.9819637345679012,
                      "0-3": 0.9788290895061729,
                      "1-2": 0.9877025462962963,
                      "1-3": 0.9760320216049383,
                      "2-3": 0.9717881944444444
                    },
                    "recall_pct": {
                      "0": 86.80555555555556,
                      "1": 68.75,
                      "2": 87.5,
                      "3": 78.47222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.33064354166993937,
                    "confusion": [
                      [
                        133,
                        3,
                        4,
                        4
                      ],
                      [
                        37,
                        85,
                        20,
                        2
                      ],
                      [
                        13,
                        2,
                        125,
                        4
                      ],
                      [
                        15,
                        4,
                        13,
                        112
                      ]
                    ],
                    "correct": 455,
                    "counts": [
                      198,
                      94,
                      162,
                      122
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.6944444444444444,
                      "cross_errors_saved": -64,
                      "feet_tongue_direct": 92.01388888888889,
                      "group_accuracy": 88.88888888888889,
                      "group_errors": 64,
                      "hand_pred_pct": 50.69444444444444,
                      "hand_to_other": 30,
                      "left_hits": 133,
                      "nll_group": 0.32456949997969836,
                      "nll_within": 0.298676954500528,
                      "other_to_hand": 34,
                      "right_hits": 85,
                      "true_hand_direct": 82.63888888888889,
                      "within_auc": 96.4795524691358,
                      "within_blocked": 48,
                      "within_correct": 503,
                      "within_errors_saved": -57
                    },
                    "macro_f1_pct": 78.77905548184185,
                    "minimum_count_errors": 72,
                    "nll": 0.6232464544802263,
                    "pairwise_auc": {
                      "0-1": 0.9494598765432098,
                      "0-2": 0.976514274691358,
                      "0-3": 0.9748746141975309,
                      "1-2": 0.9845679012345679,
                      "1-3": 0.9789255401234568,
                      "2-3": 0.9801311728395061
                    },
                    "recall_pct": {
                      "0": 92.36111111111111,
                      "1": 59.02777777777778,
                      "2": 86.80555555555556,
                      "3": 77.77777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed9-outer3": {
                  "C": {
                    "brier": 0.6345606524307243,
                    "confusion": [
                      [
                        62,
                        27,
                        54,
                        1
                      ],
                      [
                        11,
                        87,
                        43,
                        3
                      ],
                      [
                        13,
                        25,
                        100,
                        6
                      ],
                      [
                        10,
                        45,
                        46,
                        43
                      ]
                    ],
                    "correct": 292,
                    "counts": [
                      96,
                      184,
                      243,
                      53
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.3888888888888888,
                      "cross_errors_saved": -194,
                      "feet_tongue_direct": 72.22222222222223,
                      "group_accuracy": 66.31944444444444,
                      "group_errors": 194,
                      "hand_pred_pct": 48.611111111111114,
                      "hand_to_other": 101,
                      "left_hits": 62,
                      "nll_group": 0.5963920073271461,
                      "nll_within": 0.5492348563944882,
                      "other_to_hand": 93,
                      "right_hits": 87,
                      "true_hand_direct": 75.0,
                      "within_auc": 83.86381172839506,
                      "within_blocked": 132,
                      "within_correct": 424,
                      "within_errors_saved": -90
                    },
                    "macro_f1_pct": 50.01246401320111,
                    "minimum_count_errors": 139,
                    "nll": 1.1456268637216342,
                    "pairwise_auc": {
                      "0-1": 0.8292824074074074,
                      "0-2": 0.7907021604938271,
                      "0-3": 0.9209104938271605,
                      "1-2": 0.8226755401234568,
                      "1-3": 0.8644868827160493,
                      "2-3": 0.8479938271604939
                    },
                    "recall_pct": {
                      "0": 43.05555555555556,
                      "1": 60.416666666666664,
                      "2": 69.44444444444444,
                      "3": 29.86111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Cw": {
                    "brier": 0.6185784064275085,
                    "confusion": [
                      [
                        68,
                        30,
                        46,
                        0
                      ],
                      [
                        18,
                        86,
                        38,
                        2
                      ],
                      [
                        15,
                        24,
                        101,
                        4
                      ],
                      [
                        13,
                        36,
                        52,
                        43
                      ]
                    ],
                    "correct": 298,
                    "counts": [
                      114,
                      176,
                      237,
                      49
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.3472222222222222,
                      "cross_errors_saved": -174,
                      "feet_tongue_direct": 70.83333333333333,
                      "group_accuracy": 69.79166666666667,
                      "group_errors": 174,
                      "hand_pred_pct": 50.34722222222222,
                      "hand_to_other": 86,
                      "left_hits": 68,
                      "nll_group": 0.5682296710431705,
                      "nll_within": 0.5576828785876402,
                      "other_to_hand": 88,
                      "right_hits": 86,
                      "true_hand_direct": 75.34722222222223,
                      "within_auc": 83.85416666666667,
                      "within_blocked": 123,
                      "within_correct": 421,
                      "within_errors_saved": -104
                    },
                    "macro_f1_pct": 51.01028412255343,
                    "minimum_count_errors": 125,
                    "nll": 1.1259125496308107,
                    "pairwise_auc": {
                      "0-1": 0.8259548611111112,
                      "0-2": 0.8094135802469136,
                      "0-3": 0.9142071759259259,
                      "1-2": 0.8458236882716049,
                      "1-3": 0.8748070987654321,
                      "2-3": 0.8511284722222222
                    },
                    "recall_pct": {
                      "0": 47.22222222222222,
                      "1": 59.72222222222222,
                      "2": 70.13888888888889,
                      "3": 29.86111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.6416696754272356,
                    "confusion": [
                      [
                        51,
                        28,
                        63,
                        2
                      ],
                      [
                        11,
                        77,
                        52,
                        4
                      ],
                      [
                        11,
                        16,
                        109,
                        8
                      ],
                      [
                        8,
                        32,
                        51,
                        53
                      ]
                    ],
                    "correct": 290,
                    "counts": [
                      81,
                      153,
                      275,
                      67
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 9.375,
                      "cross_errors_saved": -188,
                      "feet_tongue_direct": 72.56944444444444,
                      "group_accuracy": 67.36111111111111,
                      "group_errors": 188,
                      "hand_pred_pct": 40.625,
                      "hand_to_other": 121,
                      "left_hits": 51,
                      "nll_group": 0.602358792088708,
                      "nll_within": 0.5426567440154998,
                      "other_to_hand": 67,
                      "right_hits": 77,
                      "true_hand_direct": 73.26388888888889,
                      "within_auc": 84.02054398148148,
                      "within_blocked": 130,
                      "within_correct": 420,
                      "within_errors_saved": -98
                    },
                    "macro_f1_pct": 49.86269790699204,
                    "minimum_count_errors": 140,
                    "nll": 1.145015536104208,
                    "pairwise_auc": {
                      "0-1": 0.8202160493827161,
                      "0-2": 0.7964891975308642,
                      "0-3": 0.9205246913580247,
                      "1-2": 0.8115837191358025,
                      "1-3": 0.8793402777777778,
                      "2-3": 0.8601948302469136
                    },
                    "recall_pct": {
                      "0": 35.416666666666664,
                      "1": 53.47222222222222,
                      "2": 75.69444444444444,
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
                    "brier": 0.6458334428803495,
                    "confusion": [
                      [
                        30,
                        19,
                        90,
                        5
                      ],
                      [
                        2,
                        72,
                        65,
                        5
                      ],
                      [
                        6,
                        13,
                        110,
                        15
                      ],
                      [
                        2,
                        18,
                        56,
                        68
                      ]
                    ],
                    "correct": 280,
                    "counts": [
                      40,
                      122,
                      321,
                      93
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 21.875,
                      "cross_errors_saved": -204,
                      "feet_tongue_direct": 72.56944444444444,
                      "group_accuracy": 64.58333333333333,
                      "group_errors": 204,
                      "hand_pred_pct": 28.125,
                      "hand_to_other": 165,
                      "left_hits": 30,
                      "nll_group": 0.6283547077302626,
                      "nll_within": 0.5343387487061961,
                      "other_to_hand": 39,
                      "right_hits": 72,
                      "true_hand_direct": 75.0,
                      "within_auc": 84.61853780864197,
                      "within_blocked": 145,
                      "within_correct": 425,
                      "within_errors_saved": -92
                    },
                    "macro_f1_pct": 47.859957049938394,
                    "minimum_count_errors": 177,
                    "nll": 1.1626934564364584,
                    "pairwise_auc": {
                      "0-1": 0.8493923611111112,
                      "0-2": 0.7408854166666666,
                      "0-3": 0.9177758487654321,
                      "1-2": 0.8339120370370371,
                      "1-3": 0.9042245370370371,
                      "2-3": 0.8429783950617284
                    },
                    "recall_pct": {
                      "0": 20.833333333333332,
                      "1": 50.0,
                      "2": 76.38888888888889,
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
                    "brier": 0.6165526559416951,
                    "confusion": [
                      [
                        45,
                        18,
                        77,
                        4
                      ],
                      [
                        12,
                        75,
                        54,
                        3
                      ],
                      [
                        6,
                        14,
                        115,
                        9
                      ],
                      [
                        7,
                        22,
                        53,
                        62
                      ]
                    ],
                    "correct": 297,
                    "counts": [
                      70,
                      129,
                      299,
                      78
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 15.45138888888889,
                      "cross_errors_saved": -187,
                      "feet_tongue_direct": 73.61111111111111,
                      "group_accuracy": 67.53472222222223,
                      "group_errors": 187,
                      "hand_pred_pct": 34.548611111111114,
                      "hand_to_other": 138,
                      "left_hits": 45,
                      "nll_group": 0.5830097308772475,
                      "nll_within": 0.521441401776183,
                      "other_to_hand": 49,
                      "right_hits": 75,
                      "true_hand_direct": 75.69444444444444,
                      "within_auc": 85.20206404320987,
                      "within_blocked": 133,
                      "within_correct": 430,
                      "within_errors_saved": -92
                    },
                    "macro_f1_pct": 51.193930364728445,
                    "minimum_count_errors": 155,
                    "nll": 1.1044511326534305,
                    "pairwise_auc": {
                      "0-1": 0.8422550154320988,
                      "0-2": 0.7941261574074074,
                      "0-3": 0.9255883487654321,
                      "1-2": 0.8457754629629629,
                      "1-3": 0.8967978395061729,
                      "2-3": 0.8617862654320988
                    },
                    "recall_pct": {
                      "0": 31.25,
                      "1": 52.083333333333336,
                      "2": 79.86111111111111,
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
                "seed9-outer4": {
                  "C": {
                    "brier": 0.6393148181840984,
                    "confusion": [
                      [
                        128,
                        15,
                        0,
                        1
                      ],
                      [
                        15,
                        126,
                        0,
                        3
                      ],
                      [
                        54,
                        64,
                        25,
                        1
                      ],
                      [
                        54,
                        81,
                        0,
                        9
                      ]
                    ],
                    "correct": 288,
                    "counts": [
                      251,
                      286,
                      25,
                      14
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 43.229166666666664,
                      "cross_errors_saved": -257,
                      "feet_tongue_direct": 82.63888888888889,
                      "group_accuracy": 55.38194444444444,
                      "group_errors": 257,
                      "hand_pred_pct": 93.22916666666667,
                      "hand_to_other": 4,
                      "left_hits": 128,
                      "nll_group": 0.8727112386611182,
                      "nll_within": 0.3714748118574894,
                      "other_to_hand": 253,
                      "right_hits": 126,
                      "true_hand_direct": 88.88888888888889,
                      "within_auc": 93.04108796296296,
                      "within_blocked": 206,
                      "within_correct": 494,
                      "within_errors_saved": -31
                    },
                    "macro_f1_pct": 41.098245406232095,
                    "minimum_count_errors": 249,
                    "nll": 1.2441860505186075,
                    "pairwise_auc": {
                      "0-1": 0.9502314814814815,
                      "0-2": 0.9405864197530864,
                      "0-3": 0.8415798611111112,
                      "1-2": 0.9157503858024691,
                      "1-3": 0.7738233024691358,
                      "2-3": 0.9105902777777778
                    },
                    "recall_pct": {
                      "0": 88.88888888888889,
                      "1": 87.5,
                      "2": 17.36111111111111,
                      "3": 6.25
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Cw": {
                    "brier": 0.6407095125885885,
                    "confusion": [
                      [
                        131,
                        12,
                        0,
                        1
                      ],
                      [
                        12,
                        131,
                        0,
                        1
                      ],
                      [
                        57,
                        57,
                        30,
                        0
                      ],
                      [
                        62,
                        78,
                        0,
                        4
                      ]
                    ],
                    "correct": 296,
                    "counts": [
                      262,
                      278,
                      30,
                      6
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 43.75,
                      "cross_errors_saved": -256,
                      "feet_tongue_direct": 80.20833333333333,
                      "group_accuracy": 55.55555555555556,
                      "group_errors": 256,
                      "hand_pred_pct": 93.75,
                      "hand_to_other": 2,
                      "left_hits": 131,
                      "nll_group": 0.8760751551229935,
                      "nll_within": 0.36757930159837365,
                      "other_to_hand": 254,
                      "right_hits": 131,
                      "true_hand_direct": 91.31944444444444,
                      "within_auc": 93.34972993827161,
                      "within_blocked": 198,
                      "within_correct": 494,
                      "within_errors_saved": -24
                    },
                    "macro_f1_pct": 41.60835492883213,
                    "minimum_count_errors": 252,
                    "nll": 1.243654456721367,
                    "pairwise_auc": {
                      "0-1": 0.955102237654321,
                      "0-2": 0.9356674382716049,
                      "0-3": 0.8381558641975309,
                      "1-2": 0.9199942129629629,
                      "1-3": 0.7942226080246914,
                      "2-3": 0.9118923611111112
                    },
                    "recall_pct": {
                      "0": 90.97222222222223,
                      "1": 90.97222222222223,
                      "2": 20.833333333333332,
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
                    "brier": 0.6249277295692246,
                    "confusion": [
                      [
                        126,
                        17,
                        0,
                        1
                      ],
                      [
                        16,
                        127,
                        0,
                        1
                      ],
                      [
                        52,
                        63,
                        28,
                        1
                      ],
                      [
                        55,
                        77,
                        0,
                        12
                      ]
                    ],
                    "correct": 293,
                    "counts": [
                      249,
                      284,
                      28,
                      15
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 42.53472222222222,
                      "cross_errors_saved": -249,
                      "feet_tongue_direct": 82.98611111111111,
                      "group_accuracy": 56.770833333333336,
                      "group_errors": 249,
                      "hand_pred_pct": 92.53472222222223,
                      "hand_to_other": 2,
                      "left_hits": 126,
                      "nll_group": 0.8464028502770424,
                      "nll_within": 0.37165678459713725,
                      "other_to_hand": 247,
                      "right_hits": 127,
                      "true_hand_direct": 88.54166666666667,
                      "within_auc": 93.08207947530865,
                      "within_blocked": 201,
                      "within_correct": 494,
                      "within_errors_saved": -34
                    },
                    "macro_f1_pct": 42.78010273865719,
                    "minimum_count_errors": 245,
                    "nll": 1.2180596348741797,
                    "pairwise_auc": {
                      "0-1": 0.9490740740740741,
                      "0-2": 0.9385609567901234,
                      "0-3": 0.8328510802469136,
                      "1-2": 0.9037422839506173,
                      "1-3": 0.7947530864197531,
                      "2-3": 0.9125675154320988
                    },
                    "recall_pct": {
                      "0": 87.5,
                      "1": 88.19444444444444,
                      "2": 19.444444444444443,
                      "3": 8.333333333333334
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.7561773366293648,
                    "confusion": [
                      [
                        142,
                        2,
                        0,
                        0
                      ],
                      [
                        59,
                        84,
                        0,
                        1
                      ],
                      [
                        117,
                        19,
                        8,
                        0
                      ],
                      [
                        126,
                        17,
                        0,
                        1
                      ]
                    ],
                    "correct": 235,
                    "counts": [
                      444,
                      122,
                      8,
                      2
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 48.263888888888886,
                      "cross_errors_saved": -280,
                      "feet_tongue_direct": 82.98611111111111,
                      "group_accuracy": 51.388888888888886,
                      "group_errors": 280,
                      "hand_pred_pct": 98.26388888888889,
                      "hand_to_other": 1,
                      "left_hits": 142,
                      "nll_group": 0.9909156919046644,
                      "nll_within": 0.4465609400108624,
                      "other_to_hand": 279,
                      "right_hits": 84,
                      "true_hand_direct": 78.47222222222223,
                      "within_auc": 92.94463734567901,
                      "within_blocked": 230,
                      "within_correct": 465,
                      "within_errors_saved": -61
                    },
                    "macro_f1_pct": 30.838348316976393,
                    "minimum_count_errors": 300,
                    "nll": 1.437476631915527,
                    "pairwise_auc": {
                      "0-1": 0.9483024691358025,
                      "0-2": 0.9400559413580247,
                      "0-3": 0.7921489197530864,
                      "1-2": 0.9125192901234568,
                      "1-3": 0.8188175154320988,
                      "2-3": 0.9105902777777778
                    },
                    "recall_pct": {
                      "0": 98.61111111111111,
                      "1": 58.333333333333336,
                      "2": 5.555555555555555,
                      "3": 0.6944444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.6681774525624787,
                    "confusion": [
                      [
                        135,
                        8,
                        0,
                        1
                      ],
                      [
                        26,
                        116,
                        0,
                        2
                      ],
                      [
                        79,
                        44,
                        20,
                        1
                      ],
                      [
                        91,
                        50,
                        0,
                        3
                      ]
                    ],
                    "correct": 274,
                    "counts": [
                      331,
                      218,
                      20,
                      7
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 45.3125,
                      "cross_errors_saved": -267,
                      "feet_tongue_direct": 83.33333333333333,
                      "group_accuracy": 53.645833333333336,
                      "group_errors": 267,
                      "hand_pred_pct": 95.3125,
                      "hand_to_other": 3,
                      "left_hits": 135,
                      "nll_group": 0.8936999881249679,
                      "nll_within": 0.37837874690036316,
                      "other_to_hand": 264,
                      "right_hits": 116,
                      "true_hand_direct": 87.84722222222223,
                      "within_auc": 93.68007330246914,
                      "within_blocked": 219,
                      "within_correct": 493,
                      "within_errors_saved": -35
                    },
                    "macro_f1_pct": 37.32356422235675,
                    "minimum_count_errors": 261,
                    "nll": 1.2720787350253309,
                    "pairwise_auc": {
                      "0-1": 0.9480613425925926,
                      "0-2": 0.9454571759259259,
                      "0-3": 0.8264371141975309,
                      "1-2": 0.9246238425925926,
                      "1-3": 0.8000096450617284,
                      "2-3": 0.9255401234567902
                    },
                    "recall_pct": {
                      "0": 93.75,
                      "1": 80.55555555555556,
                      "2": 13.88888888888889,
                      "3": 2.0833333333333335
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed9-outer5": {
                  "C": {
                    "brier": 0.827377304058897,
                    "confusion": [
                      [
                        40,
                        9,
                        30,
                        65
                      ],
                      [
                        7,
                        25,
                        44,
                        68
                      ],
                      [
                        4,
                        7,
                        84,
                        49
                      ],
                      [
                        7,
                        3,
                        19,
                        115
                      ]
                    ],
                    "correct": 264,
                    "counts": [
                      58,
                      44,
                      177,
                      297
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 32.291666666666664,
                      "cross_errors_saved": -228,
                      "feet_tongue_direct": 75.0,
                      "group_accuracy": 60.416666666666664,
                      "group_errors": 228,
                      "hand_pred_pct": 17.708333333333332,
                      "hand_to_other": 207,
                      "left_hits": 40,
                      "nll_group": 1.5701974697688519,
                      "nll_within": 0.673534102234924,
                      "other_to_hand": 21,
                      "right_hits": 25,
                      "true_hand_direct": 80.55555555555556,
                      "within_auc": 85.06221064814815,
                      "within_blocked": 184,
                      "within_correct": 448,
                      "within_errors_saved": -84
                    },
                    "macro_f1_pct": 42.672587171589846,
                    "minimum_count_errors": 186,
                    "nll": 2.2437315720037763,
                    "pairwise_auc": {
                      "0-1": 0.8666087962962963,
                      "0-2": 0.8705632716049383,
                      "0-3": 0.8427372685185185,
                      "1-2": 0.8088831018518519,
                      "1-3": 0.8073398919753086,
                      "2-3": 0.8346354166666666
                    },
                    "recall_pct": {
                      "0": 27.77777777777778,
                      "1": 17.36111111111111,
                      "2": 58.333333333333336,
                      "3": 79.86111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Cw": {
                    "brier": 0.8527422796592785,
                    "confusion": [
                      [
                        30,
                        8,
                        32,
                        74
                      ],
                      [
                        4,
                        25,
                        44,
                        71
                      ],
                      [
                        4,
                        3,
                        93,
                        44
                      ],
                      [
                        8,
                        3,
                        18,
                        115
                      ]
                    ],
                    "correct": 263,
                    "counts": [
                      46,
                      39,
                      187,
                      304
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 35.24305555555556,
                      "cross_errors_saved": -239,
                      "feet_tongue_direct": 76.73611111111111,
                      "group_accuracy": 58.50694444444444,
                      "group_errors": 239,
                      "hand_pred_pct": 14.756944444444445,
                      "hand_to_other": 221,
                      "left_hits": 30,
                      "nll_group": 1.6635120537340615,
                      "nll_within": 0.6712238526098953,
                      "other_to_hand": 18,
                      "right_hits": 25,
                      "true_hand_direct": 80.20833333333333,
                      "within_auc": 85.3346836419753,
                      "within_blocked": 189,
                      "within_correct": 452,
                      "within_errors_saved": -74
                    },
                    "macro_f1_pct": 41.60849773215293,
                    "minimum_count_errors": 203,
                    "nll": 2.334735906343957,
                    "pairwise_auc": {
                      "0-1": 0.8714795524691358,
                      "0-2": 0.8782310956790124,
                      "0-3": 0.8358410493827161,
                      "1-2": 0.8149594907407407,
                      "1-3": 0.8060378086419753,
                      "2-3": 0.8352141203703703
                    },
                    "recall_pct": {
                      "0": 20.833333333333332,
                      "1": 17.36111111111111,
                      "2": 64.58333333333333,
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
                    "brier": 0.8622663510860301,
                    "confusion": [
                      [
                        28,
                        13,
                        31,
                        72
                      ],
                      [
                        4,
                        29,
                        41,
                        70
                      ],
                      [
                        4,
                        6,
                        81,
                        53
                      ],
                      [
                        6,
                        3,
                        19,
                        116
                      ]
                    ],
                    "correct": 254,
                    "counts": [
                      42,
                      51,
                      172,
                      311
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 33.854166666666664,
                      "cross_errors_saved": -233,
                      "feet_tongue_direct": 73.26388888888889,
                      "group_accuracy": 59.548611111111114,
                      "group_errors": 233,
                      "hand_pred_pct": 16.145833333333332,
                      "hand_to_other": 214,
                      "left_hits": 28,
                      "nll_group": 1.5629374982798245,
                      "nll_within": 0.748697356962878,
                      "other_to_hand": 19,
                      "right_hits": 29,
                      "true_hand_direct": 75.69444444444444,
                      "within_auc": 84.31471836419753,
                      "within_blocked": 175,
                      "within_correct": 429,
                      "within_errors_saved": -89
                    },
                    "macro_f1_pct": 40.526487599782826,
                    "minimum_count_errors": 195,
                    "nll": 2.3116348552427026,
                    "pairwise_auc": {
                      "0-1": 0.8608699845679012,
                      "0-2": 0.867235725308642,
                      "0-3": 0.843701774691358,
                      "1-2": 0.8134645061728395,
                      "1-3": 0.8099440586419753,
                      "2-3": 0.8254243827160493
                    },
                    "recall_pct": {
                      "0": 19.444444444444443,
                      "1": 20.13888888888889,
                      "2": 56.25,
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
                    "brier": 0.8353805585853995,
                    "confusion": [
                      [
                        32,
                        6,
                        37,
                        69
                      ],
                      [
                        6,
                        21,
                        49,
                        68
                      ],
                      [
                        2,
                        2,
                        98,
                        42
                      ],
                      [
                        5,
                        3,
                        23,
                        113
                      ]
                    ],
                    "correct": 264,
                    "counts": [
                      45,
                      32,
                      207,
                      292
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 36.63194444444444,
                      "cross_errors_saved": -235,
                      "feet_tongue_direct": 75.0,
                      "group_accuracy": 59.201388888888886,
                      "group_errors": 235,
                      "hand_pred_pct": 13.368055555555555,
                      "hand_to_other": 223,
                      "left_hits": 32,
                      "nll_group": 1.56603776687417,
                      "nll_within": 0.6026273180661103,
                      "other_to_hand": 12,
                      "right_hits": 21,
                      "true_hand_direct": 79.16666666666667,
                      "within_auc": 83.40567129629629,
                      "within_blocked": 180,
                      "within_correct": 444,
                      "within_errors_saved": -77
                    },
                    "macro_f1_pct": 41.35034711296179,
                    "minimum_count_errors": 211,
                    "nll": 2.1686650849402804,
                    "pairwise_auc": {
                      "0-1": 0.8655960648148148,
                      "0-2": 0.8927469135802469,
                      "0-3": 0.8360339506172839,
                      "1-2": 0.8383969907407407,
                      "1-3": 0.8050250771604939,
                      "2-3": 0.8025173611111112
                    },
                    "recall_pct": {
                      "0": 22.22222222222222,
                      "1": 14.583333333333334,
                      "2": 68.05555555555556,
                      "3": 78.47222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.8409770524092443,
                    "confusion": [
                      [
                        35,
                        7,
                        28,
                        74
                      ],
                      [
                        6,
                        24,
                        40,
                        74
                      ],
                      [
                        6,
                        4,
                        82,
                        52
                      ],
                      [
                        9,
                        2,
                        18,
                        115
                      ]
                    ],
                    "correct": 256,
                    "counts": [
                      56,
                      37,
                      168,
                      315
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 33.854166666666664,
                      "cross_errors_saved": -237,
                      "feet_tongue_direct": 73.26388888888889,
                      "group_accuracy": 58.854166666666664,
                      "group_errors": 237,
                      "hand_pred_pct": 16.145833333333332,
                      "hand_to_other": 216,
                      "left_hits": 35,
                      "nll_group": 1.4820936513005705,
                      "nll_within": 0.6186578547273055,
                      "other_to_hand": 21,
                      "right_hits": 24,
                      "true_hand_direct": 80.55555555555556,
                      "within_auc": 84.9657600308642,
                      "within_blocked": 187,
                      "within_correct": 443,
                      "within_errors_saved": -83
                    },
                    "macro_f1_pct": 41.0480930106377,
                    "minimum_count_errors": 195,
                    "nll": 2.1007515060278754,
                    "pairwise_auc": {
                      "0-1": 0.8734567901234568,
                      "0-2": 0.8797260802469136,
                      "0-3": 0.8359375,
                      "1-2": 0.8332368827160493,
                      "1-3": 0.812548225308642,
                      "2-3": 0.8258584104938271
                    },
                    "recall_pct": {
                      "0": 24.305555555555557,
                      "1": 16.666666666666668,
                      "2": 56.94444444444444,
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
                "seed9-outer6": {
                  "C": {
                    "brier": 0.43982902458809686,
                    "confusion": [
                      [
                        121,
                        9,
                        11,
                        3
                      ],
                      [
                        13,
                        122,
                        4,
                        5
                      ],
                      [
                        33,
                        19,
                        87,
                        5
                      ],
                      [
                        31,
                        42,
                        3,
                        68
                      ]
                    ],
                    "correct": 398,
                    "counts": [
                      198,
                      192,
                      105,
                      81
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 17.708333333333332,
                      "cross_errors_saved": -148,
                      "feet_tongue_direct": 87.84722222222223,
                      "group_accuracy": 74.30555555555556,
                      "group_errors": 148,
                      "hand_pred_pct": 67.70833333333333,
                      "hand_to_other": 23,
                      "left_hits": 121,
                      "nll_group": 0.5172422645560358,
                      "nll_within": 0.30630389183777085,
                      "other_to_hand": 125,
                      "right_hits": 122,
                      "true_hand_direct": 89.93055555555556,
                      "within_auc": 95.31973379629629,
                      "within_blocked": 114,
                      "within_correct": 512,
                      "within_errors_saved": -30
                    },
                    "macro_f1_pct": 68.42581101347747,
                    "minimum_count_errors": 102,
                    "nll": 0.8235461563938067,
                    "pairwise_auc": {
                      "0-1": 0.9584780092592593,
                      "0-2": 0.9050925925925926,
                      "0-3": 0.9283371913580247,
                      "1-2": 0.9614679783950617,
                      "1-3": 0.9044174382716049,
                      "2-3": 0.9479166666666666
                    },
                    "recall_pct": {
                      "0": 84.02777777777777,
                      "1": 84.72222222222223,
                      "2": 60.416666666666664,
                      "3": 47.22222222222222
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Cw": {
                    "brier": 0.43682429655309596,
                    "confusion": [
                      [
                        115,
                        7,
                        14,
                        8
                      ],
                      [
                        11,
                        117,
                        8,
                        8
                      ],
                      [
                        25,
                        19,
                        96,
                        4
                      ],
                      [
                        23,
                        43,
                        4,
                        74
                      ]
                    ],
                    "correct": 402,
                    "counts": [
                      174,
                      186,
                      122,
                      94
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 12.5,
                      "cross_errors_saved": -148,
                      "feet_tongue_direct": 88.54166666666667,
                      "group_accuracy": 74.30555555555556,
                      "group_errors": 148,
                      "hand_pred_pct": 62.5,
                      "hand_to_other": 38,
                      "left_hits": 115,
                      "nll_group": 0.5095677989602435,
                      "nll_within": 0.302388833080618,
                      "other_to_hand": 110,
                      "right_hits": 117,
                      "true_hand_direct": 89.93055555555556,
                      "within_auc": 95.5198688271605,
                      "within_blocked": 112,
                      "within_correct": 514,
                      "within_errors_saved": -26
                    },
                    "macro_f1_pct": 69.40036500291188,
                    "minimum_count_errors": 72,
                    "nll": 0.8119566320408614,
                    "pairwise_auc": {
                      "0-1": 0.9578510802469136,
                      "0-2": 0.8980999228395061,
                      "0-3": 0.9256365740740741,
                      "1-2": 0.9513406635802469,
                      "1-3": 0.904272762345679,
                      "2-3": 0.9525462962962963
                    },
                    "recall_pct": {
                      "0": 79.86111111111111,
                      "1": 81.25,
                      "2": 66.66666666666667,
                      "3": 51.388888888888886
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.44744461266227603,
                    "confusion": [
                      [
                        124,
                        9,
                        7,
                        4
                      ],
                      [
                        16,
                        118,
                        4,
                        6
                      ],
                      [
                        38,
                        22,
                        79,
                        5
                      ],
                      [
                        33,
                        38,
                        4,
                        69
                      ]
                    ],
                    "correct": 390,
                    "counts": [
                      211,
                      187,
                      94,
                      84
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 19.09722222222222,
                      "cross_errors_saved": -152,
                      "feet_tongue_direct": 87.15277777777777,
                      "group_accuracy": 73.61111111111111,
                      "group_errors": 152,
                      "hand_pred_pct": 69.09722222222223,
                      "hand_to_other": 21,
                      "left_hits": 124,
                      "nll_group": 0.5310340728998116,
                      "nll_within": 0.3076109653188678,
                      "other_to_hand": 131,
                      "right_hits": 118,
                      "true_hand_direct": 90.27777777777777,
                      "within_auc": 95.08584104938272,
                      "within_blocked": 121,
                      "within_correct": 511,
                      "within_errors_saved": -34
                    },
                    "macro_f1_pct": 67.01777974912224,
                    "minimum_count_errors": 110,
                    "nll": 0.8386450382186793,
                    "pairwise_auc": {
                      "0-1": 0.957079475308642,
                      "0-2": 0.9061053240740741,
                      "0-3": 0.9249131944444444,
                      "1-2": 0.9594907407407407,
                      "1-3": 0.9134837962962963,
                      "2-3": 0.9446373456790124
                    },
                    "recall_pct": {
                      "0": 86.11111111111111,
                      "1": 81.94444444444444,
                      "2": 54.861111111111114,
                      "3": 47.916666666666664
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "P": {
                    "brier": 0.5702573904561784,
                    "confusion": [
                      [
                        129,
                        13,
                        2,
                        0
                      ],
                      [
                        20,
                        122,
                        1,
                        1
                      ],
                      [
                        65,
                        43,
                        35,
                        1
                      ],
                      [
                        51,
                        59,
                        3,
                        31
                      ]
                    ],
                    "correct": 317,
                    "counts": [
                      265,
                      237,
                      41,
                      33
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 37.15277777777778,
                      "cross_errors_saved": -222,
                      "feet_tongue_direct": 84.02777777777777,
                      "group_accuracy": 61.458333333333336,
                      "group_errors": 222,
                      "hand_pred_pct": 87.15277777777777,
                      "hand_to_other": 4,
                      "left_hits": 129,
                      "nll_group": 0.7021193204583616,
                      "nll_within": 0.36030651025597005,
                      "other_to_hand": 218,
                      "right_hits": 122,
                      "true_hand_direct": 88.19444444444444,
                      "within_auc": 93.72347608024691,
                      "within_blocked": 179,
                      "within_correct": 496,
                      "within_errors_saved": -37
                    },
                    "macro_f1_pct": 49.99719144316042,
                    "minimum_count_errors": 214,
                    "nll": 1.0624258307143317,
                    "pairwise_auc": {
                      "0-1": 0.9528356481481481,
                      "0-2": 0.8753375771604939,
                      "0-3": 0.8947723765432098,
                      "1-2": 0.9107831790123457,
                      "1-3": 0.9188850308641975,
                      "2-3": 0.9216338734567902
                    },
                    "recall_pct": {
                      "0": 89.58333333333333,
                      "1": 84.72222222222223,
                      "2": 24.305555555555557,
                      "3": 21.52777777777778
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.49457638327015285,
                    "confusion": [
                      [
                        128,
                        9,
                        5,
                        2
                      ],
                      [
                        20,
                        117,
                        2,
                        5
                      ],
                      [
                        53,
                        26,
                        62,
                        3
                      ],
                      [
                        39,
                        44,
                        3,
                        58
                      ]
                    ],
                    "correct": 365,
                    "counts": [
                      240,
                      196,
                      72,
                      68
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 25.694444444444443,
                      "cross_errors_saved": -176,
                      "feet_tongue_direct": 87.5,
                      "group_accuracy": 69.44444444444444,
                      "group_errors": 176,
                      "hand_pred_pct": 75.69444444444444,
                      "hand_to_other": 14,
                      "left_hits": 128,
                      "nll_group": 0.6075021091202131,
                      "nll_within": 0.30658830130441794,
                      "other_to_hand": 162,
                      "right_hits": 117,
                      "true_hand_direct": 89.58333333333333,
                      "within_auc": 95.64766589506173,
                      "within_blocked": 145,
                      "within_correct": 510,
                      "within_errors_saved": -35
                    },
                    "macro_f1_pct": 61.903646154478565,
                    "minimum_count_errors": 148,
                    "nll": 0.914090410424631,
                    "pairwise_auc": {
                      "0-1": 0.9626253858024691,
                      "0-2": 0.8748553240740741,
                      "0-3": 0.9204764660493827,
                      "1-2": 0.9297839506172839,
                      "1-3": 0.9176311728395061,
                      "2-3": 0.9503279320987654
                    },
                    "recall_pct": {
                      "0": 88.88888888888889,
                      "1": 81.25,
                      "2": 43.05555555555556,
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
                "seed9-outer7": {
                  "C": {
                    "brier": 0.3823691315363628,
                    "confusion": [
                      [
                        102,
                        10,
                        13,
                        19
                      ],
                      [
                        2,
                        118,
                        8,
                        16
                      ],
                      [
                        5,
                        37,
                        76,
                        26
                      ],
                      [
                        0,
                        11,
                        11,
                        122
                      ]
                    ],
                    "correct": 418,
                    "counts": [
                      109,
                      176,
                      108,
                      183
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.5208333333333334,
                      "cross_errors_saved": -109,
                      "feet_tongue_direct": 84.02777777777777,
                      "group_accuracy": 81.07638888888889,
                      "group_errors": 109,
                      "hand_pred_pct": 49.479166666666664,
                      "hand_to_other": 56,
                      "left_hits": 102,
                      "nll_group": 0.4122424588108333,
                      "nll_within": 0.308642333200796,
                      "other_to_hand": 53,
                      "right_hits": 118,
                      "true_hand_direct": 92.36111111111111,
                      "within_auc": 95.28356481481481,
                      "within_blocked": 90,
                      "within_correct": 508,
                      "within_errors_saved": -49
                    },
                    "macro_f1_pct": 72.32940209692804,
                    "minimum_count_errors": 71,
                    "nll": 0.7208847920116294,
                    "pairwise_auc": {
                      "0-1": 0.972608024691358,
                      "0-2": 0.9372106481481481,
                      "0-3": 0.9715952932098766,
                      "1-2": 0.9402970679012346,
                      "1-3": 0.9571759259259259,
                      "2-3": 0.9330632716049383
                    },
                    "recall_pct": {
                      "0": 70.83333333333333,
                      "1": 81.94444444444444,
                      "2": 52.77777777777778,
                      "3": 84.72222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Cw": {
                    "brier": 0.4093372985385834,
                    "confusion": [
                      [
                        83,
                        12,
                        20,
                        29
                      ],
                      [
                        1,
                        119,
                        8,
                        16
                      ],
                      [
                        4,
                        41,
                        73,
                        26
                      ],
                      [
                        1,
                        12,
                        13,
                        118
                      ]
                    ],
                    "correct": 393,
                    "counts": [
                      89,
                      184,
                      114,
                      189
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.6041666666666665,
                      "cross_errors_saved": -131,
                      "feet_tongue_direct": 82.29166666666667,
                      "group_accuracy": 77.25694444444444,
                      "group_errors": 131,
                      "hand_pred_pct": 47.395833333333336,
                      "hand_to_other": 73,
                      "left_hits": 83,
                      "nll_group": 0.42484621410734386,
                      "nll_within": 0.33974598225608044,
                      "other_to_hand": 58,
                      "right_hits": 119,
                      "true_hand_direct": 89.23611111111111,
                      "within_auc": 94.63252314814815,
                      "within_blocked": 101,
                      "within_correct": 494,
                      "within_errors_saved": -52
                    },
                    "macro_f1_pct": 67.81640724014542,
                    "minimum_count_errors": 85,
                    "nll": 0.7645921963634243,
                    "pairwise_auc": {
                      "0-1": 0.9719810956790124,
                      "0-2": 0.9276620370370371,
                      "0-3": 0.9761766975308642,
                      "1-2": 0.9349922839506173,
                      "1-3": 0.9640721450617284,
                      "2-3": 0.9206693672839507
                    },
                    "recall_pct": {
                      "0": 57.638888888888886,
                      "1": 82.63888888888889,
                      "2": 50.69444444444444,
                      "3": 81.94444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.3872346965056348,
                    "confusion": [
                      [
                        92,
                        12,
                        19,
                        21
                      ],
                      [
                        2,
                        119,
                        8,
                        15
                      ],
                      [
                        8,
                        36,
                        79,
                        21
                      ],
                      [
                        1,
                        9,
                        14,
                        120
                      ]
                    ],
                    "correct": 410,
                    "counts": [
                      103,
                      176,
                      120,
                      177
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.5625,
                      "cross_errors_saved": -117,
                      "feet_tongue_direct": 85.76388888888889,
                      "group_accuracy": 79.6875,
                      "group_errors": 117,
                      "hand_pred_pct": 48.4375,
                      "hand_to_other": 63,
                      "left_hits": 92,
                      "nll_group": 0.41756675198858484,
                      "nll_within": 0.3103342452751314,
                      "other_to_hand": 54,
                      "right_hits": 119,
                      "true_hand_direct": 90.97222222222223,
                      "within_auc": 94.55295138888889,
                      "within_blocked": 99,
                      "within_correct": 509,
                      "within_errors_saved": -49
                    },
                    "macro_f1_pct": 70.87094177854446,
                    "minimum_count_errors": 65,
                    "nll": 0.7279009972637164,
                    "pairwise_auc": {
                      "0-1": 0.9738618827160493,
                      "0-2": 0.927710262345679,
                      "0-3": 0.9740547839506173,
                      "1-2": 0.9361496913580247,
                      "1-3": 0.9565489969135802,
                      "2-3": 0.9171971450617284
                    },
                    "recall_pct": {
                      "0": 63.888888888888886,
                      "1": 82.63888888888889,
                      "2": 54.861111111111114,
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
                    "brier": 0.3865934625762826,
                    "confusion": [
                      [
                        110,
                        10,
                        8,
                        16
                      ],
                      [
                        1,
                        124,
                        3,
                        16
                      ],
                      [
                        11,
                        50,
                        55,
                        28
                      ],
                      [
                        2,
                        16,
                        7,
                        119
                      ]
                    ],
                    "correct": 408,
                    "counts": [
                      124,
                      200,
                      73,
                      179
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 6.25,
                      "cross_errors_saved": -122,
                      "feet_tongue_direct": 82.63888888888889,
                      "group_accuracy": 78.81944444444444,
                      "group_errors": 122,
                      "hand_pred_pct": 56.25,
                      "hand_to_other": 43,
                      "left_hits": 110,
                      "nll_group": 0.43074051902188315,
                      "nll_within": 0.2876192103648381,
                      "other_to_hand": 79,
                      "right_hits": 124,
                      "true_hand_direct": 92.70833333333333,
                      "within_auc": 96.49402006172839,
                      "within_blocked": 97,
                      "within_correct": 505,
                      "within_errors_saved": -46
                    },
                    "macro_f1_pct": 69.63950756514176,
                    "minimum_count_errors": 91,
                    "nll": 0.7183597293867213,
                    "pairwise_auc": {
                      "0-1": 0.9862557870370371,
                      "0-2": 0.9415509259259259,
                      "0-3": 0.9769483024691358,
                      "1-2": 0.9423225308641975,
                      "1-3": 0.9573206018518519,
                      "2-3": 0.9436246141975309
                    },
                    "recall_pct": {
                      "0": 76.38888888888889,
                      "1": 86.11111111111111,
                      "2": 38.19444444444444,
                      "3": 82.63888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.4000765209146112,
                    "confusion": [
                      [
                        83,
                        14,
                        23,
                        24
                      ],
                      [
                        0,
                        119,
                        7,
                        18
                      ],
                      [
                        4,
                        34,
                        83,
                        23
                      ],
                      [
                        0,
                        10,
                        13,
                        121
                      ]
                    ],
                    "correct": 406,
                    "counts": [
                      87,
                      177,
                      126,
                      186
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.166666666666667,
                      "cross_errors_saved": -120,
                      "feet_tongue_direct": 85.76388888888889,
                      "group_accuracy": 79.16666666666667,
                      "group_errors": 120,
                      "hand_pred_pct": 45.833333333333336,
                      "hand_to_other": 72,
                      "left_hits": 83,
                      "nll_group": 0.43505617302114463,
                      "nll_within": 0.30993268248929007,
                      "other_to_hand": 48,
                      "right_hits": 119,
                      "true_hand_direct": 89.23611111111111,
                      "within_auc": 95.62837577160494,
                      "within_blocked": 98,
                      "within_correct": 504,
                      "within_errors_saved": -50
                    },
                    "macro_f1_pct": 70.204897214243,
                    "minimum_count_errors": 75,
                    "nll": 0.7449888555104347,
                    "pairwise_auc": {
                      "0-1": 0.9760320216049383,
                      "0-2": 0.9307002314814815,
                      "0-3": 0.9769000771604939,
                      "1-2": 0.9499421296296297,
                      "1-3": 0.9595871913580247,
                      "2-3": 0.9365354938271605
                    },
                    "recall_pct": {
                      "0": 57.638888888888886,
                      "1": 82.63888888888889,
                      "2": 57.638888888888886,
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
                "seed9-outer8": {
                  "C": {
                    "brier": 0.5227389248168426,
                    "confusion": [
                      [
                        79,
                        57,
                        7,
                        1
                      ],
                      [
                        2,
                        86,
                        37,
                        19
                      ],
                      [
                        8,
                        25,
                        88,
                        23
                      ],
                      [
                        2,
                        3,
                        23,
                        116
                      ]
                    ],
                    "correct": 369,
                    "counts": [
                      91,
                      171,
                      155,
                      159
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.513888888888889,
                      "cross_errors_saved": -102,
                      "feet_tongue_direct": 81.94444444444444,
                      "group_accuracy": 82.29166666666667,
                      "group_errors": 102,
                      "hand_pred_pct": 45.486111111111114,
                      "hand_to_other": 64,
                      "left_hits": 79,
                      "nll_group": 0.6004647030097661,
                      "nll_within": 0.5299943482666011,
                      "other_to_hand": 38,
                      "right_hits": 86,
                      "true_hand_direct": 74.65277777777777,
                      "within_auc": 91.33873456790124,
                      "within_blocked": 82,
                      "within_correct": 451,
                      "within_errors_saved": -105
                    },
                    "macro_f1_pct": 64.31693754405582,
                    "minimum_count_errors": 53,
                    "nll": 1.130459051276367,
                    "pairwise_auc": {
                      "0-1": 0.9206211419753086,
                      "0-2": 0.9655671296296297,
                      "0-3": 0.9972511574074074,
                      "1-2": 0.8241222993827161,
                      "1-3": 0.9432870370370371,
                      "2-3": 0.9061535493827161
                    },
                    "recall_pct": {
                      "0": 54.861111111111114,
                      "1": 59.72222222222222,
                      "2": 61.111111111111114,
                      "3": 80.55555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "Cw": {
                    "brier": 0.5034874953299575,
                    "confusion": [
                      [
                        74,
                        63,
                        5,
                        2
                      ],
                      [
                        1,
                        104,
                        25,
                        14
                      ],
                      [
                        6,
                        30,
                        83,
                        25
                      ],
                      [
                        2,
                        8,
                        15,
                        119
                      ]
                    ],
                    "correct": 380,
                    "counts": [
                      83,
                      205,
                      128,
                      160
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.0,
                      "cross_errors_saved": -92,
                      "feet_tongue_direct": 81.94444444444444,
                      "group_accuracy": 84.02777777777777,
                      "group_errors": 92,
                      "hand_pred_pct": 50.0,
                      "hand_to_other": 46,
                      "left_hits": 74,
                      "nll_group": 0.5096869601040231,
                      "nll_within": 0.5306005988650565,
                      "other_to_hand": 46,
                      "right_hits": 104,
                      "true_hand_direct": 75.34722222222223,
                      "within_auc": 93.24363425925925,
                      "within_blocked": 73,
                      "within_correct": 453,
                      "within_errors_saved": -104
                    },
                    "macro_f1_pct": 66.02899430064345,
                    "minimum_count_errors": 77,
                    "nll": 1.0402875589690797,
                    "pairwise_auc": {
                      "0-1": 0.9332079475308642,
                      "0-2": 0.9740065586419753,
                      "0-3": 0.9976369598765432,
                      "1-2": 0.8422550154320988,
                      "1-3": 0.9490258487654321,
                      "2-3": 0.931664737654321
                    },
                    "recall_pct": {
                      "0": 51.388888888888886,
                      "1": 72.22222222222223,
                      "2": 57.638888888888886,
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
                    "brier": 0.47898536591642177,
                    "confusion": [
                      [
                        97,
                        42,
                        4,
                        1
                      ],
                      [
                        3,
                        84,
                        34,
                        23
                      ],
                      [
                        10,
                        21,
                        88,
                        25
                      ],
                      [
                        4,
                        2,
                        13,
                        125
                      ]
                    ],
                    "correct": 394,
                    "counts": [
                      114,
                      149,
                      139,
                      174
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.340277777777778,
                      "cross_errors_saved": -99,
                      "feet_tongue_direct": 84.02777777777777,
                      "group_accuracy": 82.8125,
                      "group_errors": 99,
                      "hand_pred_pct": 45.65972222222222,
                      "hand_to_other": 62,
                      "left_hits": 97,
                      "nll_group": 0.6346971738408984,
                      "nll_within": 0.49877700398070346,
                      "other_to_hand": 37,
                      "right_hits": 84,
                      "true_hand_direct": 78.47222222222223,
                      "within_auc": 91.2254050925926,
                      "within_blocked": 74,
                      "within_correct": 468,
                      "within_errors_saved": -83
                    },
                    "macro_f1_pct": 68.33471183269067,
                    "minimum_count_errors": 35,
                    "nll": 1.1334741778216018,
                    "pairwise_auc": {
                      "0-1": 0.9018132716049383,
                      "0-2": 0.9665798611111112,
                      "0-3": 0.9967689043209876,
                      "1-2": 0.8374324845679012,
                      "1-3": 0.9446855709876543,
                      "2-3": 0.9226948302469136
                    },
                    "recall_pct": {
                      "0": 67.36111111111111,
                      "1": 58.333333333333336,
                      "2": 61.111111111111114,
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
                    "brier": 0.46602761510511154,
                    "confusion": [
                      [
                        98,
                        39,
                        5,
                        2
                      ],
                      [
                        2,
                        85,
                        41,
                        16
                      ],
                      [
                        10,
                        24,
                        89,
                        21
                      ],
                      [
                        2,
                        1,
                        15,
                        126
                      ]
                    ],
                    "correct": 398,
                    "counts": [
                      112,
                      149,
                      150,
                      165
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.6875,
                      "cross_errors_saved": -101,
                      "feet_tongue_direct": 86.11111111111111,
                      "group_accuracy": 82.46527777777777,
                      "group_errors": 101,
                      "hand_pred_pct": 45.3125,
                      "hand_to_other": 64,
                      "left_hits": 98,
                      "nll_group": 0.5808443365431967,
                      "nll_within": 0.46640453900722334,
                      "other_to_hand": 37,
                      "right_hits": 85,
                      "true_hand_direct": 80.90277777777777,
                      "within_auc": 92.52748842592592,
                      "within_blocked": 83,
                      "within_correct": 481,
                      "within_errors_saved": -77
                    },
                    "macro_f1_pct": 69.17014839025673,
                    "minimum_count_errors": 32,
                    "nll": 1.0472488755504201,
                    "pairwise_auc": {
                      "0-1": 0.9240933641975309,
                      "0-2": 0.9671585648148148,
                      "0-3": 0.9961902006172839,
                      "1-2": 0.8451003086419753,
                      "1-3": 0.9461323302469136,
                      "2-3": 0.9264564043209876
                    },
                    "recall_pct": {
                      "0": 68.05555555555556,
                      "1": 59.02777777777778,
                      "2": 61.80555555555556,
                      "3": 87.5
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "W": {
                    "brier": 0.45706017791077336,
                    "confusion": [
                      [
                        97,
                        42,
                        4,
                        1
                      ],
                      [
                        3,
                        94,
                        24,
                        23
                      ],
                      [
                        10,
                        24,
                        84,
                        26
                      ],
                      [
                        3,
                        3,
                        11,
                        127
                      ]
                    ],
                    "correct": 402,
                    "counts": [
                      113,
                      163,
                      123,
                      177
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.0833333333333335,
                      "cross_errors_saved": -92,
                      "feet_tongue_direct": 84.72222222222223,
                      "group_accuracy": 84.02777777777777,
                      "group_errors": 92,
                      "hand_pred_pct": 47.916666666666664,
                      "hand_to_other": 52,
                      "left_hits": 97,
                      "nll_group": 0.541309732382939,
                      "nll_within": 0.45299727992427335,
                      "other_to_hand": 40,
                      "right_hits": 94,
                      "true_hand_direct": 80.20833333333333,
                      "within_auc": 93.23640046296296,
                      "within_blocked": 73,
                      "within_correct": 475,
                      "within_errors_saved": -82
                    },
                    "macro_f1_pct": 69.6933101276371,
                    "minimum_count_errors": 52,
                    "nll": 0.9943070123072124,
                    "pairwise_auc": {
                      "0-1": 0.9231288580246914,
                      "0-2": 0.9681712962962963,
                      "0-3": 0.9977334104938271,
                      "1-2": 0.8532986111111112,
                      "1-3": 0.9487847222222222,
                      "2-3": 0.9415991512345679
                    },
                    "recall_pct": {
                      "0": 67.36111111111111,
                      "1": 65.27777777777777,
                      "2": 58.333333333333336,
                      "3": 88.19444444444444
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
                "W-Cw": false,
                "W-M4": false,
                "W-P": true
              },
              "interpretation": {
                "expansion_reviewable": false,
                "interaction_pp": {
                  "by_person": {
                    "0": 1.3020833333333333,
                    "1": 2.34375,
                    "2": -1.7361111111111112,
                    "3": 0.1736111111111111,
                    "4": -5.729166666666667,
                    "5": 3.5590277777777777,
                    "6": 5.642361111111111,
                    "7": -1.7361111111111112,
                    "8": -1.9097222222222223
                  },
                  "by_seed": {
                    "8": -2.025462962962963,
                    "9": 2.4498456790123457
                  },
                  "leave_one_out_pp": {
                    "0": 0.0759548611111111,
                    "1": -0.054253472222222224,
                    "2": 0.4557291666666667,
                    "3": 0.2170138888888889,
                    "4": 0.9548611111111112,
                    "5": -0.20616319444444445,
                    "6": -0.4665798611111111,
                    "7": 0.4557291666666667,
                    "8": 0.4774305555555556
                  },
                  "mean": 0.21219135802469136
                },
                "left_cost_review": false,
                "mechanism": false,
                "primary_gates": false,
                "simple_guard": true,
                "specific_support": false,
                "whole_utility": false
              },
              "outcome": "NO_SIGNAL",
              "peak_mib": {
                "C": 1573,
                "Cw": 1573,
                "M4": 1333,
                "P": 1593,
                "W": 1593
              },
              "secondary_differences": {
                "abs_hand_bias_pp_Cw-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 5.555555555555555,
                    "1": 1.5625,
                    "2": 1.9965277777777777,
                    "3": 3.90625,
                    "4": -3.8194444444444446,
                    "5": 3.3854166666666665,
                    "6": -2.7777777777777777,
                    "7": -2.6909722222222223,
                    "8": -1.7361111111111112
                  },
                  "by_seed": {
                    "8": 1.7554012345679013,
                    "9": -0.5594135802469136
                  },
                  "mean": 0.5979938271604939
                },
                "abs_hand_bias_pp_P-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.3472222222222222,
                    "1": 7.899305555555555,
                    "2": 0.8680555555555556,
                    "3": 16.319444444444443,
                    "4": 1.8229166666666667,
                    "5": 6.770833333333333,
                    "6": 17.881944444444443,
                    "7": -1.3888888888888888,
                    "8": -1.0416666666666667
                  },
                  "by_seed": {
                    "8": 4.552469135802469,
                    "9": 6.28858024691358
                  },
                  "mean": 5.4205246913580245
                },
                "abs_hand_bias_pp_W-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.5208333333333334,
                    "1": 3.5590277777777777,
                    "2": 2.2569444444444446,
                    "3": 9.375,
                    "4": -4.166666666666667,
                    "5": 0.78125,
                    "6": 8.680555555555555,
                    "7": 0.5208333333333334,
                    "8": -2.7777777777777777
                  },
                  "by_seed": {
                    "8": 0.8101851851851852,
                    "9": 3.125
                  },
                  "mean": 1.9675925925925926
                },
                "abs_hand_bias_pp_W-Cw": {
                  "both_positive": false,
                  "by_person": {
                    "0": -6.076388888888889,
                    "1": 1.9965277777777777,
                    "2": 0.2604166666666667,
                    "3": 5.46875,
                    "4": -0.3472222222222222,
                    "5": -2.6041666666666665,
                    "6": 11.458333333333334,
                    "7": 3.2118055555555554,
                    "8": -1.0416666666666667
                  },
                  "by_seed": {
                    "8": -0.9452160493827161,
                    "9": 3.684413580246914
                  },
                  "mean": 1.3695987654320987
                },
                "abs_hand_bias_pp_W-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -3.5590277777777777,
                    "1": 4.079861111111111,
                    "2": 2.4305555555555554,
                    "3": 3.125,
                    "4": 0.78125,
                    "5": -0.5208333333333334,
                    "6": 6.770833333333333,
                    "7": 2.34375,
                    "8": -1.6493055555555556
                  },
                  "by_seed": {
                    "8": 1.408179012345679,
                    "9": 1.6589506172839505
                  },
                  "mean": 1.5335648148148149
                },
                "abs_hand_bias_pp_W-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.1736111111111111,
                    "1": -4.340277777777778,
                    "2": 1.3888888888888888,
                    "3": -6.944444444444445,
                    "4": -5.989583333333333,
                    "5": -5.989583333333333,
                    "6": -9.20138888888889,
                    "7": 1.9097222222222223,
                    "8": -1.7361111111111112
                  },
                  "by_seed": {
                    "8": -3.742283950617284,
                    "9": -3.1635802469135803
                  },
                  "mean": -3.452932098765432
                },
                "cross_errors_saved_Cw-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -13.0,
                    "1": 1.0,
                    "2": -3.5,
                    "3": 7.5,
                    "4": 19.0,
                    "5": -9.5,
                    "6": 3.0,
                    "7": -5.5,
                    "8": 4.0
                  },
                  "by_seed": {
                    "8": 3.0,
                    "9": -2.3333333333333335
                  },
                  "mean": 0.3333333333333333
                },
                "cross_errors_saved_P-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 11.0,
                    "1": -24.5,
                    "2": 4.0,
                    "3": -12.0,
                    "4": -7.5,
                    "5": -17.0,
                    "6": -67.0,
                    "7": 5.0,
                    "8": 0.0
                  },
                  "by_seed": {
                    "8": -10.0,
                    "9": -14.0
                  },
                  "mean": -12.0
                },
                "cross_errors_saved_W-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.0,
                    "1": -5.5,
                    "2": -4.0,
                    "3": -2.0,
                    "4": 19.0,
                    "5": -7.5,
                    "6": -31.0,
                    "7": -4.0,
                    "8": 5.0
                  },
                  "by_seed": {
                    "8": -2.0,
                    "9": -4.888888888888889
                  },
                  "mean": -3.4444444444444446
                },
                "cross_errors_saved_W-Cw": {
                  "both_positive": false,
                  "by_person": {
                    "0": 12.0,
                    "1": -6.5,
                    "2": -0.5,
                    "3": -9.5,
                    "4": 0.0,
                    "5": 2.0,
                    "6": -34.0,
                    "7": 1.5,
                    "8": 1.0
                  },
                  "by_seed": {
                    "8": -5.0,
                    "9": -2.5555555555555554
                  },
                  "mean": -3.7777777777777777
                },
                "cross_errors_saved_W-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.5,
                    "1": -15.5,
                    "2": 3.0,
                    "3": -3.0,
                    "4": -4.5,
                    "5": -2.0,
                    "6": -26.0,
                    "7": 1.5,
                    "8": 1.5
                  },
                  "by_seed": {
                    "8": -5.888888888888889,
                    "9": -3.7777777777777777
                  },
                  "mean": -4.833333333333333
                },
                "cross_errors_saved_W-P": {
                  "both_positive": true,
                  "by_person": {
                    "0": -12.0,
                    "1": 19.0,
                    "2": -8.0,
                    "3": 10.0,
                    "4": 26.5,
                    "5": 9.5,
                    "6": 36.0,
                    "7": -9.0,
                    "8": 5.0
                  },
                  "by_seed": {
                    "8": 8.0,
                    "9": 9.11111111111111
                  },
                  "mean": 8.555555555555555
                },
                "feet_tongue_direct_Cw-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -2.2569444444444446,
                    "1": 0.6944444444444444,
                    "2": 0.0,
                    "3": -0.1736111111111111,
                    "4": 12.67361111111111,
                    "5": 1.7361111111111112,
                    "6": -2.2569444444444446,
                    "7": -1.0416666666666667,
                    "8": -1.3888888888888888
                  },
                  "by_seed": {
                    "8": 2.8549382716049383,
                    "9": -1.0802469135802468
                  },
                  "mean": 0.8873456790123457
                },
                "feet_tongue_direct_P-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.6944444444444444,
                    "1": 0.3472222222222222,
                    "2": -1.7361111111111112,
                    "3": -1.3888888888888888,
                    "4": 15.79861111111111,
                    "5": -3.298611111111111,
                    "6": -4.513888888888889,
                    "7": 1.0416666666666667,
                    "8": 4.340277777777778
                  },
                  "by_seed": {
                    "8": 2.970679012345679,
                    "9": -0.46296296296296297
                  },
                  "mean": 1.253858024691358
                },
                "feet_tongue_direct_W-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.1736111111111111,
                    "1": 1.2152777777777777,
                    "2": 0.3472222222222222,
                    "3": 0.1736111111111111,
                    "4": 17.36111111111111,
                    "5": -0.1736111111111111,
                    "6": -2.4305555555555554,
                    "7": 2.0833333333333335,
                    "8": 1.5625
                  },
                  "by_seed": {
                    "8": 3.9737654320987654,
                    "9": 0.46296296296296297
                  },
                  "mean": 2.2183641975308643
                },
                "feet_tongue_direct_W-Cw": {
                  "both_positive": true,
                  "by_person": {
                    "0": 2.0833333333333335,
                    "1": 0.5208333333333334,
                    "2": 0.3472222222222222,
                    "3": 0.3472222222222222,
                    "4": 4.6875,
                    "5": -1.9097222222222223,
                    "6": -0.1736111111111111,
                    "7": 3.125,
                    "8": 2.951388888888889
                  },
                  "by_seed": {
                    "8": 1.1188271604938271,
                    "9": 1.5432098765432098
                  },
                  "mean": 1.3310185185185186
                },
                "feet_tongue_direct_W-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 5.034722222222222,
                    "1": 0.8680555555555556,
                    "2": 0.6944444444444444,
                    "3": -1.0416666666666667,
                    "4": 2.4305555555555554,
                    "5": 0.1736111111111111,
                    "6": -0.3472222222222222,
                    "7": 0.6944444444444444,
                    "8": 1.0416666666666667
                  },
                  "by_seed": {
                    "8": 1.3503086419753085,
                    "9": 0.7716049382716049
                  },
                  "mean": 1.060956790123457
                },
                "feet_tongue_direct_W-P": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.8680555555555556,
                    "1": 0.8680555555555556,
                    "2": 2.0833333333333335,
                    "3": 1.5625,
                    "4": 1.5625,
                    "5": 3.125,
                    "6": 2.0833333333333335,
                    "7": 1.0416666666666667,
                    "8": -2.7777777777777777
                  },
                  "by_seed": {
                    "8": 1.0030864197530864,
                    "9": 0.9259259259259259
                  },
                  "mean": 0.9645061728395061
                },
                "group_accuracy_Cw-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -2.2569444444444446,
                    "1": 0.1736111111111111,
                    "2": -0.6076388888888888,
                    "3": 1.3020833333333333,
                    "4": 3.298611111111111,
                    "5": -1.6493055555555556,
                    "6": 0.5208333333333334,
                    "7": -0.9548611111111112,
                    "8": 0.6944444444444444
                  },
                  "by_seed": {
                    "8": 0.5208333333333334,
                    "9": -0.4050925925925926
                  },
                  "mean": 0.05787037037037037
                },
                "group_accuracy_P-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.9097222222222223,
                    "1": -4.253472222222222,
                    "2": 0.6944444444444444,
                    "3": -2.0833333333333335,
                    "4": -1.3020833333333333,
                    "5": -2.951388888888889,
                    "6": -11.631944444444445,
                    "7": 0.8680555555555556,
                    "8": 0.0
                  },
                  "by_seed": {
                    "8": -1.7361111111111112,
                    "9": -2.4305555555555554
                  },
                  "mean": -2.0833333333333335
                },
                "group_accuracy_W-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.1736111111111111,
                    "1": -0.9548611111111112,
                    "2": -0.6944444444444444,
                    "3": -0.3472222222222222,
                    "4": 3.298611111111111,
                    "5": -1.3020833333333333,
                    "6": -5.381944444444445,
                    "7": -0.6944444444444444,
                    "8": 0.8680555555555556
                  },
                  "by_seed": {
                    "8": -0.3472222222222222,
                    "9": -0.8487654320987654
                  },
                  "mean": -0.5979938271604939
                },
                "group_accuracy_W-Cw": {
                  "both_positive": false,
                  "by_person": {
                    "0": 2.0833333333333335,
                    "1": -1.1284722222222223,
                    "2": -0.08680555555555555,
                    "3": -1.6493055555555556,
                    "4": 0.0,
                    "5": 0.3472222222222222,
                    "6": -5.902777777777778,
                    "7": 0.2604166666666667,
                    "8": 0.1736111111111111
                  },
                  "by_seed": {
                    "8": -0.8680555555555556,
                    "9": -0.44367283950617287
                  },
                  "mean": -0.6558641975308642
                },
                "group_accuracy_W-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.2604166666666667,
                    "1": -2.6909722222222223,
                    "2": 0.5208333333333334,
                    "3": -0.5208333333333334,
                    "4": -0.78125,
                    "5": -0.3472222222222222,
                    "6": -4.513888888888889,
                    "7": 0.2604166666666667,
                    "8": 0.2604166666666667
                  },
                  "by_seed": {
                    "8": -1.0223765432098766,
                    "9": -0.6558641975308642
                  },
                  "mean": -0.8391203703703703
                },
                "group_accuracy_W-P": {
                  "both_positive": true,
                  "by_person": {
                    "0": -2.0833333333333335,
                    "1": 3.298611111111111,
                    "2": -1.3888888888888888,
                    "3": 1.7361111111111112,
                    "4": 4.600694444444445,
                    "5": 1.6493055555555556,
                    "6": 6.25,
                    "7": -1.5625,
                    "8": 0.8680555555555556
                  },
                  "by_seed": {
                    "8": 1.3888888888888888,
                    "9": 1.5817901234567902
                  },
                  "mean": 1.4853395061728396
                },
                "group_errors_Cw-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 13.0,
                    "1": -1.0,
                    "2": 3.5,
                    "3": -7.5,
                    "4": -19.0,
                    "5": 9.5,
                    "6": -3.0,
                    "7": 5.5,
                    "8": -4.0
                  },
                  "by_seed": {
                    "8": -3.0,
                    "9": 2.3333333333333335
                  },
                  "mean": -0.3333333333333333
                },
                "group_errors_P-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": -11.0,
                    "1": 24.5,
                    "2": -4.0,
                    "3": 12.0,
                    "4": 7.5,
                    "5": 17.0,
                    "6": 67.0,
                    "7": -5.0,
                    "8": 0.0
                  },
                  "by_seed": {
                    "8": 10.0,
                    "9": 14.0
                  },
                  "mean": 12.0
                },
                "group_errors_W-C": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.0,
                    "1": 5.5,
                    "2": 4.0,
                    "3": 2.0,
                    "4": -19.0,
                    "5": 7.5,
                    "6": 31.0,
                    "7": 4.0,
                    "8": -5.0
                  },
                  "by_seed": {
                    "8": 2.0,
                    "9": 4.888888888888889
                  },
                  "mean": 3.4444444444444446
                },
                "group_errors_W-Cw": {
                  "both_positive": true,
                  "by_person": {
                    "0": -12.0,
                    "1": 6.5,
                    "2": 0.5,
                    "3": 9.5,
                    "4": 0.0,
                    "5": -2.0,
                    "6": 34.0,
                    "7": -1.5,
                    "8": -1.0
                  },
                  "by_seed": {
                    "8": 5.0,
                    "9": 2.5555555555555554
                  },
                  "mean": 3.7777777777777777
                },
                "group_errors_W-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -1.5,
                    "1": 15.5,
                    "2": -3.0,
                    "3": 3.0,
                    "4": 4.5,
                    "5": 2.0,
                    "6": 26.0,
                    "7": -1.5,
                    "8": -1.5
                  },
                  "by_seed": {
                    "8": 5.888888888888889,
                    "9": 3.7777777777777777
                  },
                  "mean": 4.833333333333333
                },
                "group_errors_W-P": {
                  "both_positive": false,
                  "by_person": {
                    "0": 12.0,
                    "1": -19.0,
                    "2": 8.0,
                    "3": -10.0,
                    "4": -26.5,
                    "5": -9.5,
                    "6": -36.0,
                    "7": 9.0,
                    "8": -5.0
                  },
                  "by_seed": {
                    "8": -8.0,
                    "9": -9.11111111111111
                  },
                  "mean": -8.555555555555555
                },
                "hand_pred_pct_Cw-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": -5.902777777777778,
                    "1": -1.5625,
                    "2": -3.732638888888889,
                    "3": 7.552083333333333,
                    "4": -3.8194444444444446,
                    "5": -3.3854166666666665,
                    "6": -2.7777777777777777,
                    "7": 2.6909722222222223,
                    "8": 1.7361111111111112
                  },
                  "by_seed": {
                    "8": -1.253858024691358,
                    "9": -0.7908950617283951
                  },
                  "mean": -1.0223765432098766
                },
                "hand_pred_pct_P-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 3.9930555555555554,
                    "1": -7.899305555555555,
                    "2": -2.6041666666666665,
                    "3": -16.319444444444443,
                    "4": 1.8229166666666667,
                    "5": -6.770833333333333,
                    "6": 17.881944444444443,
                    "7": 7.638888888888889,
                    "8": 1.0416666666666667
                  },
                  "by_seed": {
                    "8": -1.3117283950617284,
                    "9": 1.0416666666666667
                  },
                  "mean": -0.13503086419753085
                },
                "hand_pred_pct_W-C": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.6944444444444444,
                    "1": -3.5590277777777777,
                    "2": -3.298611111111111,
                    "3": -2.4305555555555554,
                    "4": -4.166666666666667,
                    "5": -0.78125,
                    "6": 8.680555555555555,
                    "7": -0.5208333333333334,
                    "8": 2.7777777777777777
                  },
                  "by_seed": {
                    "8": 0.5401234567901234,
                    "9": -1.1188271604938271
                  },
                  "mean": -0.28935185185185186
                },
                "hand_pred_pct_W-Cw": {
                  "both_positive": false,
                  "by_person": {
                    "0": 6.59722222
```
