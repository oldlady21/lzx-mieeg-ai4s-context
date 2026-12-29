# State 阅读分段 36

完整脱敏文件：`ai4s/programs/mvcnet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`093ed5a398310d9e5becd942186041c51e388fb87d426b0459019f9b9c783d1f`。UTF-8 字节范围：[17500000, 18000000) / 32954666。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
al_ce_sample_weighted": 0.30883529782295227
                      }
                    },
                    "selected": {
                      "gradient_l2": 10.728645324707031,
                      "learning_rate": 0.001,
                      "train_acc": 0.9271255060728745,
                      "train_loss": 1.6017011404037476,
                      "val_acc": 0.8870967741935484,
                      "val_ce_original": 0.29607436060905457,
                      "val_ce_sample_weighted": 0.29607436060905457
                    },
                    "selected_epoch": 69,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-Zhou2016-seed0-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 5.339992237091065,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6149797570850202,
                        "train_loss": 3.680346304178238,
                        "val_acc": 0.482258064516129,
                        "val_ce_original": 0.7020324885845184,
                        "val_ce_sample_weighted": 0.7020324885845184
                      },
                      "11-20": {
                        "gradient_l2": 6.51592264175415,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8360323886639677,
                        "train_loss": 2.9184007942676544,
                        "val_acc": 0.6838709677419355,
                        "val_ce_original": 0.5818532168865204,
                        "val_ce_sample_weighted": 0.5818532168865204
                      },
                      "21-30": {
                        "gradient_l2": 9.566305541992188,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8931174089068825,
                        "train_loss": 2.412015414237976,
                        "val_acc": 0.75,
                        "val_ce_original": 0.4604420244693756,
                        "val_ce_sample_weighted": 0.4604420244693756
                      },
                      "81-90": {
                        "gradient_l2": 9.919391250610351,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9323886639676113,
                        "train_loss": 1.5909111231565476,
                        "val_acc": 0.814516129032258,
                        "val_ce_original": 0.35083991289138794,
                        "val_ce_sample_weighted": 0.35083991289138794
                      },
                      "91-100": {
                        "gradient_l2": 11.920631694793702,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9352226720647774,
                        "train_loss": 1.5799782544374465,
                        "val_acc": 0.8241935483870968,
                        "val_ce_original": 0.34913611114025117,
                        "val_ce_sample_weighted": 0.34913611114025117
                      }
                    },
                    "selected": {
                      "gradient_l2": 7.99304723739624,
                      "learning_rate": 0.001,
                      "train_acc": 0.9149797570850202,
                      "train_loss": 1.6204856634140015,
                      "val_acc": 0.8548387096774194,
                      "val_ce_original": 0.3354147672653198,
                      "val_ce_sample_weighted": 0.3354147672653198
                    },
                    "selected_epoch": 99,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-Zhou2016-seed0-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 5.06451005935669,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6266666666666667,
                        "train_loss": 3.673623490333557,
                        "val_acc": 0.5734375,
                        "val_ce_original": 0.6708928763866424,
                        "val_ce_sample_weighted": 0.6708928763866424
                      },
                      "11-20": {
                        "gradient_l2": 6.246622562408447,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8305882352941175,
                        "train_loss": 2.8678712487220763,
                        "val_acc": 0.8328125,
                        "val_ce_original": 0.5249611347913742,
                        "val_ce_sample_weighted": 0.5249611347913742
                      },
                      "21-30": {
                        "gradient_l2": 8.600282192230225,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8839215686274511,
                        "train_loss": 2.323517549037933,
                        "val_acc": 0.8859375,
                        "val_ce_original": 0.3938244432210922,
                        "val_ce_sample_weighted": 0.3938244432210922
                      },
                      "81-90": {
                        "gradient_l2": 10.198224639892578,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9250980392156863,
                        "train_loss": 1.5975799053907394,
                        "val_acc": 0.8828125,
                        "val_ce_original": 0.2795857548713684,
                        "val_ce_sample_weighted": 0.2795857548713684
                      },
                      "91-100": {
                        "gradient_l2": 10.141502714157104,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.935686274509804,
                        "train_loss": 1.5427442610263824,
                        "val_acc": 0.896875,
                        "val_ce_original": 0.27727730870246886,
                        "val_ce_sample_weighted": 0.27727730870246886
                      }
                    },
                    "selected": {
                      "gradient_l2": 6.441466331481934,
                      "learning_rate": 0.001,
                      "train_acc": 0.9411764705882353,
                      "train_loss": 1.4948738515377045,
                      "val_acc": 0.921875,
                      "val_ce_original": 0.27088984847068787,
                      "val_ce_sample_weighted": 0.27088984847068787
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-Zhou2016-seed4-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 7.449706888198852,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.652155172413793,
                        "train_loss": 3.651440054178238,
                        "val_acc": 0.5844827586206897,
                        "val_ce_original": 0.6862193286418915,
                        "val_ce_sample_weighted": 0.6862193286418915
                      },
                      "11-20": {
                        "gradient_l2": 8.643705940246582,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8413793103448276,
                        "train_loss": 2.881818103790283,
                        "val_acc": 0.810344827586207,
                        "val_ce_original": 0.5419683307409286,
                        "val_ce_sample_weighted": 0.5419683307409286
                      },
                      "21-30": {
                        "gradient_l2": 11.907798767089844,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.875,
                        "train_loss": 2.387387031316757,
                        "val_acc": 0.8775862068965516,
                        "val_ce_original": 0.403483510017395,
                        "val_ce_sample_weighted": 0.403483510017395
                      },
                      "81-90": {
                        "gradient_l2": 13.035813856124879,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.921551724137931,
                        "train_loss": 1.6330431014299394,
                        "val_acc": 0.903448275862069,
                        "val_ce_original": 0.2629810482263565,
                        "val_ce_sample_weighted": 0.2629810482263565
                      },
                      "91-100": {
                        "gradient_l2": 14.566491794586181,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.921551724137931,
                        "train_loss": 1.6257054179906845,
                        "val_acc": 0.8879310344827586,
                        "val_ce_original": 0.2671601802110672,
                        "val_ce_sample_weighted": 0.2671601802110672
                      }
                    },
                    "selected": {
                      "gradient_l2": 26.578536987304688,
                      "learning_rate": 0.001,
                      "train_acc": 0.9137931034482759,
                      "train_loss": 1.663320004940033,
                      "val_acc": 0.9482758620689655,
                      "val_ce_original": 0.25057336688041687,
                      "val_ce_sample_weighted": 0.25057336688041687
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-Zhou2016-seed4-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 6.203114223480225,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6323886639676114,
                        "train_loss": 3.657974290847778,
                        "val_acc": 0.4919354838709678,
                        "val_ce_original": 0.694303673505783,
                        "val_ce_sample_weighted": 0.694303673505783
                      },
                      "11-20": {
                        "gradient_l2": 7.299798488616943,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8323886639676112,
                        "train_loss": 2.814162939786911,
                        "val_acc": 0.7677419354838708,
                        "val_ce_original": 0.5509193152189255,
                        "val_ce_sample_weighted": 0.5509193152189255
                      },
                      "21-30": {
                        "gradient_l2": 11.810601329803466,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8825910931174089,
                        "train_loss": 2.2844534814357758,
                        "val_acc": 0.8709677419354838,
                        "val_ce_original": 0.3971347063779831,
                        "val_ce_sample_weighted": 0.3971347063779831
                      },
                      "81-90": {
                        "gradient_l2": 13.620279598236085,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9364372469635628,
                        "train_loss": 1.5849660247564317,
                        "val_acc": 0.8774193548387096,
                        "val_ce_original": 0.2671775758266449,
                        "val_ce_sample_weighted": 0.2671775758266449
                      },
                      "91-100": {
                        "gradient_l2": 13.767123651504516,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9271255060728745,
                        "train_loss": 1.5331160873174667,
                        "val_acc": 0.8870967741935484,
                        "val_ce_original": 0.25730555802583693,
                        "val_ce_sample_weighted": 0.25730555802583693
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.52051067352295,
                      "learning_rate": 0.001,
                      "train_acc": 0.9190283400809717,
                      "train_loss": 1.63204425573349,
                      "val_acc": 0.9193548387096774,
                      "val_ce_original": 0.26817089319229126,
                      "val_ce_sample_weighted": 0.26817089319229126
                    },
                    "selected_epoch": 65,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-Zhou2016-seed4-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 6.59982705116272,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6222672064777328,
                        "train_loss": 3.722424656152725,
                        "val_acc": 0.5145161290322581,
                        "val_ce_original": 0.7001493513584137,
                        "val_ce_sample_weighted": 0.7001493513584137
                      },
                      "11-20": {
                        "gradient_l2": 7.47676157951355,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8052631578947368,
                        "train_loss": 2.9615814626216888,
                        "val_acc": 0.8016129032258064,
                        "val_ce_original": 0.5639183610677719,
                        "val_ce_sample_weighted": 0.5639183610677719
                      },
                      "21-30": {
                        "gradient_l2": 9.522732734680176,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8668016194331983,
                        "train_loss": 2.4531640470027924,
                        "val_acc": 0.8629032258064516,
                        "val_ce_original": 0.4226102501153946,
                        "val_ce_sample_weighted": 0.4226102501153946
                      },
                      "81-90": {
                        "gradient_l2": 11.566376972198487,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9117408906882591,
                        "train_loss": 1.703142872452736,
                        "val_acc": 0.8951612903225806,
                        "val_ce_original": 0.26748980581760406,
                        "val_ce_sample_weighted": 0.26748980581760406
                      },
                      "91-100": {
                        "gradient_l2": 11.628401374816894,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9198380566801619,
                        "train_loss": 1.6788376718759537,
                        "val_acc": 0.8983870967741936,
                        "val_ce_original": 0.2646638333797455,
                        "val_ce_sample_weighted": 0.2646638333797455
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.420040130615234,
                      "learning_rate": 0.001,
                      "train_acc": 0.8906882591093117,
                      "train_loss": 2.1601181626319885,
                      "val_acc": 0.9354838709677419,
                      "val_ce_original": 0.33642032742500305,
                      "val_ce_sample_weighted": 0.33642032742500305
                    },
                    "selected_epoch": 39,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-Zhou2016-seed4-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 5.380147695541382,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6298039215686274,
                        "train_loss": 3.694966822862625,
                        "val_acc": 0.5359375,
                        "val_ce_original": 0.6895041644573212,
                        "val_ce_sample_weighted": 0.6895041644573212
                      },
                      "11-20": {
                        "gradient_l2": 6.676925230026245,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8262745098039215,
                        "train_loss": 2.890876829624176,
                        "val_acc": 0.6625,
                        "val_ce_original": 0.5826192885637284,
                        "val_ce_sample_weighted": 0.5826192885637284
                      },
                      "21-30": {
                        "gradient_l2": 8.548117876052856,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8784313725490197,
                        "train_loss": 2.3517311692237852,
                        "val_acc": 0.8421875,
                        "val_ce_original": 0.42157133519649503,
                        "val_ce_sample_weighted": 0.42157133519649503
                      },
                      "81-90": {
                        "gradient_l2": 9.795480966567993,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8988235294117647,
                        "train_loss": 1.6660503834486007,
                        "val_acc": 0.9109375,
                        "val_ce_original": 0.2591652274131775,
                        "val_ce_sample_weighted": 0.2591652274131775
                      },
                      "91-100": {
                        "gradient_l2": 7.867681503295898,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9235294117647059,
                        "train_loss": 1.6045975506305694,
                        "val_acc": 0.903125,
                        "val_ce_original": 0.2512398898601532,
                        "val_ce_sample_weighted": 0.2512398898601532
                      }
                    },
                    "selected": {
                      "gradient_l2": 8.111019134521484,
                      "learning_rate": 0.001,
                      "train_acc": 0.8784313725490196,
                      "train_loss": 2.1285194158554077,
                      "val_acc": 0.953125,
                      "val_ce_original": 0.34465038776397705,
                      "val_ce_sample_weighted": 0.34465038776397705
                    },
                    "selected_epoch": 34,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-Zhou2016-seed0-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 6.825406122207641,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6741379310344827,
                        "train_loss": 3.569143933057785,
                        "val_acc": 0.5258620689655173,
                        "val_ce_original": 0.6931524276733398,
                        "val_ce_sample_weighted": 0.6931524276733398
                      },
                      "11-20": {
                        "gradient_l2": 8.35879054069519,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8590517241379312,
                        "train_loss": 2.728094220161438,
                        "val_acc": 0.7706896551724138,
                        "val_ce_original": 0.5177382409572602,
                        "val_ce_sample_weighted": 0.5177382409572602
                      },
                      "21-30": {
                        "gradient_l2": 10.395826530456542,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8991379310344827,
                        "train_loss": 2.219247895479202,
                        "val_acc": 0.85,
                        "val_ce_original": 0.37183705270290374,
                        "val_ce_sample_weighted": 0.37183705270290374
                      },
                      "81-90": {
                        "gradient_l2": 11.30545654296875,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9224137931034484,
                        "train_loss": 1.5566768378019333,
                        "val_acc": 0.8551724137931036,
                        "val_ce_original": 0.2840240657329559,
                        "val_ce_sample_weighted": 0.2840240657329559
                      },
                      "91-100": {
                        "gradient_l2": 12.102801704406739,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9362068965517242,
                        "train_loss": 1.4910828560590743,
                        "val_acc": 0.8896551724137931,
                        "val_ce_original": 0.274979704618454,
                        "val_ce_sample_weighted": 0.274979704618454
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.65617561340332,
                      "learning_rate": 0.001,
                      "train_acc": 0.9353448275862069,
                      "train_loss": 1.4526342451572418,
                      "val_acc": 0.9310344827586207,
                      "val_ce_original": 0.26986879110336304,
                      "val_ce_sample_weighted": 0.26986879110336304
                    },
                    "selected_epoch": 94,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-Zhou2016-seed0-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 5.06263918876648,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6012145748987855,
                        "train_loss": 3.6504995226860046,
                        "val_acc": 0.4903225806451613,
                        "val_ce_original": 0.7006669998168945,
                        "val_ce_sample_weighted": 0.7006669998168945
                      },
                      "11-20": {
                        "gradient_l2": 6.04459285736084,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8461538461538461,
                        "train_loss": 2.7915763556957245,
                        "val_acc": 0.7258064516129032,
                        "val_ce_original": 0.5567226439714432,
                        "val_ce_sample_weighted": 0.5567226439714432
                      },
                      "21-30": {
                        "gradient_l2": 9.654654598236084,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8991902834008098,
                        "train_loss": 2.208235114812851,
                        "val_acc": 0.85,
                        "val_ce_original": 0.4039356470108032,
                        "val_ce_sample_weighted": 0.4039356470108032
                      },
                      "81-90": {
                        "gradient_l2": 11.459875392913819,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9457489878542509,
                        "train_loss": 1.4714953780174256,
                        "val_acc": 0.8370967741935484,
                        "val_ce_original": 0.31481544077396395,
                        "val_ce_sample_weighted": 0.31481544077396395
                      },
                      "91-100": {
                        "gradient_l2": 10.480774068832398,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9445344129554656,
                        "train_loss": 1.4364568531513213,
                        "val_acc": 0.835483870967742,
                        "val_ce_original": 0.31078367829322817,
                        "val_ce_sample_weighted": 0.31078367829322817
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.136364936828613,
                      "learning_rate": 0.001,
                      "train_acc": 0.9190283400809717,
                      "train_loss": 1.8585799932479858,
                      "val_acc": 0.8870967741935484,
                      "val_ce_original": 0.34608718752861023,
                      "val_ce_sample_weighted": 0.34608718752861023
                    },
                    "selected_epoch": 38,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-Zhou2016-seed0-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 4.855852222442627,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6076923076923076,
                        "train_loss": 3.6842319071292877,
                        "val_acc": 0.5145161290322581,
                        "val_ce_original": 0.7004180133342743,
                        "val_ce_sample_weighted": 0.7004180133342743
                      },
                      "11-20": {
                        "gradient_l2": 6.05625057220459,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8352226720647774,
                        "train_loss": 2.886166113615036,
                        "val_acc": 0.7080645161290323,
                        "val_ce_original": 0.5668474346399307,
                        "val_ce_sample_weighted": 0.5668474346399307
                      },
                      "21-30": {
                        "gradient_l2": 9.009523344039916,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8923076923076924,
                        "train_loss": 2.3946002066135406,
                        "val_acc": 0.7709677419354838,
                        "val_ce_original": 0.44653483033180236,
                        "val_ce_sample_weighted": 0.44653483033180236
                      },
                      "81-90": {
                        "gradient_l2": 8.689135551452637,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.92834008097166,
                        "train_loss": 1.580433189868927,
                        "val_acc": 0.832258064516129,
                        "val_ce_original": 0.34197263419628143,
                        "val_ce_sample_weighted": 0.34197263419628143
                      },
                      "91-100": {
                        "gradient_l2": 9.450142431259156,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9408906882591094,
                        "train_loss": 1.5532469391822814,
                        "val_acc": 0.832258064516129,
                        "val_ce_original": 0.3421993672847748,
                        "val_ce_sample_weighted": 0.3421993672847748
                      }
                    },
                    "selected": {
                      "gradient_l2": 9.795339584350586,
                      "learning_rate": 0.001,
                      "train_acc": 0.9068825910931174,
                      "train_loss": 1.7420173287391663,
                      "val_acc": 0.9032258064516129,
                      "val_ce_original": 0.3356570601463318,
                      "val_ce_sample_weighted": 0.3356570601463318
                    },
                    "selected_epoch": 64,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-Zhou2016-seed0-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 4.87457046508789,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6109803921568627,
                        "train_loss": 3.6795667827129366,
                        "val_acc": 0.5671875,
                        "val_ce_original": 0.6694419920444489,
                        "val_ce_sample_weighted": 0.6694419920444489
                      },
                      "11-20": {
                        "gradient_l2": 5.853547477722168,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8231372549019607,
                        "train_loss": 2.903235602378845,
                        "val_acc": 0.8109375,
                        "val_ce_original": 0.5369919061660766,
                        "val_ce_sample_weighted": 0.5369919061660766
                      },
                      "21-30": {
                        "gradient_l2": 8.038053798675538,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8784313725490197,
                        "train_loss": 2.332157200574875,
                        "val_acc": 0.8828125,
                        "val_ce_original": 0.39330154955387114,
                        "val_ce_sample_weighted": 0.39330154955387114
                      },
                      "81-90": {
                        "gradient_l2": 10.020347118377686,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9349019607843138,
                        "train_loss": 1.5927846401929855,
                        "val_acc": 0.8671875,
                        "val_ce_original": 0.2996482878923416,
                        "val_ce_sample_weighted": 0.2996482878923416
                      },
                      "91-100": {
                        "gradient_l2": 10.140306091308593,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9380392156862746,
                        "train_loss": 1.5402961015701293,
                        "val_acc": 0.8859375,
                        "val_ce_original": 0.2950828313827515,
                        "val_ce_sample_weighted": 0.2950828313827515
                      }
                    },
                    "selected": {
                      "gradient_l2": 6.541599750518799,
                      "learning_rate": 0.001,
                      "train_acc": 0.9490196078431372,
                      "train_loss": 1.4168604910373688,
                      "val_acc": 0.90625,
                      "val_ce_original": 0.2869226634502411,
                      "val_ce_sample_weighted": 0.2869226634502411
                    },
                    "selected_epoch": 100,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-Zhou2016-seed4-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 6.946523904800415,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6500000000000001,
                        "train_loss": 3.6442408204078673,
                        "val_acc": 0.5293103448275862,
                        "val_ce_original": 0.6995303630828857,
                        "val_ce_sample_weighted": 0.6995303630828857
                      },
                      "11-20": {
                        "gradient_l2": 8.423730611801147,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8387931034482758,
                        "train_loss": 2.859630060195923,
                        "val_acc": 0.743103448275862,
                        "val_ce_original": 0.5555016160011291,
                        "val_ce_sample_weighted": 0.5555016160011291
                      },
                      "21-30": {
                        "gradient_l2": 11.471084117889404,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8668103448275861,
                        "train_loss": 2.3819188117980956,
                        "val_acc": 0.8775862068965516,
                        "val_ce_original": 0.41023171246051787,
                        "val_ce_sample_weighted": 0.41023171246051787
                      },
                      "81-90": {
                        "gradient_l2": 12.145578813552856,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9112068965517242,
                        "train_loss": 1.633306360244751,
                        "val_acc": 0.8706896551724137,
                        "val_ce_original": 0.27927384376525877,
                        "val_ce_sample_weighted": 0.27927384376525877
                      },
                      "91-100": {
                        "gradient_l2": 13.804951477050782,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9163793103448276,
                        "train_loss": 1.605123269557953,
                        "val_acc": 0.8810344827586206,
                        "val_ce_original": 0.27743843793869016,
                        "val_ce_sample_weighted": 0.27743843793869016
                      }
                    },
                    "selected": {
                      "gradient_l2": 8.526984214782715,
                      "learning_rate": 0.001,
                      "train_acc": 0.9310344827586207,
                      "train_loss": 1.6808242797851562,
                      "val_acc": 0.9137931034482759,
                      "val_ce_original": 0.28371167182922363,
                      "val_ce_sample_weighted": 0.28371167182922363
                    },
                    "selected_epoch": 79,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-Zhou2016-seed4-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 6.0567409038543705,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6291497975708501,
                        "train_loss": 3.6612294375896455,
                        "val_acc": 0.4645161290322581,
                        "val_ce_original": 0.7024824321269989,
                        "val_ce_sample_weighted": 0.7024824321269989
                      },
                      "11-20": {
                        "gradient_l2": 6.801281499862671,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.820242914979757,
                        "train_loss": 2.7932336390018464,
                        "val_acc": 0.7709677419354838,
                        "val_ce_original": 0.5440210074186325,
                        "val_ce_sample_weighted": 0.5440210074186325
                      },
                      "21-30": {
                        "gradient_l2": 10.431092166900635,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.88582995951417,
                        "train_loss": 2.236882957816124,
                        "val_acc": 0.8725806451612902,
                        "val_ce_original": 0.3821858823299408,
                        "val_ce_sample_weighted": 0.3821858823299408
                      },
                      "81-90": {
                        "gradient_l2": 12.351666736602784,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9307692307692308,
                        "train_loss": 1.5421717137098312,
                        "val_acc": 0.8774193548387096,
                        "val_ce_original": 0.2623575791716576,
                        "val_ce_sample_weighted": 0.2623575791716576
                      },
                      "91-100": {
                        "gradient_l2": 13.069029331207275,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9271255060728745,
                        "train_loss": 1.513886845111847,
                        "val_acc": 0.8838709677419354,
                        "val_ce_original": 0.2538330689072609,
                        "val_ce_sample_weighted": 0.2538330689072609
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.55832290649414,
                      "learning_rate": 0.001,
                      "train_acc": 0.9352226720647774,
                      "train_loss": 1.6603474617004395,
                      "val_acc": 0.9193548387096774,
                      "val_ce_original": 0.2485683709383011,
                      "val_ce_sample_weighted": 0.2485683709383011
                    },
                    "selected_epoch": 61,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-Zhou2016-seed4-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 6.220237302780151,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6327935222672064,
                        "train_loss": 3.6939137876033783,
                        "val_acc": 0.4370967741935484,
                        "val_ce_original": 0.7157876789569855,
                        "val_ce_sample_weighted": 0.7157876789569855
                      },
                      "11-20": {
                        "gradient_l2": 7.412502717971802,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8085020242914981,
                        "train_loss": 2.9005456268787384,
                        "val_acc": 0.7532258064516129,
                        "val_ce_original": 0.568087637424469,
                        "val_ce_sample_weighted": 0.568087637424469
                      },
                      "21-30": {
                        "gradient_l2": 8.526301956176757,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8708502024291498,
                        "train_loss": 2.3954843163490294,
                        "val_acc": 0.8838709677419354,
                        "val_ce_original": 0.41342692673206327,
                        "val_ce_sample_weighted": 0.41342692673206327
                      },
                      "81-90": {
                        "gradient_l2": 9.932716846466064,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9222672064777327,
                        "train_loss": 1.6786945194005967,
                        "val_acc": 0.882258064516129,
                        "val_ce_original": 0.2698572725057602,
                        "val_ce_sample_weighted": 0.2698572725057602
                      },
                      "91-100": {
                        "gradient_l2": 11.04156494140625,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9137651821862347,
                        "train_loss": 1.6732074856758117,
                        "val_acc": 0.8806451612903226,
                        "val_ce_original": 0.2679538905620575,
                        "val_ce_sample_weighted": 0.2679538905620575
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.145620346069336,
                      "learning_rate": 0.001,
                      "train_acc": 0.9352226720647774,
                      "train_loss": 1.6835492849349976,
                      "val_acc": 0.9193548387096774,
                      "val_ce_original": 0.26728564500808716,
                      "val_ce_sample_weighted": 0.26728564500808716
                    },
                    "selected_epoch": 89,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-P-Zhou2016-seed4-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 5.197118663787842,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6188235294117647,
                        "train_loss": 3.691084086894989,
                        "val_acc": 0.4734375,
                        "val_ce_original": 0.6989455282688141,
                        "val_ce_sample_weighted": 0.6989455282688141
                      },
                      "11-20": {
                        "gradient_l2": 6.0082823753356935,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8168627450980391,
                        "train_loss": 2.8929780781269074,
                        "val_acc": 0.6625,
                        "val_ce_original": 0.5882613360881805,
                        "val_ce_sample_weighted": 0.5882613360881805
                      },
                      "21-30": {
                        "gradient_l2": 7.637224006652832,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8792156862745099,
                        "train_loss": 2.326769918203354,
                        "val_acc": 0.8359375,
                        "val_ce_original": 0.4240668714046478,
                        "val_ce_sample_weighted": 0.4240668714046478
                      },
                      "81-90": {
                        "gradient_l2": 9.986740064620971,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9105882352941176,
                        "train_loss": 1.6457358807325364,
                        "val_acc": 0.90625,
                        "val_ce_original": 0.2720760256052017,
                        "val_ce_sample_weighted": 0.2720760256052017
                      },
                      "91-100": {
                        "gradient_l2": 7.2959291458129885,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9172549019607843,
                        "train_loss": 1.602213504910469,
                        "val_acc": 0.90625,
                        "val_ce_original": 0.2658493876457214,
                        "val_ce_sample_weighted": 0.2658493876457214
                      }
                    },
                    "selected": {
                      "gradient_l2": 9.637636184692383,
                      "learning_rate": 0.001,
                      "train_acc": 0.9215686274509803,
                      "train_loss": 1.6025149524211884,
                      "val_acc": 0.9375,
                      "val_ce_original": 0.2615926265716553,
                      "val_ce_sample_weighted": 0.2615926265716553
                    },
                    "selected_epoch": 94,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-Zhou2016-seed0-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 6.8156064510345455,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6849137931034482,
                        "train_loss": 3.555723011493683,
                        "val_acc": 0.5155172413793104,
                        "val_ce_original": 0.6906398713588715,
                        "val_ce_sample_weighted": 0.6906398713588715
                      },
                      "11-20": {
                        "gradient_l2": 8.473791122436523,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8616379310344827,
                        "train_loss": 2.726811558008194,
                        "val_acc": 0.7517241379310343,
                        "val_ce_original": 0.5539552569389343,
                        "val_ce_sample_weighted": 0.5539552569389343
                      },
                      "21-30": {
                        "gradient_l2": 10.579799795150757,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.897844827586207,
                        "train_loss": 2.2095797061920166,
                        "val_acc": 0.8413793103448276,
                        "val_ce_original": 0.3459855705499649,
                        "val_ce_sample_weighted": 0.3459855705499649
                      },
                      "81-90": {
                        "gradient_l2": 12.007001304626465,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9293103448275863,
                        "train_loss": 1.5619901329278947,
                        "val_acc": 0.8551724137931034,
                        "val_ce_original": 0.26049974113702773,
                        "val_ce_sample_weighted": 0.26049974113702773
                      },
                      "91-100": {
                        "gradient_l2": 14.43297781944275,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9379310344827585,
                        "train_loss": 1.5111265897750854,
                        "val_acc": 0.8586206896551725,
                        "val_ce_original": 0.26071690768003464,
                        "val_ce_sample_weighted": 0.26071690768003464
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.999330520629883,
                      "learning_rate": 0.001,
                      "train_acc": 0.9051724137931034,
                      "train_loss": 1.6955186128616333,
                      "val_acc": 0.9137931034482759,
                      "val_ce_original": 0.28270789980888367,
                      "val_ce_sample_weighted": 0.28270789980888367
                    },
                    "selected_epoch": 65,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-Zhou2016-seed0-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 5.052844619750976,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6291497975708502,
                        "train_loss": 3.6480552077293398,
                        "val_acc": 0.5064516129032257,
                        "val_ce_original": 0.6936407923698426,
                        "val_ce_sample_weighted": 0.6936407923698426
                      },
                      "11-20": {
                        "gradient_l2": 6.286868762969971,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8631578947368421,
                        "train_loss": 2.742749720811844,
                        "val_acc": 0.7241935483870968,
                        "val_ce_original": 0.5677853524684906,
                        "val_ce_sample_weighted": 0.5677853524684906
                      },
                      "21-30": {
                        "gradient_l2": 10.037179374694825,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.908906882591093,
                        "train_loss": 2.152989372611046,
                        "val_acc": 0.8451612903225808,
                        "val_ce_original": 0.362528058886528,
                        "val_ce_sample_weighted": 0.362528058886528
                      },
                      "81-90": {
                        "gradient_l2": 12.281754970550537,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9461538461538463,
                        "train_loss": 1.4668376237154006,
                        "val_acc": 0.8338709677419356,
                        "val_ce_original": 0.2824484646320343,
                        "val_ce_sample_weighted": 0.2824484646320343
                      },
                      "91-100": {
                        "gradient_l2": 10.400060844421386,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9461538461538461,
                        "train_loss": 1.4233399510383606,
                        "val_acc": 0.8451612903225806,
                        "val_ce_original": 0.2819876715540886,
                        "val_ce_sample_weighted": 0.2819876715540886
                      }
                    },
                    "selected": {
                      "gradient_l2": 9.170995712280273,
                      "learning_rate": 0.001,
                      "train_acc": 0.9473684210526315,
                      "train_loss": 1.488815188407898,
                      "val_acc": 0.8709677419354839,
                      "val_ce_original": 0.2698388695716858,
                      "val_ce_sample_weighted": 0.2698388695716858
                    },
                    "selected_epoch": 72,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-Zhou2016-seed0-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 5.079822635650634,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.617004048582996,
                        "train_loss": 3.688431030511856,
                        "val_acc": 0.4983870967741935,
                        "val_ce_original": 0.6931528210639953,
                        "val_ce_sample_weighted": 0.6931528210639953
                      },
                      "11-20": {
                        "gradient_l2": 6.039237785339355,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8348178137651822,
                        "train_loss": 2.9063326179981233,
                        "val_acc": 0.6693548387096775,
                        "val_ce_original": 0.5935153812170029,
                        "val_ce_sample_weighted": 0.5935153812170029
                      },
                      "21-30": {
                        "gradient_l2": 8.679507827758789,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8919028340080972,
                        "train_loss": 2.385489398241043,
                        "val_acc": 0.7338709677419355,
                        "val_ce_original": 0.4339306682348251,
                        "val_ce_sample_weighted": 0.4339306682348251
                      },
                      "81-90": {
                        "gradient_l2": 9.556444454193116,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9291497975708503,
                        "train_loss": 1.585824266076088,
                        "val_acc": 0.829032258064516,
                        "val_ce_original": 0.3265333265066147,
                        "val_ce_sample_weighted": 0.3265333265066147
                      },
                      "91-100": {
                        "gradient_l2": 9.605791044235229,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9307692307692307,
                        "train_loss": 1.5591029286384583,
                        "val_acc": 0.814516129032258,
                        "val_ce_original": 0.3290955662727356,
                        "val_ce_sample_weighted": 0.3290955662727356
                      }
                    },
                    "selected": {
                      "gradient_l2": 8.162227630615234,
                      "learning_rate": 0.001,
                      "train_acc": 0.9230769230769231,
                      "train_loss": 1.6101013720035553,
                      "val_acc": 0.8548387096774194,
                      "val_ce_original": 0.32024309039115906,
                      "val_ce_sample_weighted": 0.32024309039115906
                    },
                    "selected_epoch": 74,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-Zhou2016-seed0-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 4.949351072311401,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6305882352941177,
                        "train_loss": 3.685668760538101,
                        "val_acc": 0.5453125,
                        "val_ce_original": 0.6875957608222961,
                        "val_ce_sample_weighted": 0.6875957608222961
                      },
                      "11-20": {
                        "gradient_l2": 6.05985746383667,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8325490196078432,
                        "train_loss": 2.914571911096573,
                        "val_acc": 0.7640625,
                        "val_ce_original": 0.5454239189624787,
                        "val_ce_sample_weighted": 0.5454239189624787
                      },
                      "21-30": {
                        "gradient_l2": 8.27204384803772,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8839215686274511,
                        "train_loss": 2.3110499918460845,
                        "val_acc": 0.853125,
                        "val_ce_original": 0.36023984253406527,
                        "val_ce_sample_weighted": 0.36023984253406527
                      },
                      "81-90": {
                        "gradient_l2": 10.483104991912843,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9274509803921569,
                        "train_loss": 1.598852464556694,
                        "val_acc": 0.8859375,
                        "val_ce_original": 0.2770097374916077,
                        "val_ce_sample_weighted": 0.2770097374916077
                      },
                      "91-100": {
                        "gradient_l2": 8.55677638053894,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9392156862745098,
                        "train_loss": 1.5273671239614486,
                        "val_acc": 0.9015625,
                        "val_ce_original": 0.2724751740694046,
                        "val_ce_sample_weighted": 0.2724751740694046
                      }
                    },
                    "selected": {
                      "gradient_l2": 9.851974487304688,
                      "learning_rate": 0.001,
                      "train_acc": 0.9215686274509803,
                      "train_loss": 1.5509241819381714,
                      "val_acc": 0.921875,
                      "val_ce_original": 0.25738948583602905,
                      "val_ce_sample_weighted": 0.25738948583602905
                    },
                    "selected_epoch": 96,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-Zhou2016-seed4-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 7.332992601394653,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6525862068965517,
                        "train_loss": 3.6610371351242064,
                        "val_acc": 0.5689655172413792,
                        "val_ce_original": 0.6900136232376098,
                        "val_ce_sample_weighted": 0.6900136232376098
                      },
                      "11-20": {
                        "gradient_l2": 8.439025259017944,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.848706896551724,
                        "train_loss": 2.8744940578937532,
                        "val_acc": 0.8120689655172413,
                        "val_ce_original": 0.5535014659166336,
                        "val_ce_sample_weighted": 0.5535014659166336
                      },
                      "21-30": {
                        "gradient_l2": 11.93079595565796,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.881896551724138,
                        "train_loss": 2.3694649219512938,
                        "val_acc": 0.8879310344827586,
                        "val_ce_original": 0.3648715078830719,
                        "val_ce_sample_weighted": 0.3648715078830719
                      },
                      "81-90": {
                        "gradient_l2": 12.4516610622406,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.925862068965517,
                        "train_loss": 1.6503664642572402,
                        "val_acc": 0.8982758620689657,
                        "val_ce_original": 0.2624771729111671,
                        "val_ce_sample_weighted": 0.2624771729111671
                      },
                      "91-100": {
                        "gradient_l2": 14.622987174987793,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9288793103448276,
                        "train_loss": 1.6460829019546508,
                        "val_acc": 0.8689655172413794,
                        "val_ce_original": 0.28058759272098543,
                        "val_ce_sample_weighted": 0.28058759272098543
                      }
                    },
                    "selected": {
                      "gradient_l2": 11.652939796447754,
                      "learning_rate": 0.001,
                      "train_acc": 0.9181034482758621,
                      "train_loss": 1.6112563014030457,
                      "val_acc": 0.9482758620689655,
                      "val_ce_original": 0.2554444670677185,
                      "val_ce_sample_weighted": 0.2554444670677185
                    },
                    "selected_epoch": 89,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-Zhou2016-seed4-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 6.215246772766113,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6457489878542509,
                        "train_loss": 3.652903985977173,
                        "val_acc": 0.5370967741935484,
                        "val_ce_original": 0.6913302958011627,
                        "val_ce_sample_weighted": 0.6913302958011627
                      },
                      "11-20": {
                        "gradient_l2": 7.47416467666626,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8425101214574898,
                        "train_loss": 2.7741532146930696,
                        "val_acc": 0.7870967741935483,
                        "val_ce_original": 0.5682857632637024,
                        "val_ce_sample_weighted": 0.5682857632637024
                      },
                      "21-30": {
                        "gradient_l2": 11.344485759735107,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.894331983805668,
                        "train_loss": 2.2255805402994158,
                        "val_acc": 0.8806451612903226,
                        "val_ce_original": 0.35432774424552915,
                        "val_ce_sample_weighted": 0.35432774424552915
                      },
                      "81-90": {
                        "gradient_l2": 11.997659254074097,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9356275303643725,
                        "train_loss": 1.5454530358314513,
                        "val_acc": 0.8774193548387096,
                        "val_ce_original": 0.24156685173511505,
                        "val_ce_sample_weighted": 0.24156685173511505
                      },
                      "91-100": {
                        "gradient_l2": 11.936102294921875,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9287449392712549,
                        "train_loss": 1.5031539976596833,
                        "val_acc": 0.8838709677419354,
                        "val_ce_original": 0.23783665299415588,
                        "val_ce_sample_weighted": 0.23783665299415588
                      }
                    },
                    "selected": {
                      "gradient_l2": 9.362478256225586,
                      "learning_rate": 0.001,
                      "train_acc": 0.9473684210526315,
                      "train_loss": 1.5179107785224915,
                      "val_acc": 0.9193548387096774,
                      "val_ce_original": 0.20754611492156982,
                      "val_ce_sample_weighted": 0.20754611492156982
                    },
                    "selected_epoch": 81,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-Zhou2016-seed4-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 6.426524448394775,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6238866396761134,
                        "train_loss": 3.7130173325538633,
                        "val_acc": 0.5516129032258065,
                        "val_ce_original": 0.6903440773487091,
                        "val_ce_sample_weighted": 0.6903440773487091
                      },
                      "11-20": {
                        "gradient_l2": 7.085176563262939,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8068825910931174,
                        "train_loss": 2.925235056877136,
                        "val_acc": 0.7983870967741936,
                        "val_ce_original": 0.569079902768135,
                        "val_ce_sample_weighted": 0.569079902768135
                      },
                      "21-30": {
                        "gradient_l2": 7.9737992763519285,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8655870445344129,
                        "train_loss": 2.417473018169403,
                        "val_acc": 0.8870967741935484,
                        "val_ce_original": 0.3855324864387512,
                        "val_ce_sample_weighted": 0.3855324864387512
                      },
                      "81-90": {
                        "gradient_l2": 10.179992485046387,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9093117408906883,
                        "train_loss": 1.6851903706789018,
                        "val_acc": 0.9016129032258065,
                        "val_ce_original": 0.25040471106767653,
                        "val_ce_sample_weighted": 0.25040471106767653
                      },
                      "91-100": {
                        "gradient_l2": 11.264218664169311,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9210526315789475,
                        "train_loss": 1.6715441972017289,
                        "val_acc": 0.9,
                        "val_ce_original": 0.24835770428180695,
                        "val_ce_sample_weighted": 0.24835770428180695
                      }
                    },
                    "selected": {
                      "gradient_l2": 8.8701810836792,
                      "learning_rate": 0.001,
                      "train_acc": 0.9230769230769231,
                      "train_loss": 1.650866061449051,
                      "val_acc": 0.9354838709677419,
                      "val_ce_original": 0.2355036586523056,
                      "val_ce_sample_weighted": 0.2355036586523056
                    },
                    "selected_epoch": 100,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S0-Zhou2016-seed4-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 5.551581478118896,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6325490196078432,
                        "train_loss": 3.689491456747055,
                        "val_acc": 0.534375,
                        "val_ce_original": 0.6907033085823059,
                        "val_ce_sample_weighted": 0.6907033085823059
                      },
                      "11-20": {
                        "gradient_l2": 6.5945860862731935,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8301960784313724,
                        "train_loss": 2.8715656876564024,
                        "val_acc": 0.6484375,
                        "val_ce_original": 0.5793651461601257,
                        "val_ce_sample_weighted": 0.5793651461601257
                      },
                      "21-30": {
                        "gradient_l2": 8.049325227737427,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8862745098039216,
                        "train_loss": 2.313399887084961,
                        "val_acc": 0.8484375,
                        "val_ce_original": 0.3846974730491638,
                        "val_ce_sample_weighted": 0.3846974730491638
                      },
                      "81-90": {
                        "gradient_l2": 11.183710479736328,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9105882352941176,
                        "train_loss": 1.6576771497726441,
                        "val_acc": 0.8984375,
                        "val_ce_original": 0.2601717174053192,
                        "val_ce_sample_weighted": 0.2601717174053192
                      },
                      "91-100": {
                        "gradient_l2": 8.164542770385742,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.9215686274509803,
                        "train_loss": 1.6031890898942946,
                        "val_acc": 0.9,
                        "val_ce_original": 0.2598313719034195,
                        "val_ce_sample_weighted": 0.2598313719034195
                      }
                    },
                    "selected": {
                      "gradient_l2": 9.338216781616211,
                      "learning_rate": 0.001,
                      "train_acc": 0.9058823529411765,
                      "train_loss": 1.739562302827835,
                      "val_acc": 0.953125,
                      "val_ce_original": 0.24948549270629883,
                      "val_ce_sample_weighted": 0.24948549270629883
                    },
                    "selected_epoch": 75,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  }
                }
              },
              "fold_metrics": {
                "seed0-outer0": {
                  "C": {
                    "confusion": [
                      [
                        53,
                        7
                      ],
                      [
                        8,
                        51
                      ]
                    ],
                    "correct": 104,
                    "denominator": 119,
                    "pairwise_auc": {
                      "0-1": 0.9282485875706215
                    },
                    "recall_pct": {
                      "0": 88.33333333333333,
                      "1": 86.44067796610169
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        55,
                        5
                      ],
                      [
                        12,
                        47
                      ]
                    ],
                    "correct": 102,
                    "denominator": 119,
                    "pairwise_auc": {
                      "0-1": 0.9299435028248587
                    },
                    "recall_pct": {
                      "0": 91.66666666666667,
                      "1": 79.66101694915254
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        50,
                        10
                      ],
                      [
                        8,
                        51
                      ]
                    ],
                    "correct": 101,
                    "denominator": 119,
                    "pairwise_auc": {
                      "0-1": 0.9370056497175141
                    },
                    "recall_pct": {
                      "0": 83.33333333333333,
                      "1": 86.44067796610169
                    }
                  }
                },
                "seed0-outer1": {
                  "C": {
                    "confusion": [
                      [
                        45,
                        5
                      ],
                      [
                        16,
                        34
                      ]
                    ],
                    "correct": 79,
                    "denominator": 100,
                    "pairwise_auc": {
                      "0-1": 0.89
                    },
                    "recall_pct": {
                      "0": 90.0,
                      "1": 68.0
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        46,
                        4
                      ],
                      [
                        20,
                        30
                      ]
                    ],
                    "correct": 76,
                    "denominator": 100,
                    "pairwise_auc": {
                      "0-1": 0.8852
                    },
                    "recall_pct": {
                      "0": 92.0,
                      "1": 60.0
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        43,
                        7
                      ],
                      [
                        15,
                        35
                      ]
                    ],
                    "correct": 78,
                    "denominator": 100,
                    "pairwise_auc": {
                      "0-1": 0.9024
                    },
                    "recall_pct": {
                      "0": 86.0,
                      "1": 70.0
                    }
                  }
                },
                "seed0-outer2": {
                  "C": {
                    "confusion": [
                      [
                        37,
                        13
                      ],
                      [
                        1,
                        49
                      ]
                    ],
                    "correct": 86,
                    "denominator": 100,
                    "pairwise_auc": {
                      "0-1": 0.968
                    },
                    "recall_pct": {
                      "0": 74.0,
                      "1": 98.0
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        36,
                        14
                      ],
                      [
                        1,
                        49
                      ]
                    ],
                    "correct": 85,
                    "denominator": 100,
                    "pairwise_auc": {
                      "0-1": 0.9704
                    },
                    "recall_pct": {
                      "0": 72.0,
                      "1": 98.0
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        37,
                        13
                      ],
                      [
                        1,
                        49
                      ]
                    ],
                    "correct": 86,
                    "denominator": 100,
                    "pairwise_auc": {
                      "0-1": 0.9384
                    },
                    "recall_pct": {
                      "0": 74.0,
                      "1": 98.0
                    }
                  }
                },
                "seed0-outer3": {
                  "C": {
                    "confusion": [
                      [
                        33,
                        12
                      ],
                      [
                        5,
                        40
                      ]
                    ],
                    "correct": 73,
                    "denominator": 90,
                    "pairwise_auc": {
                      "0-1": 0.9185185185185185
                    },
                    "recall_pct": {
                      "0": 73.33333333333333,
                      "1": 88.88888888888889
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        36,
                        9
                      ],
                      [
                        5,
                        40
                      ]
                    ],
                    "correct": 76,
                    "denominator": 90,
                    "pairwise_auc": {
                      "0-1": 0.9234567901234568
                    },
                    "recall_pct": {
                      "0": 80.0,
                      "1": 88.88888888888889
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        38,
                        7
                      ],
                      [
                        7,
                        38
                      ]
                    ],
                    "correct": 76,
                    "denominator": 90,
                    "pairwise_auc": {
                      "0-1": 0.9358024691358025
                    },
                    "recall_pct": {
                      "0": 84.44444444444444,
                      "1": 84.44444444444444
                    }
                  }
                },
                "seed4-outer0": {
                  "C": {
                    "confusion": [
                      [
                        52,
                        8
                      ],
                      [
                        10,
                        49
                      ]
                    ],
                    "correct": 101,
                    "denominator": 119,
                    "pairwise_auc": {
                      "0-1": 0.9129943502824859
                    },
                    "recall_pct": {
                      "0": 86.66666666666667,
                      "1": 83.05084745762711
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        52,
                        8
                      ],
                      [
                        9,
                        50
                      ]
                    ],
                    "correct": 102,
                    "denominator": 119,
                    "pairwise_auc": {
                      "0-1": 0.9268361581920904
                    },
                    "recall_pct": {
                      "0": 86.66666666666667,
                      "1": 84.7457627118644
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        48,
                        12
                      ],
                      [
                        9,
                        50
                      ]
                    ],
                    "correct": 98,
                    "denominator": 119,
                    "pairwise_auc": {
                      "0-1": 0.9056497175141243
                    },
                    "recall_pct": {
                      "0": 80.0,
                      "1": 84.7457627118644
                    }
                  }
                },
                "seed4-outer1": {
                  "C": {
                    "confusion": [
                      [
                        41,
                        9
                      ],
                      [
                        15,
                        35
                      ]
                    ],
                    "correct": 76,
                    "denominator": 100,
                    "pairwise_auc": {
                      "0-1": 0.8716
                    },
                    "recall_pct": {
                      "0": 82.0,
                      "1": 70.0
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        41,
                        9
                      ],
                      [
                        17,
                        33
                      ]
                    ],
                    "correct": 74,
                    "denominator": 100,
                    "pairwise_auc": {
                      "0-1": 0.868
                    },
                    "recall_pct": {
                      "0": 82.0,
                      "1": 66.0
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        41,
                        9
                      ],
                      [
                        17,
                        33
                      ]
                    ],
                    "correct": 74,
                    "denominator": 100,
                    "pairwise_auc": {
                      "0-1": 0.8648
                    },
                    "recall_pct": {
                      "0": 82.0,
                      "1": 66.0
                    }
                  }
                },
                "seed4-outer2": {
                  "C": {
                    "confusion": [
                      [
                        39,
                        11
                      ],
                      [
                        1,
                        49
                      ]
                    ],
                    "correct": 88,
                    "denominator": 100,
                    "pairwise_auc": {
                      "0-1": 0.9824
                    },
                    "recall_pct": {
                      "0": 78.0,
                      "1": 98.0
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        38,
                        12
                      ],
                      [
                        1,
                        49
                      ]
                    ],
                    "correct": 87,
                    "denominator": 100,
                    "pairwise_auc": {
                      "0-1": 0.9792
                    },
                    "recall_pct": {
                      "0": 76.0,
                      "1": 98.0
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        39,
                        11
                      ],
                      [
                        1,
                        49
                      ]
                    ],
                    "correct": 88,
                    "denominator": 100,
                    "pairwise_auc": {
                      "0-1": 0.9612
                    },
                    "recall_pct": {
                      "0": 78.0,
                      "1": 98.0
                    }
                  }
                },
                "seed4-outer3": {
                  "C": {
                    "confusion": [
                      [
                        31,
                        14
                      ],
                      [
                        6,
                        39
                      ]
                    ],
                    "correct": 70,
                    "denominator": 90,
                    "pairwise_auc": {
                      "0-1": 0.8755555555555555
                    },
                    "recall_pct": {
                      "0": 68.88888888888889,
                      "1": 86.66666666666667
                    }
                  },
                  "P": {
                    "confusion": [
                      [
                        35,
                        10
                      ],
                      [
                        9,
                        36
                      ]
                    ],
                    "correct": 71,
                    "denominator": 90,
                    "pairwise_auc": {
                      "0-1": 0.8972839506172839
                    },
                    "recall_pct": {
                      "0": 77.77777777777777,
                      "1": 80.0
                    }
                  },
                  "S0": {
                    "confusion": [
                      [
                        39,
                        6
                      ],
                      [
                        12,
                        33
                      ]
                    ],
                    "correct": 72,
                    "denominator": 90,
                    "pairwise_auc": {
                      "0-1": 0.908641975308642
                    },
                    "recall_pct": {
                      "0": 86.66666666666667,
                      "1": 73.33333333333333
                    }
                  }
                }
              },
              "gates": {
                "P_C_accuracy": false,
                "P_C_each_seed_positive": false,
                "P_S0_accuracy": false,
                "P_S0_each_seed_positive": false,
                "P_S0_individual_harm": true
              },
              "outcome": "NO_SIGNAL",
              "people_harmed_at_least_10pp": [],
              "people_harmed_at_least_5pp": [],
              "utility": false
            }
          },
          "fit_count": 78,
          "fit_seal_sha256": "f952d1d7e67d4760e965428396b5ce44482f9e70001058de6096273564798a82",
          "hosts_sha256": "7e8806267a71cdc35b22b001d860a5132ac3864b239767458714f5b9151e822b",
          "intake_proof": {
            "analysis_receipt_sha256": "54abc21ef76538155ea49c526c346e1d1b846396316143b008f1591178dbd2b7",
            "artifact_manifest_sha256": "e063d77bc4db5bb4900c0100fb546a27d968619b313edb88d39af511193fc541",
            "contract_sha256": "09ca749b888b2873ee8fa2126a6bf7ce66f59d42eee871ba0d532f07a22edc36",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-16_mvcnet_allocation_transfer_lab10-full-w1",
            "transaction_id": "2026-12-16_mvcnet_allocation_transfer_lab10-tx",
            "transfer_bytes": 20876594,
            "verified": true
          },
          "outcome": "SCREEN_POSITIVE",
          "round_id": "mvcnet-allocation-transfer-001-zhou-v1",
          "run_id": "2026-12-16_mvcnet_allocation_transfer_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [
            {
              "arm": "C",
              "outer": 7,
              "primary_acc_ties": 6,
              "primary_ce_tiebreaks": 5,
              "primary_epoch": 88,
              "seed": 4,
              "source_only_shadow_epoch": 99,
              "task_id": "fit-C-BNCI2014001-seed4-outer7"
            }
          ],
          "transaction_id": "2026-12-16_mvcnet_allocation_transfer_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "PRIMARY_001_UTILITY_PASSED",
        "round_id": "mvcnet-allocation-transfer-001-zhou-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-allocation-transfer-001-zhou-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-allocation-transfer-001-zhou-v1",
      "round_id": "mvcnet-allocation-transfer-001-zhou-v1",
      "run": {
        "bundle_id": "2026-12-16_mvcnet_allocation_transfer_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 38.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 162,
        "recorded_at": "2026-12-16T08:45:37.677037+00:00",
        "round_id": "mvcnet-allocation-transfer-001-zhou-v1",
        "run_prefix": "2026-12-16_mvcnet_allocation_transfer_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-16T08:46:53.206450+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-16_mvcnet_allocation_transfer_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-16T08:46:59.966509+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-16_mvcnet_allocation_transfer_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-16T08:47:19.344247+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-16_mvcnet_allocation_transfer_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "09ca749b888b2873ee8fa2126a6bf7ce66f59d42eee871ba0d532f07a22edc36",
                "execution_seconds": 15.910848617553711,
                "queue_seconds": 1.5677435398101807,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-16_mvcnet_allocation_transfer_lab10-full-w1",
                "transaction_id": "2026-12-16_mvcnet_allocation_transfer_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 17.47859215736389
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-16T13:54:45.067882+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-16_mvcnet_allocation_transfer_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "09ca749b888b2873ee8fa2126a6bf7ce66f59d42eee871ba0d532f07a22edc36",
                "execution_seconds": 13850.213195323944,
                "queue_seconds": 9.539003849029541,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-16_mvcnet_allocation_transfer_lab10-full-w1",
                "transaction_id": "2026-12-16_mvcnet_allocation_transfer_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 13859.752199172974
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-16T14:01:17.028076+00:00",
            "result": {
              "analysis_receipt_sha256": "54abc21ef76538155ea49c526c346e1d1b846396316143b008f1591178dbd2b7",
              "artifact_manifest_sha256": "e063d77bc4db5bb4900c0100fb546a27d968619b313edb88d39af511193fc541",
              "contract_sha256": "09ca749b888b2873ee8fa2126a6bf7ce66f59d42eee871ba0d532f07a22edc36",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-16_mvcnet_allocation_transfer_lab10-full-w1",
              "transaction_id": "2026-12-16_mvcnet_allocation_transfer_lab10-tx",
              "transfer_bytes": 20876594,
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
        "mvcnet_allocation_rms_analysis": {
          "allocation": false,
          "check_count": 72,
          "contract_sha256": "263462a61d0d86163c03eeecee639b635b1b56a0cd1896d5cfc36e2424c41ba2",
          "datasets": {
            "BNCI2014001": {
              "P_gradient_delta": {
                "seed1-outer0": 0.253471960973496,
                "seed1-outer1": 0.2165359525794351,
                "seed1-outer2": 0.23111959176997016,
                "seed1-outer3": 0.261828503598895,
                "seed1-outer4": 0.2461048639177152,
                "seed1-outer5": 0.245966994315158,
                "seed1-outer6": 0.2514914141738024,
                "seed1-outer7": 0.24075605645672687,
                "seed1-outer8": 0.23372625063678848,
                "seed2-outer0": 0.26592283154659724,
                "seed2-outer1": 0.23641180151865437,
                "seed2-outer2": 0.24548319459879112,
                "seed2-outer3": 0.2695650567383885,
                "seed2-outer4": 0.2569746666866074,
                "seed2-outer5": 0.2673519348642376,
                "seed2-outer6": 0.26215697205755994,
                "seed2-outer7": 0.24014298822251112,
                "seed2-outer8": 0.23100402681429016
              },
              "allocation_supported": false,
              "arm_accuracy_pct": {
                "C": 59.992283950617285,
                "K": 59.80902777777778,
                "P": 59.5679012345679,
                "S0": 59.71257716049383
              },
              "contrasts_pp": {
                "C-S0": {
                  "by_person": {
                    "0": -0.6944444444444444,
                    "1": -0.08680555555555555,
                    "2": 0.5208333333333334,
                    "3": -0.6076388888888888,
                    "4": 0.3472222222222222,
                    "5": -2.0833333333333335,
                    "6": 1.5625,
                    "7": 0.9548611111111112,
                    "8": 2.6041666666666665
                  },
                  "by_seed": {
                    "1": -0.8680555555555556,
                    "2": 1.4274691358024691
                  },
                  "largest_gain_person": 8,
                  "mean": 0.2797067901234568,
                  "mean_excluding_largest_gain_person": -0.010850694444444444,
                  "new_correct": 566,
                  "new_wrong": 537
                },
                "K-C": {
                  "by_person": {
                    "0": 1.4756944444444444,
                    "1": -0.1736111111111111,
                    "2": -0.1736111111111111,
                    "3": -0.78125,
                    "4": -2.6909722222222223,
                    "5": -0.6944444444444444,
                    "6": 0.6944444444444444,
                    "7": 0.08680555555555555,
                    "8": 0.6076388888888888
                  },
                  "by_seed": {
                    "1": -0.9837962962962963,
                    "2": 0.6172839506172839
                  },
                  "largest_gain_person": 0,
                  "mean": -0.18325617283950618,
                  "mean_excluding_largest_gain_person": -0.390625,
                  "new_correct": 412,
                  "new_wrong": 431
                },
                "K-S0": {
                  "by_person": {
                    "0": 0.78125,
                    "1": -0.2604166666666667,
                    "2": 0.3472222222222222,
                    "3": -1.3888888888888888,
                    "4": -2.34375,
                    "5": -2.7777777777777777,
                    "6": 2.2569444444444446,
                    "7": 1.0416666666666667,
                    "8": 3.2118055555555554
                  },
                  "by_seed": {
                    "1": -1.8518518518518519,
                    "2": 2.044753086419753
                  },
                  "largest_gain_person": 8,
                  "mean": 0.09645061728395062,
                  "mean_excluding_largest_gain_person": -0.29296875,
                  "new_correct": 528,
                  "new_wrong": 518
                },
                "P-C": {
                  "by_person": {
                    "0": 0.9548611111111112,
                    "1": -0.78125,
                    "2": 0.08680555555555555,
                    "3": 0.6076388888888888,
                    "4": -4.079861111111111,
                    "5": 1.1284722222222223,
                    "6": -1.4756944444444444,
                    "7": 0.08680555555555555,
                    "8": -0.3472222222222222
                  },
                  "by_seed": {
                    "1": -0.19290123456790123,
                    "2": -0.6558641975308642
                  },
                  "largest_gain_person": 5,
                  "mean": -0.4243827160493827,
                  "mean_excluding_largest_gain_person": -0.6184895833333334,
                  "new_correct": 441,
                  "new_wrong": 485
                },
                "P-K": {
                  "by_person": {
                    "0": -0.5208333333333334,
                    "1": -0.6076388888888888,
                    "2": 0.2604166666666667,
                    "3": 1.3888888888888888,
                    "4": -1.3888888888888888,
                    "5": 1.8229166666666667,
                    "6": -2.170138888888889,
                    "7": 0.0,
                    "8": -0.9548611111111112
                  },
                  "by_seed": {
                    "1": 0.7908950617283951,
                    "2": -1.2731481481481481
                  },
                  "largest_gain_person": 5,
                  "mean": -0.24112654320987653,
                  "mean_excluding_largest_gain_person": -0.4991319444444444,
                  "new_correct": 397,
                  "new_wrong": 422
                },
                "P-S0": {
                  "by_person": {
                    "0": 0.2604166666666667,
                    "1": -0.8680555555555556,
                    "2": 0.6076388888888888,
                    "3": 0.0,
                    "4": -3.732638888888889,
                    "5": -0.9548611111111112,
                    "6": 0.08680555555555555,
                    "7": 1.0416666666666667,
                    "8": 2.2569444444444446
                  },
                  "by_seed": {
                    "1": -1.060956790123457,
                    "2": 0.7716049382716049
                  },
                  "largest_gain_person": 8,
                  "mean": -0.14467592592592593,
                  "mean_excluding_largest_gain_person": -0.4448784722222222,
                  "new_correct": 467,
                  "new_wrong": 482
                }
              },
              "dataset": "BNCI2014001",
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "fit-C-BNCI2014001-seed1-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.66826934814453,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.48396739130434785,
                        "train_loss": 5.757115054952687,
                        "val_acc": 0.5576508620689655,
                        "val_ce_original": 1.1519080515702567,
                        "val_ce_sample_weighted": 1.1539178081627548
                      },
                      "11-20": {
                        "gradient_l2": 14.857430267333985,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5951358695652175,
                        "train_loss": 5.015751766336375,
                        "val_acc": 0.6419181034482759,
                        "val_ce_original": 0.9551910209655761,
                        "val_ce_sample_weighted": 0.95838051273905
                      },
                      "21-30": {
                        "gradient_l2": 15.695167446136475,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6329076086956522,
                        "train_loss": 4.70391584141501,
                        "val_acc": 0.6742456896551724,
                        "val_ce_original": 0.8728922887643179,
                        "val_ce_sample_weighted": 0.8761141949686511
                      },
                      "81-90": {
                        "gradient_l2": 17.611775398254395,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7011141304347827,
                        "train_loss": 4.065973342698196,
                        "val_acc": 0.7382543103448276,
                        "val_ce_original": 0.7158181522289911,
                        "val_ce_sample_weighted": 0.7203843036602284
                      },
                      "91-100": {
                        "gradient_l2": 17.38708963394165,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7039673913043478,
                        "train_loss": 4.033396100586859,
                        "val_acc": 0.736530172413793,
                        "val_ce_original": 0.7191214700539907,
                        "val_ce_sample_weighted": 0.7238606882506404
                      }
                    },
                    "selected": {
                      "gradient_l2": 25.17841339111328,
                      "learning_rate": 0.001,
                      "train_acc": 0.7046195652173913,
                      "train_loss": 4.048649997546755,
                      "val_acc": 0.7467672413793104,
                      "val_ce_original": 0.7046916663646698,
                      "val_ce_sample_weighted": 0.7087114227229151
                    },
                    "selected_epoch": 89,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed1-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.647947883605957,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5069565217391305,
                        "train_loss": 5.61632353437358,
                        "val_acc": 0.5883620689655173,
                        "val_ce_original": 1.1133391908804575,
                        "val_ce_sample_weighted": 1.1147472085623906
                      },
                      "11-20": {
                        "gradient_l2": 15.916490077972412,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6189130434782609,
                        "train_loss": 4.830203481378226,
                        "val_acc": 0.6845905172413793,
                        "val_ce_original": 0.9043969349066415,
                        "val_ce_sample_weighted": 0.9060923224893109
                      },
                      "21-30": {
                        "gradient_l2": 15.651482677459716,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6551630434782608,
                        "train_loss": 4.510406315326691,
                        "val_acc": 0.7064655172413793,
                        "val_ce_original": 0.8171571220954259,
                        "val_ce_sample_weighted": 0.8193662861297872
                      },
                      "81-90": {
                        "gradient_l2": 16.901918983459474,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7288858695652174,
                        "train_loss": 3.815121869794254,
                        "val_acc": 0.7623922413793103,
                        "val_ce_original": 0.6574923412005107,
                        "val_ce_sample_weighted": 0.6600868903357406
                      },
                      "91-100": {
                        "gradient_l2": 18.443875312805176,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7360869565217392,
                        "train_loss": 3.782593349752756,
                        "val_acc": 0.7665948275862069,
                        "val_ce_original": 0.6483198781808216,
                        "val_ce_sample_weighted": 0.6503805329059732
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.650422096252441,
                      "learning_rate": 0.001,
                      "train_acc": 0.7317934782608696,
                      "train_loss": 3.7804747532153953,
                      "val_acc": 0.7769396551724138,
                      "val_ce_original": 0.634130843480428,
                      "val_ce_sample_weighted": 0.6359574054849559
                    },
                    "selected_epoch": 92,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed1-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.50500555038452,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4694565217391305,
                        "train_loss": 5.795879673957825,
                        "val_acc": 0.5322198275862069,
                        "val_ce_original": 1.172232486406962,
                        "val_ce_sample_weighted": 1.1741048097610474
                      },
                      "11-20": {
                        "gradient_l2": 13.202257633209229,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5751086956521738,
                        "train_loss": 5.104634604782894,
                        "val_acc": 0.6358836206896552,
                        "val_ce_original": 0.9891752759615582,
                        "val_ce_sample_weighted": 0.9926287427030761
                      },
                      "21-30": {
                        "gradient_l2": 14.21670846939087,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6069836956521739,
                        "train_loss": 4.81270938700643,
                        "val_acc": 0.6642241379310344,
                        "val_ce_original": 0.9085808714230856,
                        "val_ce_sample_weighted": 0.9126970928290794
                      },
                      "81-90": {
                        "gradient_l2": 17.557395935058594,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6836684782608696,
                        "train_loss": 4.178304980952165,
                        "val_acc": 0.7275862068965517,
                        "val_ce_original": 0.7454684980710347,
                        "val_ce_sample_weighted": 0.7504000704863976
                      },
                      "91-100": {
                        "gradient_l2": 18.370153522491456,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6881793478260869,
                        "train_loss": 4.146944965165237,
                        "val_acc": 0.7325431034482758,
                        "val_ce_original": 0.7353915772835414,
                        "val_ce_sample_weighted": 0.7403634133010075
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.990287780761719,
                      "learning_rate": 0.001,
                      "train_acc": 0.6842391304347826,
                      "train_loss": 4.118694568502492,
                      "val_acc": 0.7435344827586207,
                      "val_ce_original": 0.7228408972422282,
                      "val_ce_sample_weighted": 0.7277312648707422
                    },
                    "selected_epoch": 92,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed1-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.780543994903564,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5015217391304347,
                        "train_loss": 5.655081327208157,
                        "val_acc": 0.5526939655172414,
                        "val_ce_original": 1.135192228158315,
                        "val_ce_sample_weighted": 1.136504587428323
                      },
                      "11-20": {
                        "gradient_l2": 14.24705810546875,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6162228260869564,
                        "train_loss": 4.86603166152691,
                        "val_acc": 0.6693965517241379,
                        "val_ce_original": 0.9226514740784963,
                        "val_ce_sample_weighted": 0.9245155071390085
                      },
                      "21-30": {
                        "gradient_l2": 14.305288219451905,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.643804347826087,
                        "train_loss": 4.57206945707058,
                        "val_acc": 0.6883620689655172,
                        "val_ce_original": 0.8458225915829342,
                        "val_ce_sample_weighted": 0.8481004486823904
                      },
                      "81-90": {
                        "gradient_l2": 18.3292649269104,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7145380434782609,
                        "train_loss": 3.9279729785590343,
                        "val_acc": 0.7602370689655172,
                        "val_ce_original": 0.6807526421546936,
                        "val_ce_sample_weighted": 0.6824033461768051
                      },
                      "91-100": {
                        "gradient_l2": 18.622800159454346,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7149184782608695,
                        "train_loss": 3.8984959569470634,
                        "val_acc": 0.7639008620689656,
                        "val_ce_original": 0.6654226861397425,
                        "val_ce_sample_weighted": 0.6673643545857791
                      }
                    },
                    "selected": {
                      "gradient_l2": 9.66602897644043,
                      "learning_rate": 0.001,
                      "train_acc": 0.7160326086956522,
                      "train_loss": 3.8956974251516936,
                      "val_acc": 0.7747844827586207,
                      "val_ce_original": 0.6568851331869762,
                      "val_ce_sample_weighted": 0.6585932353447224
                    },
                    "selected_epoch": 87,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed1-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.430486345291138,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.49554347826086953,
                        "train_loss": 5.645352480329317,
                        "val_acc": 0.5505387931034483,
                        "val_ce_original": 1.127576736609141,
                        "val_ce_sample_weighted": 1.1290170503073724
                      },
                      "11-20": {
                        "gradient_l2": 12.945423889160157,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6053260869565217,
                        "train_loss": 4.887246561050415,
                        "val_acc": 0.6612068965517242,
                        "val_ce_original": 0.9230292427539826,
                        "val_ce_sample_weighted": 0.9255983730842328
                      },
                      "21-30": {
                        "gradient_l2": 13.391381359100341,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6451358695652173,
                        "train_loss": 4.567192606268258,
                        "val_acc": 0.6897629310344827,
                        "val_ce_original": 0.8388708384831747,
                        "val_ce_sample_weighted": 0.8420697191665912
                      },
                      "81-90": {
                        "gradient_l2": 20.253827571868896,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7143206521739132,
                        "train_loss": 3.9032977100076343,
                        "val_acc": 0.759375,
                        "val_ce_original": 0.6726550098260244,
                        "val_ce_sample_weighted": 0.6757707324521294
                      },
                      "91-100": {
                        "gradient_l2": 18.41732015609741,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7212771739130435,
                        "train_loss": 3.8630969906675405,
                        "val_acc": 0.7692887931034482,
                        "val_ce_original": 0.6639436439673106,
                        "val_ce_sample_weighted": 0.6668216442239696
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.87407684326172,
                      "learning_rate": 0.001,
                      "train_acc": 0.7206521739130435,
                      "train_loss": 3.8643180214125534,
                      "val_acc": 0.78125,
                      "val_ce_original": 0.649932332833608,
                      "val_ce_sample_weighted": 0.6528150644795648
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed1-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.446757888793945,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.49948369565217393,
                        "train_loss": 5.638784327178166,
                        "val_acc": 0.5699353448275863,
                        "val_ce_original": 1.1240553736686707,
                        "val_ce_sample_weighted": 1.1257026472996023
                      },
                      "11-20": {
                        "gradient_l2": 14.74003200531006,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6205434782608695,
                        "train_loss": 4.821948369207053,
                        "val_acc": 0.6865301724137931,
                        "val_ce_original": 0.9020830810070036,
                        "val_ce_sample_weighted": 0.9048346591406856
                      },
                      "21-30": {
                        "gradient_l2": 14.699247074127197,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6604347826086956,
                        "train_loss": 4.4978349854206225,
                        "val_acc": 0.7161637931034482,
                        "val_ce_original": 0.8111191777388255,
                        "val_ce_sample_weighted": 0.8144617787722883
                      },
                      "81-90": {
                        "gradient_l2": 22.16186590194702,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.726195652173913,
                        "train_loss": 3.840483152044231,
                        "val_acc": 0.7661637931034482,
                        "val_ce_original": 0.656392552057902,
                        "val_ce_sample_weighted": 0.6595169159872778
                      },
                      "91-100": {
                        "gradient_l2": 18.92944393157959,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7339673913043477,
                        "train_loss": 3.796982530478773,
                        "val_acc": 0.7693965517241379,
                        "val_ce_original": 0.6536057788133622,
                        "val_ce_sample_weighted": 0.6572670461802648
                      }
                    },
                    "selected": {
                      "gradient_l2": 24.08047103881836,
                      "learning_rate": 0.001,
                      "train_acc": 0.7347826086956522,
                      "train_loss": 3.7766754627227783,
                      "val_acc": 0.78125,
                      "val_ce_original": 0.6355902453263601,
                      "val_ce_sample_weighted": 0.6376342136284401
                    },
                    "selected_epoch": 99,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed1-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.995639276504516,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4882880434782608,
                        "train_loss": 5.701344071585557,
                        "val_acc": 0.5512931034482758,
                        "val_ce_original": 1.1395868821938833,
                        "val_ce_sample_weighted": 1.1409548011319393
                      },
                      "11-20": {
                        "gradient_l2": 12.777097797393798,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5943478260869565,
                        "train_loss": 4.990568548235399,
                        "val_acc": 0.6429956896551724,
                        "val_ce_original": 0.9535617884000143,
                        "val_ce_sample_weighted": 0.9566583378561612
                      },
                      "21-30": {
                        "gradient_l2": 14.462611198425293,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6320108695652173,
                        "train_loss": 4.6984910747100574,
                        "val_acc": 0.6723060344827586,
                        "val_ce_original": 0.8710087303320566,
                        "val_ce_sample_weighted": 0.8740815257203989
                      },
                      "81-90": {
                        "gradient_l2": 17.81714792251587,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7009510869565218,
                        "train_loss": 4.02901390708726,
                        "val_acc": 0.7360991379310344,
                        "val_ce_original": 0.7197551165024441,
                        "val_ce_sample_weighted": 0.722806662526624
                      },
                      "91-100": {
                        "gradient_l2": 17.395205211639404,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7072010869565217,
                        "train_loss": 3.9860670295254943,
                        "val_acc": 0.7476293103448276,
                        "val_ce_original": 0.699750597278277,
                        "val_ce_sample_weighted": 0.7025134999176552
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.1692476272583,
                      "learning_rate": 0.001,
                      "train_acc": 0.7005434782608696,
                      "train_loss": 4.051934772524341,
                      "val_acc": 0.7564655172413793,
                      "val_ce_original": 0.6980487108230591,
                      "val_ce_sample_weighted": 0.7008328951638321
                    },
                    "selected_epoch": 84,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed1-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.522297477722168,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4735869565217391,
                        "train_loss": 5.808044743537903,
                        "val_acc": 0.5311422413793103,
                        "val_ce_original": 1.1729210976759594,
                        "val_ce_sample_weighted": 1.1745921905698449
                      },
                      "11-20": {
                        "gradient_l2": 14.03557186126709,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5768478260869566,
                        "train_loss": 5.1237417459487915,
                        "val_acc": 0.6259698275862069,
                        "val_ce_original": 0.9940973389148711,
                        "val_ce_sample_weighted": 0.9970631541876959
                      },
                      "21-30": {
                        "gradient_l2": 14.019645977020264,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6178260869565217,
                        "train_loss": 4.816792857235876,
                        "val_acc": 0.6660560344827586,
                        "val_ce_original": 0.9035457893212635,
                        "val_ce_sample_weighted": 0.906817764043808
                      },
                      "81-90": {
                        "gradient_l2": 16.58857116699219,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6998097826086956,
                        "train_loss": 4.1178568256312404,
                        "val_acc": 0.7396551724137932,
                        "val_ce_original": 0.7254860703150431,
                        "val_ce_sample_weighted": 0.7304062978974704
                      },
                      "91-100": {
                        "gradient_l2": 17.013517951965333,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.702391304347826,
                        "train_loss": 4.06957010893986,
                        "val_acc": 0.7393318965517242,
                        "val_ce_original": 0.7091617065668105,
                        "val_ce_sample_weighted": 0.7139135356607108
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.109764099121094,
                      "learning_rate": 0.001,
                      "train_acc": 0.7078804347826086,
                      "train_loss": 4.125669129963579,
                      "val_acc": 0.7521551724137931,
                      "val_ce_original": 0.7129760384559631,
                      "val_ce_sample_weighted": 0.7177442250580623
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed1-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.793170642852782,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.48190217391304346,
                        "train_loss": 5.770398236965311,
                        "val_acc": 0.5466594827586206,
                        "val_ce_original": 1.1622493871053061,
                        "val_ce_sample_weighted": 1.164531460712696
                      },
                      "11-20": {
                        "gradient_l2": 12.934892272949218,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5835326086956522,
                        "train_loss": 5.060532783639841,
                        "val_acc": 0.632866379310345,
                        "val_ce_original": 0.9844266672929128,
                        "val_ce_sample_weighted": 0.98827692969092
                      },
                      "21-30": {
                        "gradient_l2": 13.386899471282959,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6203532608695651,
                        "train_loss": 4.766935217380523,
                        "val_acc": 0.6679956896551724,
                        "val_ce_original": 0.9037553576628368,
                        "val_ce_sample_weighted": 0.9078627526760101
                      },
                      "81-90": {
                        "gradient_l2": 16.815587329864503,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6967934782608695,
                        "train_loss": 4.064888939364203,
                        "val_acc": 0.7332974137931034,
                        "val_ce_original": 0.7336759783824285,
                        "val_ce_sample_weighted": 0.7405451441633291
                      },
                      "91-100": {
                        "gradient_l2": 15.76305103302002,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6999728260869564,
                        "train_loss": 4.027245982762041,
                        "val_acc": 0.7372844827586207,
                        "val_ce_original": 0.7226123329003652,
                        "val_ce_sample_weighted": 0.7291546945941859
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.404834747314453,
                      "learning_rate": 0.001,
                      "train_acc": 0.69375,
                      "train_loss": 4.021182685062803,
                      "val_acc": 0.7478448275862069,
                      "val_ce_original": 0.7059689283370971,
                      "val_ce_sample_weighted": 0.712530099112412
                    },
                    "selected_epoch": 100,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed2-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.70943579673767,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4916847826086957,
                        "train_loss": 5.713265664001991,
                        "val_acc": 0.5318965517241379,
                        "val_ce_original": 1.1572215076287589,
                        "val_ce_sample_weighted": 1.163681870082329
                      },
                      "11-20": {
                        "gradient_l2": 14.023384761810302,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.598179347826087,
                        "train_loss": 4.98412315311103,
                        "val_acc": 0.6397629310344828,
                        "val_ce_original": 0.9631008319060008,
                        "val_ce_sample_weighted": 0.972916224496118
                      },
                      "21-30": {
                        "gradient_l2": 14.626882934570313,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6321467391304348,
                        "train_loss": 4.678083005855823,
                        "val_acc": 0.6674568965517242,
                        "val_ce_original": 0.8835478144884108,
                        "val_ce_sample_weighted": 0.8946450783260937
                      },
                      "81-90": {
                        "gradient_l2": 15.614184951782226,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7025815217391302,
                        "train_loss": 4.045061478121527,
                        "val_acc": 0.7326508620689655,
                        "val_ce_original": 0.7171786361932754,
                        "val_ce_sample_weighted": 0.7297132133409894
                      },
                      "91-100": {
                        "gradient_l2": 18.169240379333495,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7052717391304347,
                        "train_loss": 4.039495308234774,
                        "val_acc": 0.7316810344827586,
                        "val_ce_original": 0.7157580727338791,
                        "val_ce_sample_weighted": 0.7281398246000553
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.951122283935547,
                      "learning_rate": 0.001,
                      "train_acc": 0.7081521739130435,
                      "train_loss": 4.034468913900441,
                      "val_acc": 0.7424568965517241,
                      "val_ce_original": 0.7236314356327057,
                      "val_ce_sample_weighted": 0.736170441939913
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed2-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.946467065811158,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5123369565217392,
                        "train_loss": 5.579699773624025,
                        "val_acc": 0.5669181034482758,
                        "val_ce_original": 1.1099944265683492,
                        "val_ce_sample_weighted": 1.1144654175330853
                      },
                      "11-20": {
                        "gradient_l2": 14.11362009048462,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6249999999999999,
                        "train_loss": 4.8007362102640085,
                        "val_acc": 0.6723060344827585,
                        "val_ce_original": 0.8999293828010559,
                        "val_ce_sample_weighted": 0.9065398641701401
                      },
                      "21-30": {
                        "gradient_l2": 14.68185453414917,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6578260869565218,
                        "train_loss": 4.476140934434431,
                        "val_acc": 0.699353448275862,
                        "val_ce_original": 0.8154411260286967,
                        "val_ce_sample_weighted": 0.8232919249041327
                      },
                      "81-90": {
                        "gradient_l2": 17.637269306182862,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7332336956521739,
                        "train_loss": 3.800594087715807,
                        "val_acc": 0.7571120689655172,
                        "val_ce_original": 0.6430735645691554,
                        "val_ce_sample_weighted": 0.6520084951458307
                      },
                      "91-100": {
                        "gradient_l2": 17.059458541870118,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7373641304347825,
                        "train_loss": 3.7641913035820265,
                        "val_acc": 0.7590517241379311,
                        "val_ce_original": 0.6378922971089681,
                        "val_ce_sample_weighted": 0.6464799219164356
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.400769233703613,
                      "learning_rate": 0.001,
                      "train_acc": 0.7448369565217391,
                      "train_loss": 3.75741970539093,
                      "val_acc": 0.7758620689655172,
                      "val_ce_original": 0.619943356513977,
                      "val_ce_sample_weighted": 0.6280816731781795
                    },
                    "selected_epoch": 85,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed2-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.402086019515991,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.47483695652173913,
                        "train_loss": 5.778051878666055,
                        "val_acc": 0.519073275862069,
                        "val_ce_original": 1.167999805212021,
                        "val_ce_sample_weighted": 1.1740252065247503
                      },
                      "11-20": {
                        "gradient_l2": 13.01077480316162,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5799184782608696,
                        "train_loss": 5.092901670521703,
                        "val_acc": 0.6225215517241379,
                        "val_ce_original": 0.986960208415985,
                        "val_ce_sample_weighted": 0.9966911104218713
                      },
                      "21-30": {
                        "gradient_l2": 14.23693265914917,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6151630434782608,
                        "train_loss": 4.792828060840739,
                        "val_acc": 0.6549568965517241,
                        "val_ce_original": 0.9033186133702594,
                        "val_ce_sample_weighted": 0.9143250658594327
                      },
                      "81-90": {
                        "gradient_l2": 17.462342166900633,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6895923913043478,
                        "train_loss": 4.1425764137300956,
                        "val_acc": 0.7158405172413793,
                        "val_ce_original": 0.7292860305309296,
                        "val_ce_sample_weighted": 0.741844061119803
                      },
                      "91-100": {
                        "gradient_l2": 17.2444709777832,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6915217391304347,
                        "train_loss": 4.0986690693888175,
                        "val_acc": 0.7227370689655174,
                        "val_ce_original": 0.7237204058965048,
                        "val_ce_sample_weighted": 0.7362836879902873
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.60740852355957,
                      "learning_rate": 0.001,
                      "train_acc": 0.696195652173913,
                      "train_loss": 4.111433275814714,
                      "val_acc": 0.7381465517241379,
                      "val_ce_original": 0.7184890449047089,
                      "val_ce_sample_weighted": 0.7313777557734785
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed2-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 11.032514238357544,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5066576086956521,
                        "train_loss": 5.614377723069026,
                        "val_acc": 0.5558189655172414,
                        "val_ce_original": 1.1275864394505821,
                        "val_ce_sample_weighted": 1.1328952201481521
                      },
                      "11-20": {
                        "gradient_l2": 14.382721996307373,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6180706521739131,
                        "train_loss": 4.867660066177105,
                        "val_acc": 0.6553879310344828,
                        "val_ce_original": 0.9323651504516601,
                        "val_ce_sample_weighted": 0.9400974729965472
                      },
                      "21-30": {
                        "gradient_l2": 14.836235523223877,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6519293478260869,
                        "train_loss": 4.557929147934091,
                        "val_acc": 0.6914870689655173,
                        "val_ce_original": 0.8423358198006948,
                        "val_ce_sample_weighted": 0.8507700733069715
                      },
                      "81-90": {
                        "gradient_l2": 18.64690704345703,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7185597826086957,
                        "train_loss": 3.9057396214583817,
                        "val_acc": 0.7575431034482759,
                        "val_ce_original": 0.669051086306572,
                        "val_ce_sample_weighted": 0.679135577843107
                      },
                      "91-100": {
                        "gradient_l2": 17.095113372802736,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7180434782608697,
                        "train_loss": 3.880707231472278,
                        "val_acc": 0.7584051724137931,
                        "val_ce_original": 0.6581412919362386,
                        "val_ce_sample_weighted": 0.6683290545282692
                      }
                    },
                    "selected": {
                      "gradient_l2": 23.12517738342285,
                      "learning_rate": 0.001,
                      "train_acc": 0.722554347826087,
                      "train_loss": 3.8575707879559746,
                      "val_acc": 0.7726293103448276,
                      "val_ce_original": 0.6431203484535217,
                      "val_ce_sample_weighted": 0.6527027117794958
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
                        "gradient_l2": 10.22974066734314,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5114673913043478,
                        "train_loss": 5.58590817944757,
                        "val_acc": 0.5481681034482758,
                        "val_ce_original": 1.1245731914043429,
                        "val_ce_sample_weighted": 1.1295342451539532
                      },
                      "11-20": {
                        "gradient_l2": 13.577032661437988,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6138586956521739,
                        "train_loss": 4.8416122621503375,
                        "val_acc": 0.6553879310344828,
                        "val_ce_original": 0.930879764954249,
                        "val_ce_sample_weighted": 0.9385603181247053
                      },
                      "21-30": {
                        "gradient_l2": 13.422845935821533,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6473369565217391,
                        "train_loss": 4.553378100230775,
                        "val_acc": 0.6841594827586207,
                        "val_ce_original": 0.8521362741788229,
                        "val_ce_sample_weighted": 0.8610676551687307
                      },
                      "81-90": {
                        "gradient_l2": 17.41097354888916,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7151902173913044,
                        "train_loss": 3.88908436462797,
                        "val_acc": 0.746875,
                        "val_ce_original": 0.6761841229597727,
                        "val_ce_sample_weighted": 0.6870428522085322
                      },
                      "91-100": {
                        "gradient_l2": 17.77106304168701,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7241847826086956,
                        "train_loss": 3.8613897841552216,
                        "val_acc": 0.7398706896551723,
                        "val_ce_original": 0.6864950690666836,
                        "val_ce_sample_weighted": 0.6980185891019888
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.352802276611328,
                      "learning_rate": 0.001,
                      "train_acc": 0.7122282608695653,
                      "train_loss": 3.9026039263297774,
                      "val_acc": 0.759698275862069,
                      "val_ce_original": 0.6754696746667226,
                      "val_ce_sample_weighted": 0.6857869830624811
                    },
                    "selected_epoch": 86,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed2-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.002779388427735,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5085597826086956,
                        "train_loss": 5.590805717172294,
                        "val_acc": 0.5529094827586206,
                        "val_ce_original": 1.1245355129241943,
                        "val_ce_sample_weighted": 1.1298510273982738
                      },
                      "11-20": {
                        "gradient_l2": 14.152986907958985,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6278260869565218,
                        "train_loss": 4.802342159172584,
                        "val_acc": 0.6741379310344828,
                        "val_ce_original": 0.9049083487192788,
                        "val_ce_sample_weighted": 0.913177144116369
                      },
                      "21-30": {
                        "gradient_l2": 15.009085941314698,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6590217391304347,
                        "train_loss": 4.490310844470715,
                        "val_acc": 0.7172413793103447,
                        "val_ce_original": 0.8105074858665466,
                        "val_ce_sample_weighted": 0.8197930216789245
                      },
                      "81-90": {
                        "gradient_l2": 21.152930736541748,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7249184782608695,
                        "train_loss": 3.854351639336554,
                        "val_acc": 0.7735991379310345,
                        "val_ce_original": 0.6460920520623524,
                        "val_ce_sample_weighted": 0.6564253399084354
                      },
                      "91-100": {
                        "gradient_l2": 21.313791942596435,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7273097826086956,
                        "train_loss": 3.826762843132019,
                        "val_acc": 0.7733836206896553,
                        "val_ce_original": 0.6497333492835363,
                        "val_ce_sample_weighted": 0.6605205371462066
                      }
                    },
                    "selected": {
                      "gradient_l2": 26.501523971557617,
                      "learning_rate": 0.001,
                      "train_acc": 0.7269021739130435,
                      "train_loss": 3.8621622447309822,
                      "val_acc": 0.7866379310344828,
                      "val_ce_original": 0.6257018784681956,
                      "val_ce_sample_weighted": 0.6356506070186352
                    },
                    "selected_epoch": 85,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed2-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.029487609863281,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5018206521739131,
                        "train_loss": 5.631195621654905,
                        "val_acc": 0.534698275862069,
                        "val_ce_original": 1.1383029369513193,
                        "val_ce_sample_weighted": 1.1432659543793775
                      },
                      "11-20": {
                        "gradient_l2": 11.293589305877685,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5969836956521739,
                        "train_loss": 4.949008819974702,
                        "val_acc": 0.6287715517241379,
                        "val_ce_original": 0.9631139552593233,
                        "val_ce_sample_weighted": 0.970734714639598
                      },
                      "21-30": {
                        "gradient_l2": 12.82929048538208,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6250815217391306,
                        "train_loss": 4.679671983472232,
                        "val_acc": 0.6606681034482759,
                        "val_ce_original": 0.888510293563207,
                        "val_ce_sample_weighted": 0.8973948439647412
                      },
                      "81-90": {
                        "gradient_l2": 17.30872678756714,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.700570652173913,
                        "train_loss": 4.038622279413816,
                        "val_acc": 0.7324353448275862,
                        "val_ce_original": 0.7201444184780121,
                        "val_ce_sample_weighted": 0.7311931814613013
                      },
                      "91-100": {
                        "gradient_l2": 17.381395149230958,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.705570652173913,
                        "train_loss": 3.998885524272919,
                        "val_acc": 0.7280172413793103,
                        "val_ce_original": 0.7158078255256016,
                        "val_ce_sample_weighted": 0.7273579442295535
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.010683059692383,
                      "learning_rate": 0.001,
                      "train_acc": 0.6956521739130435,
                      "train_loss": 4.0152808140064105,
                      "val_acc": 0.7446120689655172,
                      "val_ce_original": 0.7187982777754466,
                      "val_ce_sample_weighted": 0.7301824534761494
                    },
                    "selected_epoch": 89,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed2-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.174680423736572,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.47654891304347835,
                        "train_loss": 5.784063508592803,
                        "val_acc": 0.519719827586207,
                        "val_ce_original": 1.1696355303128558,
                        "val_ce_sample_weighted": 1.1740292925259161
                      },
                      "11-20": {
                        "gradient_l2": 11.6798996925354,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5808152173913043,
                        "train_loss": 5.121757259040043,
                        "val_acc": 0.6261853448275863,
                        "val_ce_original": 0.9901124723752339,
                        "val_ce_sample_weighted": 0.9966437816619873
                      },
                      "21-30": {
                        "gradient_l2": 12.510975551605224,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6159510869565217,
                        "train_loss": 4.814259159153906,
                        "val_acc": 0.6604525862068964,
                        "val_ce_original": 0.9073447839419047,
                        "val_ce_sample_weighted": 0.9153371771861766
                      },
                      "81-90": {
                        "gradient_l2": 17.798695659637453,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6932880434782608,
                        "train_loss": 4.139564988530916,
                        "val_acc": 0.7276939655172413,
                        "val_ce_original": 0.7269622693459195,
                        "val_ce_sample_weighted": 0.7373855373982725
                      },
                      "91-100": {
                        "gradient_l2": 16.676428699493407,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6945380434782609,
                        "train_loss": 4.1037932062971185,
                        "val_acc": 0.725646551724138,
                        "val_ce_original": 0.7225517712036769,
                        "val_ce_sample_weighted": 0.7328081654063586
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.282561302185059,
                      "learning_rate": 0.001,
                      "train_acc": 0.7005434782608696,
                      "train_loss": 4.071779123668013,
                      "val_acc": 0.7435344827586207,
                      "val_ce_original": 0.7105802893638611,
                      "val_ce_sample_weighted": 0.7211102740517978
                    },
                    "selected_epoch": 100,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-C-BNCI2014001-seed2-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.900748920440673,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4860326086956522,
                        "train_loss": 5.735900359318174,
                        "val_acc": 0.5198275862068965,
                        "val_ce_original": 1.1759812132517495,
                        "val_ce_sample_weighted": 1.178486189143411
                      },
                      "11-20": {
                        "gradient_l2": 13.350512409210205,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5915217391304348,
                        "train_loss": 5.019221845166436,
                        "val_acc": 0.6137931034482759,
                        "val_ce_original": 0.9967171132564545,
                        "val_ce_sample_weighted": 0.9994053889965189
                      },
                      "21-30": {
                        "gradient_l2": 13.525936508178711,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6221739130434782,
                        "train_loss": 4.731531442033834,
                        "val_acc": 0.656896551724138,
                        "val_ce_original": 0.9168773162364958,
                        "val_ce_sample_weighted": 0.9189728257984952
                      },
                      "81-90": {
                        "gradient_l2": 17.869595527648926,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6979076086956522,
                        "train_loss": 4.047221750226514,
                        "val_acc": 0.7088362068965517,
                        "val_ce_original": 0.7567623164256415,
                        "val_ce_sample_weighted": 0.7581373504523572
                      },
                      "91-100": {
                        "gradient_l2": 16.2825719833374,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.701929347826087,
                        "train_loss": 3.985378826486653,
                        "val_acc": 0.7169181034482758,
                        "val_ce_original": 0.7419850907723109,
                        "val_ce_sample_weighted": 0.7429309322916229
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.220366477966309,
                      "learning_rate": 0.001,
                      "train_acc": 0.7010869565217391,
                      "train_loss": 4.003510767015918,
                      "val_acc": 0.7295258620689655,
                      "val_ce_original": 0.7373322765032451,
                      "val_ce_sample_weighted": 0.7384366824709135
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-K-BNCI2014001-seed1-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.201784944534301,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.48676630434782603,
                        "train_loss": 5.75584370761082,
                        "val_acc": 0.5580818965517241,
                        "val_ce_original": 1.148691690762838,
                        "val_ce_sample_weighted": 1.150294400289141
                      },
                      "11-20": {
                        "gradient_l2": 14.203268241882324,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5941304347826086,
                        "train_loss": 5.024993778097219,
                        "val_acc": 0.6485991379310345,
                        "val_ce_original": 0.9591721391677857,
                        "val_ce_sample_weighted": 0.9618834331117828
                      },
                      "21-30": {
                        "gradient_l2": 14.656906414031983,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6302717391304349,
                        "train_loss": 4.7098604531123724,
                        "val_acc": 0.6794181034482758,
                        "val_ce_original": 0.8739341334501903,
                        "val_ce_sample_weighted": 0.8771372392259795
                      },
                      "81-90": {
                        "gradient_l2": 15.988911151885986,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6985869565217391,
                        "train_loss": 4.065684793735373,
                        "val_acc": 0.7387931034482759,
                        "val_ce_original": 0.7201068633794784,
                        "val_ce_sample_weighted": 0.7247735023498536
                      },
                      "91-100": {
                        "gradient_l2": 15.980960464477539,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7077717391304348,
                        "train_loss": 4.029337674995949,
                        "val_acc": 0.7363146551724137,
                        "val_ce_original": 0.7202130633592606,
                        "val_ce_sample_weighted": 0.7248497983504987
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.607243537902832,
                      "learning_rate": 0.001,
                      "train_acc": 0.7057065217391304,
                      "train_loss": 4.016850919559084,
                      "val_acc": 0.7575431034482759,
                      "val_ce_original": 0.6977779507637024,
                      "val_ce_sample_weighted": 0.7017431608561812
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-K-BNCI2014001-seed1-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.045300626754761,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5063858695652174,
                        "train_loss": 5.610378637807122,
                        "val_acc": 0.5853448275862069,
                        "val_ce_original": 1.1122307888666787,
                        "val_ce_sample_weighted": 1.1133259740369075
                      },
                      "11-20": {
                        "gradient_l2": 15.060795307159424,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6206793478260869,
                        "train_loss": 4.8254549906171595,
                        "val_acc": 0.6873922413793104,
                        "val_ce_original": 0.9034237738450368,
                        "val_ce_sample_weighted": 0.9050775441630133
                      },
                      "21-30": {
                        "gradient_l2": 15.248072147369385,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6575815217391304,
                        "train_loss": 4.5044805761041316,
                        "val_acc": 0.7160560344827587,
                        "val_ce_original": 0.8087223037083945,
                        "val_ce_sample_weighted": 0.8106045262566928
                      },
                      "81-90": {
                        "gradient_l2": 17.408975982666014,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7330978260869565,
                        "train_loss": 3.8014754673530318,
                        "val_acc": 0.7686422413793104,
                        "val_ce_original": 0.6500809856255849,
                        "val_ce_sample_weighted": 0.6517016449878956
                      },
                      "91-100": {
                        "gradient_l2": 17.526612281799316,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7336956521739131,
                        "train_loss": 3.7841791888763163,
                        "val_acc": 0.7686422413793104,
                        "val_ce_original": 0.6429245022932688,
                        "val_ce_sample_weighted": 0.6444288222954191
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.724903106689453,
                      "learning_rate": 0.001,
                      "train_acc": 0.7388586956521739,
                      "train_loss": 3.7995822265230377,
                      "val_acc": 0.7801724137931034,
                      "val_ce_original": 0.6313495179017384,
                      "val_ce_sample_weighted": 0.6314863994203764
                    },
                    "selected_epoch": 92,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-K-BNCI2014001-seed1-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.666032457351685,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.47317934782608695,
                        "train_loss": 5.790351601304679,
                        "val_acc": 0.5357758620689655,
                        "val_ce_original": 1.1712957259019217,
                        "val_ce_sample_weighted": 1.1726902114933935
                      },
                      "11-20": {
                        "gradient_l2": 12.948232269287109,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5743478260869564,
                        "train_loss": 5.10355091177184,
                        "val_acc": 0.6329741379310344,
                        "val_ce_original": 0.993223909934362,
                        "val_ce_sample_weighted": 0.9962596021849535
                      },
                      "21-30": {
                        "gradient_l2": 13.679144096374511,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6112771739130435,
                        "train_loss": 4.805957045637328,
                        "val_acc": 0.6651939655172414,
                        "val_ce_original": 0.9089168000221253,
                        "val_ce_sample_weighted": 0.9126808421365146
                      },
                      "81-90": {
                        "gradient_l2": 16.86601333618164,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6892934782608695,
                        "train_loss": 4.163021126697803,
                        "val_acc": 0.7245689655172415,
                        "val_ce_original": 0.7447778077920277,
                        "val_ce_sample_weighted": 0.7493171369207318
                      },
                      "91-100": {
                        "gradient_l2": 17.256428813934328,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6886141304347826,
                        "train_loss": 4.138649243321912,
                        "val_acc": 0.7239224137931035,
                        "val_ce_original": 0.7469023935000102,
                        "val_ce_sample_weighted": 0.7518670376004845
                      }
                    },
                    "selected": {
                      "gradient_l2": 12.719313621520996,
                      "learning_rate": 0.001,
                      "train_acc": 0.6872282608695652,
                      "train_loss": 4.155503807396724,
                      "val_acc": 0.7338362068965517,
                      "val_ce_original": 0.7417808433373769,
                      "val_ce_sample_weighted": 0.7461439494428963
                    },
                    "selected_epoch": 87,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-K-BNCI2014001-seed1-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.48269271850586,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.49736413043478267,
                        "train_loss": 5.659675880136161,
                        "val_acc": 0.5491379310344828,
                        "val_ce_original": 1.1365525142351784,
                        "val_ce_sample_weighted": 1.1374847013374856
                      },
                      "11-20": {
                        "gradient_l2": 12.99524908065796,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.613179347826087,
                        "train_loss": 4.871817406292619,
                        "val_acc": 0.6661637931034482,
                        "val_ce_original": 0.9261017962296803,
                        "val_ce_sample_weighted": 0.9274355025127017
                      },
                      "21-30": {
                        "gradient_l2": 14.282278060913086,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6498641304347824,
                        "train_loss": 4.555162914868059,
                        "val_acc": 0.6903017241379311,
                        "val_ce_original": 0.8428523872296015,
                        "val_ce_sample_weighted": 0.844487905296786
                      },
                      "81-90": {
                        "gradient_l2": 16.400273418426515,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7143750000000001,
                        "train_loss": 3.920968298254342,
                        "val_acc": 0.7542025862068965,
                        "val_ce_original": 0.6830165400107702,
                        "val_ce_sample_weighted": 0.6833308924888742
                      },
                      "91-100": {
                        "gradient_l2": 17.950419425964355,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7162771739130435,
                        "train_loss": 3.8943647668279455,
                        "val_acc": 0.7573275862068967,
                        "val_ce_original": 0.6717963914076487,
                        "val_ce_sample_weighted": 0.67257953162851
                      }
                    },
                    "selected": {
                      "gradient_l2": 22.153959274291992,
                      "learning_rate": 0.001,
                      "train_acc": 0.7138586956521739,
                      "train_loss": 3.8941083406579904,
                      "val_acc": 0.7640086206896551,
                      "val_ce_original": 0.6740034441153209,
                      "val_ce_sample_weighted": 0.6747384482416613
                    },
                    "selected_epoch": 96,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-K-BNCI2014001-seed1-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.900383710861206,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4980434782608696,
                        "train_loss": 5.649198117749444,
                        "val_acc": 0.5548491379310345,
                        "val_ce_original": 1.1271534089247386,
                        "val_ce_sample_weighted": 1.1283489044370323
                      },
                      "11-20": {
                        "gradient_l2": 12.369537734985352,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6063586956521739,
                        "train_loss": 4.887253261434621,
                        "val_acc": 0.6616379310344828,
                        "val_ce_original": 0.9228243275483449,
                        "val_ce_sample_weighted": 0.9247780181210616
                      },
                      "21-30": {
                        "gradient_l2": 13.421652126312257,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6469293478260869,
                        "train_loss": 4.563749529575479,
                        "val_acc": 0.6940732758620689,
                        "val_ce_original": 0.8318169118960699,
                        "val_ce_sample_weighted": 0.8340398391772961
                      },
                      "81-90": {
                        "gradient_l2": 18.837837314605714,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7166847826086957,
                        "train_loss": 3.9075697282264974,
                        "val_acc": 0.768426724137931,
                        "val_ce_original": 0.6648205155134201,
                        "val_ce_sample_weighted": 0.6657287332518348
                      },
                      "91-100": {
                        "gradient_l2": 17.4020396232605,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7222554347826089,
                        "train_loss": 3.856181491654495,
                        "val_acc": 0.7692887931034482,
                        "val_ce_original": 0.6585006777445475,
                        "val_ce_sample_weighted": 0.6594740522318873
                      }
                    },
                    "selected": {
                      "gradient_l2": 13.930924415588379,
                      "learning_rate": 0.001,
                      "train_acc": 0.7230978260869565,
                      "train_loss": 3.899310218876806,
                      "val_acc": 0.7844827586206896,
                      "val_ce_original": 0.6508491615454356,
                      "val_ce_sample_weighted": 0.6516299884894798
                    },
                    "selected_epoch": 87,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-K-BNCI2014001-seed1-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.235299396514893,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.49695652173913035,
                        "train_loss": 5.65189296294903,
                        "val_acc": 0.565301724137931,
                        "val_ce_original": 1.1274182645479838,
                        "val_ce_sample_weighted": 1.1288740301954334
                      },
                      "11-20": {
                        "gradient_l2": 14.172687530517578,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6166032608695652,
                        "train_loss": 4.838533599623319,
                        "val_acc": 0.6842672413793103,
                        "val_ce_original": 0.9020568112532297,
                        "val_ce_sample_weighted": 0.9049455755743485
                      },
                      "21-30": {
                        "gradient_l2": 14.38425931930542,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6599184782608696,
                        "train_loss": 4.4963277068631395,
                        "val_acc": 0.7198275862068966,
                        "val_ce_original": 0.8073853256305059,
                        "val_ce_sample_weighted": 0.8108649609417752
                      },
                      "81-90": {
                        "gradient_l2": 19.841434478759766,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.726983695652174,
                        "train_loss": 3.8201623920736636,
                        "val_acc": 0.7657327586206897,
                        "val_ce_original": 0.6615570028622946,
                        "val_ce_sample_weighted": 0.6643293099156742
                      },
                      "91-100": {
                        "gradient_l2": 19.18109769821167,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7346195652173914,
                        "train_loss": 3.781987227653635,
                        "val_acc": 0.7714439655172413,
                        "val_ce_original": 0.6478955394029617,
                        "val_ce_sample_weighted": 0.6506689682089049
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.657207489013672,
                      "learning_rate": 0.001,
                      "train_acc": 0.7263586956521739,
                      "train_loss": 3.7566826261323074,
                      "val_acc": 0.7855603448275862,
                      "val_ce_original": 0.6268115560213725,
                      "val_ce_sample_weighted": 0.6281040536946264
                    },
                    "selected_epoch": 99,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-K-BNCI2014001-seed1-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.60753846168518,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.48442934782608693,
                        "train_loss": 5.698966732518427,
                        "val_acc": 0.5482758620689656,
                        "val_ce_original": 1.1414445149898527,
                        "val_ce_sample_weighted": 1.1430201501681885
                      },
                      "11-20": {
                        "gradient_l2": 12.431504154205323,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.596195652173913,
                        "train_loss": 4.98060809086109,
                        "val_acc": 0.6423491379310344,
                        "val_ce_original": 0.951392365694046,
                        "val_ce_sample_weighted": 0.9537445370493265
                      },
                      "21-30": {
                        "gradient_l2": 14.003595638275147,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6317663043478261,
                        "train_loss": 4.682237715145638,
                        "val_acc": 0.6751077586206897,
                        "val_ce_original": 0.8704194764296214,
                        "val_ce_sample_weighted": 0.872860519639377
                      },
                      "81-90": {
                        "gradient_l2": 15.586665439605714,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7011956521739131,
                        "train_loss": 4.018360109575864,
                        "val_acc": 0.7353448275862069,
                        "val_ce_original": 0.7184750626484553,
                        "val_ce_sample_weighted": 0.7206104825282917
                      },
                      "91-100": {
                        "gradient_l2": 16.85754976272583,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7073913043478262,
                        "train_loss": 3.9765611689666223,
                        "val_acc": 0.7479525862068964,
                        "val_ce_original": 0.7014684452613195,
                        "val_ce_sample_weighted": 0.7033048598930753
                      }
                    },
                    "selected": {
                      "gradient_l2": 11.930859565734863,
                      "learning_rate": 0.001,
                      "train_acc": 0.7040760869565217,
                      "train_loss": 3.95133795409367,
                      "val_acc": 0.7640086206896551,
                      "val_ce_original": 0.6940400501092275,
                      "val_ce_sample_weighted": 0.6965820481037271
                    },
                    "selected_epoch": 94,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-K-BNCI2014001-seed1-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 9.30199236869812,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.4723641304347826,
                        "train_loss": 5.813284223655174,
                        "val_acc": 0.5309267241379311,
                        "val_ce_original": 1.1745430847009022,
                        "val_ce_sample_weighted": 1.1757785784787145
                      },
                      "11-20": {
                        "gradient_l2": 12.452635288238525,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5764402173913045,
                        "train_loss": 5.135553331210696,
                        "val_acc": 0.6265086206896552,
                        "val_ce_original": 0.9965496830145518,
                        "val_ce_sample_weighted": 0.9988957425643659
                      },
                      "21-30": {
                        "gradient_l2": 13.699942874908448,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6171739130434781,
                        "train_loss": 4.821235363236789,
                        "val_acc": 0.6697198275862069,
                        "val_ce_original": 0.9018582646052045,
                        "val_ce_sample_weighted": 0.9046900954739799
                      },
                      "81-90": {
                        "gradient_l2": 16.03323678970337,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7013586956521739,
                        "train_loss": 4.131866180074626,
                        "val_acc": 0.7294181034482758,
                        "val_ce_original": 0.7252314480145772,
                        "val_ce_sample_weighted": 0.7290659074125619
                      },
                      "91-100": {
                        "gradient_l2": 15.637453937530518,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7013315217391305,
                        "train_loss": 4.077845966815948,
                        "val_acc": 0.7289870689655172,
                        "val_ce_original": 0.7100680466492971,
                        "val_ce_sample_weighted": 0.713458931035009
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.86227798461914,
                      "learning_rate": 0.001,
                      "train_acc": 0.7057065217391304,
                      "train_loss": 4.103000102372005,
                      "val_acc": 0.7446120689655172,
                      "val_ce_original": 0.7146133999029796,
                      "val_ce_sample_weighted": 0.71852282203477
                    },
                    "selected_epoch": 88,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-K-BNCI2014001-seed1-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 10.281662368774414,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.47774456521739134,
                        "train_loss": 5.7783153114647705,
                        "val_acc": 0.5455818965517241,
                        "val_ce_original": 1.161735057036082,
                        "val_ce_sample_weighted": 1.163803626340011
                      },
                      "11-20": {
                        "gradient_l2": 13.191867256164551,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5814945652173914,
                        "train_loss": 5.067446929010852,
                        "val_acc": 0.6317887931034483,
                        "val_ce_original": 0.9850415730476378,
                        "val_ce_sample_weighted": 0.9884642325598616
                      },
                      "21-30": {
                        "gradient_l2": 14.069709396362304,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6153804347826087,
                        "train_loss": 4.772963535374609,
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
                "phase_class_rec
```
