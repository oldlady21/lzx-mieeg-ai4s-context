# State 阅读分段 52

完整脱敏文件：`ai4s/programs/mvcnet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`093ed5a398310d9e5becd942186041c51e388fb87d426b0459019f9b9c783d1f`。UTF-8 字节范围：[25500000, 26000000) / 32954666。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
            "21-30": {
                        "gradient_l2": 24.033495903015137,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.722038043478261,
                        "train_loss": 3.142680797083625,
                        "val_acc": 0.722521551724138,
                        "val_ce_original": 0.7263906051715214,
                        "val_ce_sample_weighted": 0.7299662534532876
                      },
                      "81-90": {
                        "gradient_l2": 21.4284309387207,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7796195652173914,
                        "train_loss": 2.597510412849229,
                        "val_acc": 0.7615301724137931,
                        "val_ce_original": 0.6343182607491811,
                        "val_ce_sample_weighted": 0.6408543008154834
                      },
                      "91-100": {
                        "gradient_l2": 18.776246547698975,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7858967391304347,
                        "train_loss": 2.5294760985621094,
                        "val_acc": 0.7614224137931034,
                        "val_ce_original": 0.6325248064597447,
                        "val_ce_sample_weighted": 0.6393367942037254
                      }
                    },
                    "selected": {
                      "gradient_l2": 23.257646560668945,
                      "learning_rate": 0.001,
                      "train_acc": 0.7763586956521739,
                      "train_loss": 2.612619363028428,
                      "val_acc": 0.78125,
                      "val_ce_original": 0.6181467135747274,
                      "val_ce_sample_weighted": 0.624403161221537
                    },
                    "selected_epoch": 72,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-A-BNCI2014001-seed16-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 20.51663007736206,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5692119565217392,
                        "train_loss": 4.225585520267487,
                        "val_acc": 0.6165948275862069,
                        "val_ce_original": 0.9497707811991374,
                        "val_ce_sample_weighted": 0.9557708117468604
                      },
                      "11-20": {
                        "gradient_l2": 22.053174018859863,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6949728260869565,
                        "train_loss": 3.35771948016923,
                        "val_acc": 0.7258620689655172,
                        "val_ce_original": 0.7286634449164072,
                        "val_ce_sample_weighted": 0.7360574671934391
                      },
                      "21-30": {
                        "gradient_l2": 24.46831569671631,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7254619565217391,
                        "train_loss": 3.069221708281287,
                        "val_acc": 0.758728448275862,
                        "val_ce_original": 0.6619740643103917,
                        "val_ce_sample_weighted": 0.6680371432468808
                      },
                      "81-90": {
                        "gradient_l2": 20.11598072052002,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7871195652173913,
                        "train_loss": 2.4919264273396853,
                        "val_acc": 0.7914870689655172,
                        "val_ce_original": 0.5633696440855662,
                        "val_ce_sample_weighted": 0.5727093780862874
                      },
                      "91-100": {
                        "gradient_l2": 19.388575172424318,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7943478260869565,
                        "train_loss": 2.441322717789946,
                        "val_acc": 0.7908405172413794,
                        "val_ce_original": 0.5622895264625549,
                        "val_ce_sample_weighted": 0.5722696419933746
                      }
                    },
                    "selected": {
                      "gradient_l2": 23.175251007080078,
                      "learning_rate": 0.001,
                      "train_acc": 0.7877717391304347,
                      "train_loss": 2.4859626190415742,
                      "val_acc": 0.8049568965517241,
                      "val_ce_original": 0.5459860314925512,
                      "val_ce_sample_weighted": 0.5561147630214691
                    },
                    "selected_epoch": 86,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-A-BNCI2014001-seed16-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 18.7584077835083,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5575543478260869,
                        "train_loss": 4.3345184761902384,
                        "val_acc": 0.5904094827586207,
                        "val_ce_original": 0.995081800222397,
                        "val_ce_sample_weighted": 1.0031154899761594
                      },
                      "11-20": {
                        "gradient_l2": 19.58969955444336,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.68125,
                        "train_loss": 3.5049027562141424,
                        "val_acc": 0.6886853448275863,
                        "val_ce_original": 0.7986795707543691,
                        "val_ce_sample_weighted": 0.806288028791033
                      },
                      "21-30": {
                        "gradient_l2": 21.78537712097168,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7086413043478261,
                        "train_loss": 3.265323416529031,
                        "val_acc": 0.7176724137931034,
                        "val_ce_original": 0.7421037811040877,
                        "val_ce_sample_weighted": 0.7485369485000083
                      },
                      "81-90": {
                        "gradient_l2": 20.191231536865235,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7643478260869565,
                        "train_loss": 2.740122653287032,
                        "val_acc": 0.7546336206896551,
                        "val_ce_original": 0.6479528026779493,
                        "val_ce_sample_weighted": 0.6589577139451586
                      },
                      "91-100": {
                        "gradient_l2": 18.946578311920167,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7739945652173914,
                        "train_loss": 2.6725991462839063,
                        "val_acc": 0.7550646551724137,
                        "val_ce_original": 0.6407257445653279,
                        "val_ce_sample_weighted": 0.6516850355370292
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.36331558227539,
                      "learning_rate": 0.001,
                      "train_acc": 0.7614130434782609,
                      "train_loss": 2.7724090526843894,
                      "val_acc": 0.7683189655172413,
                      "val_ce_original": 0.6349598069985708,
                      "val_ce_sample_weighted": 0.6475061805083834
                    },
                    "selected_epoch": 81,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-A-BNCI2014001-seed16-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 21.336192989349364,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5611141304347826,
                        "train_loss": 4.356923969038602,
                        "val_acc": 0.6026939655172413,
                        "val_ce_original": 0.9856189513206483,
                        "val_ce_sample_weighted": 0.9899271424474385
                      },
                      "11-20": {
                        "gradient_l2": 20.744511699676515,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6770380434782608,
                        "train_loss": 3.56832183846112,
                        "val_acc": 0.6922413793103448,
                        "val_ce_original": 0.8025576535860699,
                        "val_ce_sample_weighted": 0.8062932552962467
                      },
                      "21-30": {
                        "gradient_l2": 23.39797134399414,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7052717391304348,
                        "train_loss": 3.326367816020703,
                        "val_acc": 0.7201508620689656,
                        "val_ce_original": 0.750017348130544,
                        "val_ce_sample_weighted": 0.7521676316343504
                      },
                      "81-90": {
                        "gradient_l2": 21.947734832763672,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.76625,
                        "train_loss": 2.7495661143598884,
                        "val_acc": 0.7599137931034482,
                        "val_ce_original": 0.6352446373303731,
                        "val_ce_sample_weighted": 0.6457949356786136
                      },
                      "91-100": {
                        "gradient_l2": 17.959779453277587,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.769891304347826,
                        "train_loss": 2.7049524157211695,
                        "val_acc": 0.7582974137931033,
                        "val_ce_original": 0.6286941983302435,
                        "val_ce_sample_weighted": 0.6393062662461707
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.685304641723633,
                      "learning_rate": 0.001,
                      "train_acc": 0.7627717391304348,
                      "train_loss": 2.767893602108133,
                      "val_acc": 0.7780172413793104,
                      "val_ce_original": 0.6231685817241669,
                      "val_ce_sample_weighted": 0.6345729355154366
                    },
                    "selected_epoch": 81,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-A-BNCI2014001-seed16-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 18.90956163406372,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5670108695652174,
                        "train_loss": 4.2785544206356185,
                        "val_acc": 0.5961206896551724,
                        "val_ce_original": 0.9990950218836465,
                        "val_ce_sample_weighted": 0.9969003198475672
                      },
                      "11-20": {
                        "gradient_l2": 20.612272834777833,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6849456521739131,
                        "train_loss": 3.469912926904086,
                        "val_acc": 0.6898706896551725,
                        "val_ce_original": 0.8249991476535797,
                        "val_ce_sample_weighted": 0.8208632458900583
                      },
                      "21-30": {
                        "gradient_l2": 22.914358711242677,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7075271739130434,
                        "train_loss": 3.2481384951492833,
                        "val_acc": 0.7146551724137932,
                        "val_ce_original": 0.7698974148432415,
                        "val_ce_sample_weighted": 0.7667359093139912
                      },
                      "81-90": {
                        "gradient_l2": 21.073377799987792,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7634782608695653,
                        "train_loss": 2.711216107113608,
                        "val_acc": 0.7496767241379311,
                        "val_ce_original": 0.6887641125917435,
                        "val_ce_sample_weighted": 0.6843286018947076
                      },
                      "91-100": {
                        "gradient_l2": 18.667998790740967,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.768070652173913,
                        "train_loss": 2.6634111478410913,
                        "val_acc": 0.7498922413793104,
                        "val_ce_original": 0.6966627661387126,
                        "val_ce_sample_weighted": 0.691669042357083
                      }
                    },
                    "selected": {
                      "gradient_l2": 24.520936965942383,
                      "learning_rate": 0.001,
                      "train_acc": 0.7622282608695652,
                      "train_loss": 2.7159979302307655,
                      "val_acc": 0.7650862068965517,
                      "val_ce_original": 0.6860003550847371,
                      "val_ce_sample_weighted": 0.6804122452078194
                    },
                    "selected_epoch": 88,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-A-BNCI2014001-seed17-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 23.017193603515626,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5589402173913044,
                        "train_loss": 4.336389872123455,
                        "val_acc": 0.5995689655172414,
                        "val_ce_original": 0.992017118136088,
                        "val_ce_sample_weighted": 0.9960014026740502
                      },
                      "11-20": {
                        "gradient_l2": 24.884598350524904,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6715489130434782,
                        "train_loss": 3.543204605990443,
                        "val_acc": 0.6928879310344829,
                        "val_ce_original": 0.802133797009786,
                        "val_ce_sample_weighted": 0.8112568238685871
                      },
                      "21-30": {
                        "gradient_l2": 22.28765296936035,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7052173913043479,
                        "train_loss": 3.2678994367862564,
                        "val_acc": 0.7264008620689655,
                        "val_ce_original": 0.7373408887783687,
                        "val_ce_sample_weighted": 0.7495062212491858
                      },
                      "81-90": {
                        "gradient_l2": 21.203536605834962,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7667119565217391,
                        "train_loss": 2.7135102189820386,
                        "val_acc": 0.7551724137931035,
                        "val_ce_original": 0.6631450616319974,
                        "val_ce_sample_weighted": 0.6784920065053578
                      },
                      "91-100": {
                        "gradient_l2": 19.67520170211792,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7708967391304349,
                        "train_loss": 2.65899302322289,
                        "val_acc": 0.7539870689655173,
                        "val_ce_original": 0.6585656358798345,
                        "val_ce_sample_weighted": 0.6738620031496574
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.435420989990234,
                      "learning_rate": 0.001,
                      "train_acc": 0.7644021739130434,
                      "train_loss": 2.6874972129690238,
                      "val_acc": 0.7769396551724138,
                      "val_ce_original": 0.6385231246550878,
                      "val_ce_sample_weighted": 0.6536970698627932
                    },
                    "selected_epoch": 75,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-A-BNCI2014001-seed17-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 22.16595878601074,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5811141304347827,
                        "train_loss": 4.212351466047353,
                        "val_acc": 0.6054956896551723,
                        "val_ce_original": 0.9810019270579019,
                        "val_ce_sample_weighted": 0.9832491699991553
                      },
                      "11-20": {
                        "gradient_l2": 24.300181770324706,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7016032608695653,
                        "train_loss": 3.342837557299384,
                        "val_acc": 0.7067887931034483,
                        "val_ce_original": 0.7791456496715546,
                        "val_ce_sample_weighted": 0.7850419215087233
                      },
                      "21-30": {
                        "gradient_l2": 21.578027725219727,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7360597826086956,
                        "train_loss": 3.0603391092399073,
                        "val_acc": 0.7404094827586207,
                        "val_ce_original": 0.70893512348334,
                        "val_ce_sample_weighted": 0.7192179638763954
                      },
                      "81-90": {
                        "gradient_l2": 22.227044296264648,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7918206521739132,
                        "train_loss": 2.507123438243208,
                        "val_acc": 0.7658405172413792,
                        "val_ce_original": 0.6406043768922489,
                        "val_ce_sample_weighted": 0.6552169223797731
                      },
                      "91-100": {
                        "gradient_l2": 20.215374183654784,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7950000000000002,
                        "train_loss": 2.4511259685302607,
                        "val_acc": 0.7759698275862069,
                        "val_ce_original": 0.6265814692775408,
                        "val_ce_sample_weighted": 0.6418238768803662
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.045717239379883,
                      "learning_rate": 0.001,
                      "train_acc": 0.7934782608695652,
                      "train_loss": 2.4512287234437875,
                      "val_acc": 0.7931034482758621,
                      "val_ce_original": 0.6075272728999456,
                      "val_ce_sample_weighted": 0.6234295034203036
                    },
                    "selected_epoch": 96,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-A-BNCI2014001-seed17-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 22.56480541229248,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5452717391304348,
                        "train_loss": 4.435843357957642,
                        "val_acc": 0.5695043103448276,
                        "val_ce_original": 1.040021200577418,
                        "val_ce_sample_weighted": 1.0430349014956377
                      },
                      "11-20": {
                        "gradient_l2": 21.635606575012208,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6654891304347826,
                        "train_loss": 3.620695512048129,
                        "val_acc": 0.6757543103448276,
                        "val_ce_original": 0.8404658520221711,
                        "val_ce_sample_weighted": 0.8483633672368937
                      },
                      "21-30": {
                        "gradient_l2": 22.26031150817871,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6986413043478261,
                        "train_loss": 3.3513539215614054,
                        "val_acc": 0.7054956896551725,
                        "val_ce_original": 0.7915503704547882,
                        "val_ce_sample_weighted": 0.8030346477853841
                      },
                      "81-90": {
                        "gradient_l2": 20.822814750671387,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7635597826086956,
                        "train_loss": 2.7553540879282457,
                        "val_acc": 0.7377155172413794,
                        "val_ce_original": 0.7090064096450805,
                        "val_ce_sample_weighted": 0.7238587248941947
                      },
                      "91-100": {
                        "gradient_l2": 18.680699253082274,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.765516304347826,
                        "train_loss": 2.720619805311334,
                        "val_acc": 0.737823275862069,
                        "val_ce_original": 0.7103029349446296,
                        "val_ce_sample_weighted": 0.7256929562523448
                      }
                    },
                    "selected": {
                      "gradient_l2": 21.167531967163086,
                      "learning_rate": 0.001,
                      "train_acc": 0.7638586956521739,
                      "train_loss": 2.7401787001511146,
                      "val_acc": 0.7543103448275862,
                      "val_ce_original": 0.7085203389326732,
                      "val_ce_sample_weighted": 0.7228517018515488
                    },
                    "selected_epoch": 89,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-A-BNCI2014001-seed17-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 21.58332633972168,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5719836956521739,
                        "train_loss": 4.263226771765742,
                        "val_acc": 0.6006465517241378,
                        "val_ce_original": 0.9906246999899547,
                        "val_ce_sample_weighted": 0.9930904785106923
                      },
                      "11-20": {
                        "gradient_l2": 24.302299308776856,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6994836956521739,
                        "train_loss": 3.369582508761308,
                        "val_acc": 0.7034482758620689,
                        "val_ce_original": 0.7786949944496155,
                        "val_ce_sample_weighted": 0.787231741074858
                      },
                      "21-30": {
                        "gradient_l2": 21.738308334350585,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7281793478260871,
                        "train_loss": 3.1030397620694385,
                        "val_acc": 0.7223060344827587,
                        "val_ce_original": 0.728047395547231,
                        "val_ce_sample_weighted": 0.739547803586927
                      },
                      "81-90": {
                        "gradient_l2": 22.089079093933105,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7837771739130435,
                        "train_loss": 2.557963863323475,
                        "val_acc": 0.7601293103448276,
                        "val_ce_original": 0.6657772504289945,
                        "val_ce_sample_weighted": 0.6796540056323183
                      },
                      "91-100": {
                        "gradient_l2": 20.359221935272217,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7863043478260869,
                        "train_loss": 2.508646313280895,
                        "val_acc": 0.7631465517241379,
                        "val_ce_original": 0.6621601638197898,
                        "val_ce_sample_weighted": 0.6765726841215429
                      }
                    },
                    "selected": {
                      "gradient_l2": 21.383991241455078,
                      "learning_rate": 0.001,
                      "train_acc": 0.7861413043478261,
                      "train_loss": 2.5408859458462945,
                      "val_acc": 0.7726293103448276,
                      "val_ce_original": 0.6455388347307841,
                      "val_ce_sample_weighted": 0.6590459079578005
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-A-BNCI2014001-seed17-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 19.60879964828491,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5574456521739131,
                        "train_loss": 4.32992258236326,
                        "val_acc": 0.5931034482758621,
                        "val_ce_original": 1.004012579123179,
                        "val_ce_sample_weighted": 1.007756248424793
                      },
                      "11-20": {
                        "gradient_l2": 24.926174354553222,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6857880434782608,
                        "train_loss": 3.444857589129744,
                        "val_acc": 0.703448275862069,
                        "val_ce_original": 0.7881885818640391,
                        "val_ce_sample_weighted": 0.7975051100911765
                      },
                      "21-30": {
                        "gradient_l2": 20.68636589050293,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7190489130434783,
                        "train_loss": 3.155190333415722,
                        "val_acc": 0.728771551724138,
                        "val_ce_original": 0.7333819496631623,
                        "val_ce_sample_weighted": 0.7462040545611546
                      },
                      "81-90": {
                        "gradient_l2": 21.955073070526122,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7839130434782609,
                        "train_loss": 2.560941757415903,
                        "val_acc": 0.7676724137931034,
                        "val_ce_original": 0.6424208396673202,
                        "val_ce_sample_weighted": 0.6564423824178761
                      },
                      "91-100": {
                        "gradient_l2": 19.751031398773193,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7889673913043478,
                        "train_loss": 2.507142916835588,
                        "val_acc": 0.7654094827586206,
                        "val_ce_original": 0.6532575704654058,
                        "val_ce_sample_weighted": 0.6678249806165695
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.53569793701172,
                      "learning_rate": 0.001,
                      "train_acc": 0.7888586956521739,
                      "train_loss": 2.4987139085243486,
                      "val_acc": 0.7855603448275862,
                      "val_ce_original": 0.6267335077126821,
                      "val_ce_sample_weighted": 0.6418642422248577
                    },
                    "selected_epoch": 94,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-A-BNCI2014001-seed17-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 20.07153425216675,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5657608695652174,
                        "train_loss": 4.261416094056491,
                        "val_acc": 0.6054956896551724,
                        "val_ce_original": 0.9687819198767345,
                        "val_ce_sample_weighted": 0.9718158615046534
                      },
                      "11-20": {
                        "gradient_l2": 22.34194984436035,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7001902173913044,
                        "train_loss": 3.3379519943533276,
                        "val_acc": 0.7186422413793103,
                        "val_ce_original": 0.7333006453514099,
                        "val_ce_sample_weighted": 0.740027425720774
                      },
                      "21-30": {
                        "gradient_l2": 20.905022621154785,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7334239130434782,
                        "train_loss": 3.0154808903562613,
                        "val_acc": 0.7501077586206897,
                        "val_ce_original": 0.665453744928042,
                        "val_ce_sample_weighted": 0.6748224564667406
                      },
                      "81-90": {
                        "gradient_l2": 20.06077346801758,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7913315217391305,
                        "train_loss": 2.4441804302149803,
                        "val_acc": 0.7817887931034483,
                        "val_ce_original": 0.5907117220759392,
                        "val_ce_sample_weighted": 0.6006622374571603
                      },
                      "91-100": {
                        "gradient_l2": 21.301972961425783,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7987228260869565,
                        "train_loss": 2.3837752837559276,
                        "val_acc": 0.7793103448275863,
                        "val_ce_original": 0.5949804994463921,
                        "val_ce_sample_weighted": 0.6058575910227052
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.02049446105957,
                      "learning_rate": 0.001,
                      "train_acc": 0.8016304347826086,
                      "train_loss": 2.3995733713281564,
                      "val_acc": 0.7941810344827587,
                      "val_ce_original": 0.5854739209016164,
                      "val_ce_sample_weighted": 0.5966839780067575
                    },
                    "selected_epoch": 96,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-A-BNCI2014001-seed17-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 19.508580493927003,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5557880434782609,
                        "train_loss": 4.350912147965925,
                        "val_acc": 0.5859913793103448,
                        "val_ce_original": 1.0134180438518523,
                        "val_ce_sample_weighted": 1.0187277074517873
                      },
                      "11-20": {
                        "gradient_l2": 23.017184829711915,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.679320652173913,
                        "train_loss": 3.5036551368647606,
                        "val_acc": 0.6858836206896552,
                        "val_ce_original": 0.8265128759543101,
                        "val_ce_sample_weighted": 0.8349076016195889
                      },
                      "21-30": {
                        "gradient_l2": 20.12161979675293,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.709375,
                        "train_loss": 3.2462003161167274,
                        "val_acc": 0.7160560344827587,
                        "val_ce_original": 0.7736857831478119,
                        "val_ce_sample_weighted": 0.7849571383204953
                      },
                      "81-90": {
                        "gradient_l2": 20.4214656829834,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7683695652173913,
                        "train_loss": 2.682521482993816,
                        "val_acc": 0.746551724137931,
                        "val_ce_original": 0.7000190024574598,
                        "val_ce_sample_weighted": 0.7130777096440053
                      },
                      "91-100": {
                        "gradient_l2": 20.40662899017334,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7715760869565218,
                        "train_loss": 2.6370908003428886,
                        "val_acc": 0.7418103448275862,
                        "val_ce_original": 0.7041611644625664,
                        "val_ce_sample_weighted": 0.7176814298691421
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.56010627746582,
                      "learning_rate": 0.001,
                      "train_acc": 0.7595108695652174,
                      "train_loss": 2.6830117866910737,
                      "val_acc": 0.7618534482758621,
                      "val_ce_original": 0.698415074745814,
                      "val_ce_sample_weighted": 0.7128344250136408
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-A-BNCI2014001-seed17-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 19.94718208312988,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5495108695652174,
                        "train_loss": 4.422041348753305,
                        "val_acc": 0.5912715517241379,
                        "val_ce_original": 1.0187073858578999,
                        "val_ce_sample_weighted": 1.0224669641461865
                      },
                      "11-20": {
                        "gradient_l2": 23.04856433868408,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6676086956521738,
                        "train_loss": 3.6201713709995658,
                        "val_acc": 0.6956896551724138,
                        "val_ce_original": 0.8192850597699483,
                        "val_ce_sample_weighted": 0.8268581367772201
                      },
                      "21-30": {
                        "gradient_l2": 21.227898788452148,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6991576086956522,
                        "train_loss": 3.3592392292515982,
                        "val_acc": 0.721551724137931,
                        "val_ce_original": 0.7643001917997996,
                        "val_ce_sample_weighted": 0.7734339356422424
                      },
                      "81-90": {
                        "gradient_l2": 19.061759757995606,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7626902173913044,
                        "train_loss": 2.7699669562537093,
                        "val_acc": 0.7508620689655172,
                        "val_ce_original": 0.698301384250323,
                        "val_ce_sample_weighted": 0.7086273943555765
                      },
                      "91-100": {
                        "gradient_l2": 20.64963493347168,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7663586956521738,
                        "train_loss": 2.7216489352028947,
                        "val_acc": 0.7535560344827587,
                        "val_ce_original": 0.6909225757916768,
                        "val_ce_sample_weighted": 0.7017840768756538
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.5374698638916,
                      "learning_rate": 0.001,
                      "train_acc": 0.7665760869565217,
                      "train_loss": 2.7558215322165656,
                      "val_acc": 0.7704741379310345,
                      "val_ce_original": 0.684198013941447,
                      "val_ce_sample_weighted": 0.6953277844807197
                    },
                    "selected_epoch": 87,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-A-BNCI2014001-seed17-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 22.55033407211304,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5560326086956521,
                        "train_loss": 4.36144594940646,
                        "val_acc": 0.5952586206896551,
                        "val_ce_original": 1.0047231570879618,
                        "val_ce_sample_weighted": 1.0019905001952731
                      },
                      "11-20": {
                        "gradient_l2": 25.52040214538574,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6795652173913043,
                        "train_loss": 3.512374524412484,
                        "val_acc": 0.6850215517241379,
                        "val_ce_original": 0.8051924526691435,
                        "val_ce_sample_weighted": 0.807311480826345
                      },
                      "21-30": {
                        "gradient_l2": 23.687050437927248,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7097282608695652,
                        "train_loss": 3.259242216060902,
                        "val_acc": 0.7081896551724138,
                        "val_ce_original": 0.7632042457660039,
                        "val_ce_sample_weighted": 0.7653466697396902
                      },
                      "81-90": {
                        "gradient_l2": 20.45690698623657,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7692663043478261,
                        "train_loss": 2.706464571171794,
                        "val_acc": 0.7414870689655173,
                        "val_ce_original": 0.694489356080691,
                        "val_ce_sample_weighted": 0.6998019779550618
                      },
                      "91-100": {
                        "gradient_l2": 20.526950073242187,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7740489130434782,
                        "train_loss": 2.661623415659214,
                        "val_acc": 0.7450431034482758,
                        "val_ce_original": 0.6878778000672658,
                        "val_ce_sample_weighted": 0.6924624981551334
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.6917667388916,
                      "learning_rate": 0.001,
                      "train_acc": 0.7682065217391304,
                      "train_loss": 2.667924307543656,
                      "val_acc": 0.7575431034482759,
                      "val_ce_original": 0.6781003097693126,
                      "val_ce_sample_weighted": 0.6831260775697643
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed16-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.66354112625122,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5263315217391304,
                        "train_loss": 4.421967940905999,
                        "val_acc": 0.5623922413793103,
                        "val_ce_original": 1.058203403552373,
                        "val_ce_sample_weighted": 1.0656838392389232
                      },
                      "11-20": {
                        "gradient_l2": 18.32365026473999,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6369565217391304,
                        "train_loss": 3.669728871049552,
                        "val_acc": 0.659698275862069,
                        "val_ce_original": 0.8834100719292959,
                        "val_ce_sample_weighted": 0.8931594069661767
                      },
                      "21-30": {
                        "gradient_l2": 20.942518043518067,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6663043478260869,
                        "train_loss": 3.4209766770231314,
                        "val_acc": 0.7,
                        "val_ce_original": 0.8139469597736995,
                        "val_ce_sample_weighted": 0.824314077969255
                      },
                      "81-90": {
                        "gradient_l2": 18.524875354766845,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.728695652173913,
                        "train_loss": 2.873013148842187,
                        "val_acc": 0.7306034482758621,
                        "val_ce_original": 0.7165892352660497,
                        "val_ce_sample_weighted": 0.7277642703261868
                      },
                      "91-100": {
                        "gradient_l2": 20.9158917427063,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7350271739130434,
                        "train_loss": 2.8446948816036355,
                        "val_acc": 0.732219827586207,
                        "val_ce_original": 0.7252195658286411,
                        "val_ce_sample_weighted": 0.7370003475197431
                      }
                    },
                    "selected": {
                      "gradient_l2": 25.052867889404297,
                      "learning_rate": 0.001,
                      "train_acc": 0.73125,
                      "train_loss": 2.8899138878131736,
                      "val_acc": 0.7467672413793104,
                      "val_ce_original": 0.7145086705684662,
                      "val_ce_sample_weighted": 0.7265038952745241
                    },
                    "selected_epoch": 94,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed16-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.683490562438966,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5412228260869565,
                        "train_loss": 4.3273988990948125,
                        "val_acc": 0.5797413793103449,
                        "val_ce_original": 1.0340241416295368,
                        "val_ce_sample_weighted": 1.037907802030958
                      },
                      "11-20": {
                        "gradient_l2": 17.72498836517334,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6546467391304347,
                        "train_loss": 3.520631749465548,
                        "val_acc": 0.6768318965517242,
                        "val_ce_original": 0.8589307216803231,
                        "val_ce_sample_weighted": 0.8628908632130458
                      },
                      "21-30": {
                        "gradient_l2": 20.057940101623537,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.68875,
                        "train_loss": 3.243754685747212,
                        "val_acc": 0.7127155172413793,
                        "val_ce_original": 0.7874863429864247,
                        "val_ce_sample_weighted": 0.7925876522886341
                      },
                      "81-90": {
                        "gradient_l2": 18.489322090148924,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7485869565217391,
                        "train_loss": 2.6799121474397594,
                        "val_acc": 0.7715517241379309,
                        "val_ce_original": 0.6661136583487193,
                        "val_ce_sample_weighted": 0.6710870831177153
                      },
                      "91-100": {
                        "gradient_l2": 19.528013896942138,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7558695652173913,
                        "train_loss": 2.6283048506440787,
                        "val_acc": 0.7751077586206897,
                        "val_ce_original": 0.6679459041357041,
                        "val_ce_sample_weighted": 0.6736022065425742
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.519872665405273,
                      "learning_rate": 0.001,
                      "train_acc": 0.7421195652173913,
                      "train_loss": 2.721294431850828,
                      "val_acc": 0.7877155172413793,
                      "val_ce_original": 0.6433858931064605,
                      "val_ce_sample_weighted": 0.6492777189304089
                    },
                    "selected_epoch": 87,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed16-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.71897201538086,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5130163043478262,
                        "train_loss": 4.519239224236587,
                        "val_acc": 0.5520474137931034,
                        "val_ce_original": 1.0860777179400125,
                        "val_ce_sample_weighted": 1.091680269611293
                      },
                      "11-20": {
                        "gradient_l2": 17.223810482025147,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6198097826086957,
                        "train_loss": 3.7685223464308115,
                        "val_acc": 0.6313577586206897,
                        "val_ce_original": 0.9263295209407806,
                        "val_ce_sample_weighted": 0.9334181084715087
                      },
                      "21-30": {
                        "gradient_l2": 19.614974403381346,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6536141304347826,
                        "train_loss": 3.504651441245243,
                        "val_acc": 0.6704741379310344,
                        "val_ce_original": 0.8558945409456887,
                        "val_ce_sample_weighted": 0.8644160375512879
                      },
                      "81-90": {
                        "gradient_l2": 17.127327537536623,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7122826086956521,
                        "train_loss": 2.977162417461132,
                        "val_acc": 0.7162715517241379,
                        "val_ce_original": 0.7441108791033427,
                        "val_ce_sample_weighted": 0.7552445592551396
                      },
                      "91-100": {
                        "gradient_l2": 20.07668218612671,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7197826086956522,
                        "train_loss": 2.9241078150683437,
                        "val_acc": 0.7162715517241379,
                        "val_ce_original": 0.7470586389303209,
                        "val_ce_sample_weighted": 0.7579333433817173
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.882009506225586,
                      "learning_rate": 0.001,
                      "train_acc": 0.7171195652173913,
                      "train_loss": 2.9900470108821473,
                      "val_acc": 0.7359913793103449,
                      "val_ce_original": 0.7313202440738678,
                      "val_ce_sample_weighted": 0.7422245956700424
                    },
                    "selected_epoch": 88,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed16-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.810588932037355,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5392119565217393,
                        "train_loss": 4.3537557626592704,
                        "val_acc": 0.5773706896551725,
                        "val_ce_original": 1.0393030055363972,
                        "val_ce_sample_weighted": 1.0436946094036101
                      },
                      "11-20": {
                        "gradient_l2": 18.223519325256348,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6501630434782608,
                        "train_loss": 3.5689092192156564,
                        "val_acc": 0.6704741379310345,
                        "val_ce_original": 0.8635756488641103,
                        "val_ce_sample_weighted": 0.8689360614480643
                      },
                      "21-30": {
                        "gradient_l2": 19.727093410491943,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6829619565217391,
                        "train_loss": 3.310958849150558,
                        "val_acc": 0.7064655172413794,
                        "val_ce_original": 0.7973429101705551,
                        "val_ce_sample_weighted": 0.8044603052838095
                      },
                      "81-90": {
                        "gradient_l2": 18.057693672180175,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7379076086956522,
                        "train_loss": 2.7896682141156033,
                        "val_acc": 0.7493534482758621,
                        "val_ce_original": 0.6907539892196656,
                        "val_ce_sample_weighted": 0.6993754623265103
                      },
                      "91-100": {
                        "gradient_l2": 17.31388454437256,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7438586956521738,
                        "train_loss": 2.73952176550339,
                        "val_acc": 0.7491379310344828,
                        "val_ce_original": 0.6971865020195642,
                        "val_ce_sample_weighted": 0.7061805122885211
                      }
                    },
                    "selected": {
                      "gradient_l2": 22.193506240844727,
                      "learning_rate": 0.001,
                      "train_acc": 0.7440217391304348,
                      "train_loss": 2.8070356311469244,
                      "val_acc": 0.771551724137931,
                      "val_ce_original": 0.6726907372474671,
                      "val_ce_sample_weighted": 0.6815300059729609
                    },
                    "selected_epoch": 88,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed16-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.439523029327393,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5269836956521738,
                        "train_loss": 4.394938806418715,
                        "val_acc": 0.5585129310344826,
                        "val_ce_original": 1.066845245361328,
                        "val_ce_sample_weighted": 1.070602918904403
                      },
                      "11-20": {
                        "gradient_l2": 17.65763921737671,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6476902173913043,
                        "train_loss": 3.5656519158133144,
                        "val_acc": 0.6617456896551724,
                        "val_ce_original": 0.8800951423247655,
                        "val_ce_sample_weighted": 0.885967054654812
                      },
                      "21-30": {
                        "gradient_l2": 20.911183738708495,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6783967391304347,
                        "train_loss": 3.3087623300223514,
                        "val_acc": 0.6877155172413794,
                        "val_ce_original": 0.8251107118527095,
                        "val_ce_sample_weighted": 0.8320593751710037
                      },
                      "81-90": {
                        "gradient_l2": 17.456843757629393,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7405978260869566,
                        "train_loss": 2.754277324059914,
                        "val_acc": 0.7339439655172413,
                        "val_ce_original": 0.728917248249054,
                        "val_ce_sample_weighted": 0.7373602728391515
                      },
                      "91-100": {
                        "gradient_l2": 17.057093620300293,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7489673913043478,
                        "train_loss": 2.692923767813321,
                        "val_acc": 0.7313577586206897,
                        "val_ce_original": 0.7324952840805053,
                        "val_ce_sample_weighted": 0.7408653875877117
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.961076736450195,
                      "learning_rate": 0.001,
                      "train_acc": 0.7527173913043478,
                      "train_loss": 2.677893940744729,
                      "val_acc": 0.7456896551724138,
                      "val_ce_original": 0.7191429515679677,
                      "val_ce_sample_weighted": 0.7295505568898958
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed16-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 18.728259086608887,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5401902173913042,
                        "train_loss": 4.325300063346995,
                        "val_acc": 0.5952586206896552,
                        "val_ce_original": 1.019291749000549,
                        "val_ce_sample_weighted": 1.0244825609799086
                      },
                      "11-20": {
                        "gradient_l2": 20.42655544281006,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6554347826086957,
                        "train_loss": 3.490369173165025,
                        "val_acc": 0.6984913793103448,
                        "val_ce_original": 0.8194792111714682,
                        "val_ce_sample_weighted": 0.8256357201214494
                      },
                      "21-30": {
                        "gradient_l2": 21.06712703704834,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6885054347826087,
                        "train_loss": 3.197809016293493,
                        "val_acc": 0.7278017241379311,
                        "val_ce_original": 0.7514290132125219,
                        "val_ce_sample_weighted": 0.7590102921272146
                      },
                      "81-90": {
                        "gradient_l2": 19.470051860809328,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7539673913043478,
                        "train_loss": 2.6371641487910833,
                        "val_acc": 0.7679956896551725,
                        "val_ce_original": 0.6262085150678952,
                        "val_ce_sample_weighted": 0.6364255081990671
                      },
                      "91-100": {
                        "gradient_l2": 20.642714309692384,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7567119565217392,
                        "train_loss": 2.6016551443215077,
                        "val_acc": 0.7732758620689655,
                        "val_ce_original": 0.6289655416210492,
                        "val_ce_sample_weighted": 0.6385765435366795
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.695322036743164,
                      "learning_rate": 0.001,
                      "train_acc": 0.7614130434782609,
                      "train_loss": 2.658636378830877,
                      "val_acc": 0.7887931034482759,
                      "val_ce_original": 0.6460091253121694,
                      "val_ce_sample_weighted": 0.6570671354902202
                    },
                    "selected_epoch": 81,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed16-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.534310817718506,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5302445652173914,
                        "train_loss": 4.404088869999194,
                        "val_acc": 0.5606681034482759,
                        "val_ce_original": 1.0604721156756083,
                        "val_ce_sample_weighted": 1.0652141474444292
                      },
                      "11-20": {
                        "gradient_l2": 16.521937561035156,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6412228260869565,
                        "train_loss": 3.6478482830113377,
                        "val_acc": 0.6502155172413794,
                        "val_ce_original": 0.8927637586990992,
                        "val_ce_sample_weighted": 0.8984871058628479
                      },
                      "21-30": {
                        "gradient_l2": 19.079080390930176,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6669565217391304,
                        "train_loss": 3.423521729995464,
                        "val_acc": 0.6804956896551724,
                        "val_ce_original": 0.839104815920194,
                        "val_ce_sample_weighted": 0.8460804857056716
                      },
                      "81-90": {
                        "gradient_l2": 18.49588289260864,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7249184782608695,
                        "train_loss": 2.905024542068613,
                        "val_acc": 0.730926724137931,
                        "val_ce_original": 0.7261486343542735,
                        "val_ce_sample_weighted": 0.7355727777398865
                      },
                      "91-100": {
                        "gradient_l2": 17.161936664581297,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7262771739130436,
                        "train_loss": 2.854585242476957,
                        "val_acc": 0.73125,
                        "val_ce_original": 0.7184376102685929,
                        "val_ce_sample_weighted": 0.7284227387658481
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.772951126098633,
                      "learning_rate": 0.001,
                      "train_acc": 0.721195652173913,
                      "train_loss": 2.9089150469878624,
                      "val_acc": 0.7478448275862069,
                      "val_ce_original": 0.7247853338718414,
                      "val_ce_sample_weighted": 0.7345991884839946
                    },
                    "selected_epoch": 82,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed16-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.844312477111817,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5155706521739131,
                        "train_loss": 4.4949768925535265,
                        "val_acc": 0.5448275862068964,
                        "val_ce_original": 1.0904213507970173,
                        "val_ce_sample_weighted": 1.0941308983441058
                      },
                      "11-20": {
                        "gradient_l2": 18.538222980499267,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6258152173913044,
                        "train_loss": 3.7644178624810842,
                        "val_acc": 0.63125,
                        "val_ce_original": 0.9309024500846862,
                        "val_ce_sample_weighted": 0.9335869135527777
                      },
                      "21-30": {
                        "gradient_l2": 18.614089012145996,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6574728260869567,
                        "train_loss": 3.5182639882482336,
                        "val_acc": 0.6688577586206896,
                        "val_ce_original": 0.8726014403502147,
                        "val_ce_sample_weighted": 0.8755773098304355
                      },
                      "81-90": {
                        "gradient_l2": 18.95852451324463,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7245108695652174,
                        "train_loss": 2.9209347918115816,
                        "val_acc": 0.7224137931034482,
                        "val_ce_original": 0.7374279441436131,
                        "val_ce_sample_weighted": 0.7447661502607937
                      },
                      "91-100": {
                        "gradient_l2": 18.15209255218506,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7267119565217393,
                        "train_loss": 2.8897233029891707,
                        "val_acc": 0.7257543103448276,
                        "val_ce_original": 0.7352691461642584,
                        "val_ce_sample_weighted": 0.743059077242325
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.353424072265625,
                      "learning_rate": 0.001,
                      "train_acc": 0.7326086956521739,
                      "train_loss": 2.835566656342868,
                      "val_acc": 0.7349137931034483,
                      "val_ce_original": 0.7241782029469808,
                      "val_ce_sample_weighted": 0.7329090813110615
                    },
                    "selected_epoch": 99,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed16-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.072977447509764,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5320380434782609,
                        "train_loss": 4.393255957241716,
                        "val_acc": 0.5711206896551724,
                        "val_ce_original": 1.0654871261119845,
                        "val_ce_sample_weighted": 1.0687160374789402
                      },
                      "11-20": {
                        "gradient_l2": 17.188204956054687,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6388586956521739,
                        "train_loss": 3.6268140825732003,
                        "val_acc": 0.6492456896551724,
                        "val_ce_original": 0.9103435369332631,
                        "val_ce_sample_weighted": 0.9113613027950812
                      },
                      "21-30": {
                        "gradient_l2": 18.73591527938843,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6680978260869566,
                        "train_loss": 3.41342124445685,
                        "val_acc": 0.6764008620689654,
                        "val_ce_original": 0.8704368166128793,
                        "val_ce_sample_weighted": 0.871408728689983
                      },
                      "81-90": {
                        "gradient_l2": 17.967521572113036,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7238586956521739,
                        "train_loss": 2.8830222327133703,
                        "val_acc": 0.7201508620689655,
                        "val_ce_original": 0.7724498114983241,
                        "val_ce_sample_weighted": 0.7722247690990054
                      },
                      "91-100": {
                        "gradient_l2": 17.623502731323242,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7289402173913043,
                        "train_loss": 2.837403773439341,
                        "val_acc": 0.7255387931034483,
                        "val_ce_original": 0.780380843480428,
                        "val_ce_sample_weighted": 0.7798681698996445
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.20787811279297,
                      "learning_rate": 0.001,
                      "train_acc": 0.7269021739130435,
                      "train_loss": 2.833569621217662,
                      "val_acc": 0.7446120689655172,
                      "val_ce_original": 0.7557889898618062,
                      "val_ce_sample_weighted": 0.7563738822937012
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed17-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 19.852263259887696,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5206793478260869,
                        "train_loss": 4.46534548175746,
                        "val_acc": 0.5620689655172414,
                        "val_ce_original": 1.0649187417825061,
                        "val_ce_sample_weighted": 1.0703390994976307
                      },
                      "11-20": {
                        "gradient_l2": 22.97646369934082,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6268750000000001,
                        "train_loss": 3.725971753021766,
                        "val_acc": 0.6653017241379311,
                        "val_ce_original": 0.8750301100810368,
                        "val_ce_sample_weighted": 0.88842268822522
                      },
                      "21-30": {
                        "gradient_l2": 19.22991809844971,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6632336956521739,
                        "train_loss": 3.4550569045132606,
                        "val_acc": 0.6974137931034483,
                        "val_ce_original": 0.8121486375729242,
                        "val_ce_sample_weighted": 0.8291813904869144
                      },
                      "81-90": {
                        "gradient_l2": 19.909784889221193,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7257065217391305,
                        "train_loss": 2.8645269533683515,
                        "val_acc": 0.7433189655172414,
                        "val_ce_original": 0.7223034733037154,
                        "val_ce_sample_weighted": 0.7432598592649247
                      },
                      "91-100": {
                        "gradient_l2": 19.43204870223999,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7301630434782609,
                        "train_loss": 2.816052571658431,
                        "val_acc": 0.7517241379310345,
                        "val_ce_original": 0.708754910826683,
                        "val_ce_sample_weighted": 0.7298007272440812
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.96275520324707,
                      "learning_rate": 0.001,
                      "train_acc": 0.7285326086956522,
                      "train_loss": 2.80004006007622,
                      "val_acc": 0.7629310344827587,
                      "val_ce_original": 0.7046982482075691,
                      "val_ce_sample_weighted": 0.7252187428289446
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed17-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.914397048950196,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5389673913043478,
                        "train_loss": 4.355356050770857,
                        "val_acc": 0.5700431034482759,
                        "val_ce_original": 1.043512275616328,
                        "val_ce_sample_weighted": 1.0479628540318588
                      },
                      "11-20": {
                        "gradient_l2": 23.43267822265625,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6538315217391305,
                        "train_loss": 3.5298526620042727,
                        "val_acc": 0.6759698275862069,
                        "val_ce_original": 0.8500985423723856,
                        "val_ce_sample_weighted": 0.861370176899022
                      },
                      "21-30": {
                        "gradient_l2": 19.750811195373537,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6920108695652174,
                        "train_loss": 3.222370549317064,
                        "val_acc": 0.7099137931034483,
                        "val_ce_original": 0.7824515239397685,
                        "val_ce_sample_weighted": 0.7975731844532079
                      },
                      "81-90": {
                        "gradient_l2": 19.911946105957032,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7544836956521739,
                        "train_loss": 2.6591606429938612,
                        "val_acc": 0.7592672413793105,
                        "val_ce_original": 0.692595603466034,
                        "val_ce_sample_weighted": 0.7114408457073672
                      },
                      "91-100": {
                        "gradient_l2": 19.106296825408936,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7570380434782609,
                        "train_loss": 2.6021323551391733,
                        "val_acc": 0.7609913793103449,
                        "val_ce_original": 0.6867187028129895,
                        "val_ce_sample_weighted": 0.7061231358811774
                      }
                    },
                    "selected": {
                      "gradient_l2": 21.50940704345703,
                      "learning_rate": 0.001,
                      "train_acc": 0.7665760869565217,
                      "train_loss": 2.5829220804674873,
                      "val_acc": 0.7790948275862069,
                      "val_ce_original": 0.6694358532627424,
                      "val_ce_sample_weighted": 0.6891470348526691
                    },
                    "selected_epoch": 100,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed17-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 19.70040969848633,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5116304347826087,
                        "train_loss": 4.510700142794642,
                        "val_acc": 0.5487068965517242,
                        "val_ce_original": 1.077175041039785,
                        "val_ce_sample_weighted": 1.0836694666023912
                      },
                      "11-20": {
                        "gradient_l2": 21.011833286285402,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6224184782608695,
                        "train_loss": 3.7312875739459335,
                        "val_acc": 0.6582974137931035,
                        "val_ce_original": 0.8939539885520935,
                        "val_ce_sample_weighted": 0.9095761422453256
                      },
                      "21-30": {
                        "gradient_l2": 19.6442081451416,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6548097826086956,
                        "train_loss": 3.478079097024325,
                        "val_acc": 0.6850215517241379,
                        "val_ce_original": 0.8405468131105106,
                        "val_ce_sample_weighted": 0.8602273653807311
                      },
                      "81-90": {
                        "gradient_l2": 19.957649421691894,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7181521739130435,
                        "train_loss": 2.931343213854165,
                        "val_acc": 0.718103448275862,
                        "val_ce_original": 0.7585287201901276,
                        "val_ce_sample_weighted": 0.7804205862869477
                      },
                      "91-100": {
                        "gradient_l2": 18.47830228805542,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7227989130434782,
                        "train_loss": 2.883903606390131,
                        "val_acc": 0.7174568965517242,
                        "val_ce_original": 0.7588239769637585,
                        "val_ce_sample_weighted": 0.7814505886671872
                      }
                    },
                    "selected": {
                      "gradient_l2": 21.1890869140625,
                      "learning_rate": 0.001,
                      "train_acc": 0.7192934782608695,
                      "train_loss": 2.923513889312744,
                      "val_acc": 0.7349137931034483,
                      "val_ce_original": 0.7441589156786601,
                      "val_ce_sample_weighted": 0.7661363533858595
                    },
                    "selected_epoch": 87,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed17-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 18.174857330322265,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5381521739130435,
                        "train_loss": 4.344639626042596,
                        "val_acc": 0.5882543103448276,
                        "val_ce_original": 1.0332023402055106,
                        "val_ce_sample_weighted": 1.0401577739880004
                      },
                      "11-20": {
                        "gradient_l2": 22.009803771972656,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.655679347826087,
                        "train_loss": 3.5067038359313174,
                        "val_acc": 0.6825431034482758,
                        "val_ce_original": 0.8460210601488749,
                        "val_ce_sample_weighted": 0.8611604300038568
                      },
                      "21-30": {
                        "gradient_l2": 20.46220006942749,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6857880434782608,
                        "train_loss": 3.260110933205177,
                        "val_acc": 0.7091594827586207,
                        "val_ce_original": 0.792739236354828,
                        "val_ce_sample_weighted": 0.8101760134614746
                      },
                      "81-90": {
                        "gradient_l2": 19.28372106552124,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7396195652173913,
                        "train_loss": 2.755911554550303,
                        "val_acc": 0.7488146551724137,
                        "val_ce_original": 0.7161522406339647,
                        "val_ce_sample_weighted": 0.7367619265770091
                      },
                      "91-100": {
                        "gradient_l2": 19.324812793731688,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7463315217391304,
                        "train_loss": 2.708844138219439,
                        "val_acc": 0.7529094827586207,
                        "val_ce_original": 0.7145142653087776,
                        "val_ce_sample_weighted": 0.7356111139315983
                      }
                    },
                    "selected": {
                      "gradient_l2": 22.35865020751953,
                      "learning_rate": 0.001,
                      "train_acc": 0.7502717391304348,
                      "train_loss": 2.703134088680662,
                      "val_acc": 0.7618534482758621,
                      "val_ce_original": 0.7143481080730756,
                      "val_ce_sample_weighted": 0.7354754592324125
                    },
                    "selected_epoch": 100,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed17-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.884730052947997,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5266032608695652,
                        "train_loss": 4.400221576361821,
                        "val_acc": 0.5672413793103448,
                        "val_ce_original": 1.0530081280072527,
                        "val_ce_sample_weighted": 1.0601533156016778
                      },
                      "11-20": {
                        "gradient_l2": 22.86800899505615,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.648179347826087,
                        "train_loss": 3.5852898034556153,
                        "val_acc": 0.6710129310344828,
                        "val_ce_original": 0.8650328399737678,
                        "val_ce_sample_weighted": 0.8792805594616923
                      },
                      "21-30": {
                        "gradient_l2": 19.41941089630127,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6777717391304348,
                        "train_loss": 3.31990786297568,
                        "val_acc": 0.696875,
                        "val_ce_original": 0.8091207017501196,
                        "val_ce_sample_weighted": 0.8265385555809942
                      },
                      "81-90": {
                        "gradient_l2": 18.820955276489258,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7409510869565217,
                        "train_loss": 2.7272971597211115,
                        "val_acc": 0.750323275862069,
                        "val_ce_original": 0.7131271018087864,
                        "val_ce_sample_weighted": 0.7335318343135817
                      },
                      "91-100": {
                        "gradient_l2": 17.989726257324218,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7474184782608695,
                        "train_loss": 2.6752889174839547,
                        "val_acc": 0.7436422413793105,
                        "val_ce_original": 0.7176247344911099,
                        "val_ce_sample_weighted": 0.7383645490582647
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.08213233947754,
                      "learning_rate": 0.001,
                      "train_acc": 0.74375,
                      "train_loss": 2.699805015120013,
                      "val_acc": 0.7672413793103449,
                      "val_ce_original": 0.7001054128011067,
                      "val_ce_sample_weighted": 0.720386973742781
                    },
                    "selected_epoch": 89,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed17-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.300816154479982,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5321195652173912,
                        "train_loss": 4.3423958741385364,
                        "val_acc": 0.5882543103448276,
                        "val_ce_original": 1.0219218548138937,
                        "val_ce_sample_weighted": 1.0293015334112892
                      },
                      "11-20": {
                        "gradient_l2": 20.69794282913208,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6579619565217392,
                        "train_loss": 3.4754027576282107,
                        "val_acc": 0.6864224137931034,
                        "val_ce_original": 0.8079156613349914,
                        "val_ce_sample_weighted": 0.8223938513418723
                      },
                      "21-30": {
                        "gradient_l2": 19.38062744140625,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6876902173913043,
                        "train_loss": 3.1792065887615597,
                        "val_acc": 0.7133620689655172,
                        "val_ce_original": 0.741861986219883,
                        "val_ce_sample_weighted": 0.7592611280494723
                      },
                      "81-90": {
                        "gradient_l2": 19.880171966552734,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7526086956521739,
                        "train_loss": 2.6136104929036112,
                        "val_acc": 0.7565732758620689,
                        "val_ce_original": 0.6465666259825229,
                        "val_ce_sample_weighted": 0.6650298191298698
                      },
                      "91-100": {
                        "gradient_l2": 19.573799037933348,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.758179347826087,
                        "train_loss": 2.5600985999765067,
                        "val_acc": 0.7588362068965517,
                        "val_ce_original": 0.6428360036015509,
                        "val_ce_sample_weighted": 0.6615696822260988
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.759828567504883,
                      "learning_rate": 0.001,
                      "train_acc": 0.7535326086956522,
                      "train_loss": 2.6025731316928207,
                      "val_acc": 0.7704741379310345,
                      "val_ce_original": 0.6310020501414935,
                      "val_ce_sample_weighted": 0.648958485445072
                    },
                    "selected_epoch": 89,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed17-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.862945556640625,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5189402173913044,
                        "train_loss": 4.439436865675039,
                        "val_acc": 0.5607758620689655,
                        "val_ce_original": 1.062369171778361,
                        "val_ce_sample_weighted": 1.0707117000530506
                      },
                      "11-20": {
                        "gradient_l2": 21.308587169647218,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6360869565217392,
                        "train_loss": 3.6573174086110343,
                        "val_acc": 0.6559267241379311,
                        "val_ce_original": 0.8856681005160014,
                        "val_ce_sample_weighted": 0.9022111356258392
                      },
                      "21-30": {
                        "gradient_l2": 18.65443935394287,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6659510869565218,
                        "train_loss": 3.3918491614275963,
                        "val_acc": 0.690301724137931,
                        "val_ce_original": 0.8278253575166067,
                        "val_ce_sample_weighted": 0.8474908620119095
                      },
                      "81-90": {
                        "gradient_l2": 16.984713649749757,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7275815217391305,
                        "train_loss": 2.865328000331747,
                        "val_acc": 0.727478448275862,
                        "val_ce_original": 0.75561358888944,
                        "val_ce_sample_weighted": 0.7780519182312078
                      },
                      "91-100": {
                        "gradient_l2": 18.568277645111085,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7304076086956521,
                        "train_loss": 2.811784674997987,
                        "val_acc": 0.7219827586206897,
                        "val_ce_original": 0.7537293468912443,
                        "val_ce_sample_weighted": 0.7765327872387294
                      }
                    },
                    "selected": {
                      "gradient_l2": 21.4732608795166,
                      "learning_rate": 0.001,
                      "train_acc": 0.7114130434782608,
                      "train_loss": 2.942721568304917,
                      "val_acc": 0.7424568965517241,
                      "val_ce_original": 0.7606519892811775,
                      "val_ce_sample_weighted": 0.7833397046759211
                    },
                    "selected_epoch": 69,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed17-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.74159183502197,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5091304347826087,
                        "train_loss": 4.53068645452631,
                        "val_acc": 0.5493534482758621,
                        "val_ce_original": 1.0860952989260357,
                        "val_ce_sample_weighted": 1.0911273902860181
                      },
                      "11-20": {
                        "gradient_l2": 20.793608093261717,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6261141304347826,
                        "train_loss": 3.771097752554664,
                        "val_acc": 0.652801724137931,
                        "val_ce_original": 0.9122578078508378,
                        "val_ce_sample_weighted": 0.9252574407848819
                      },
                      "21-30": {
                        "gradient_l2": 19.37289743423462,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6559782608695652,
                        "train_loss": 3.5038849744303477,
                        "val_acc": 0.6772629310344829,
                        "val_ce_original": 0.8561406262715657,
                        "val_ce_sample_weighted": 0.872728607366825
                      },
                      "81-90": {
                        "gradient_l2": 17.84665975570679,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7231521739130434,
                        "train_loss": 2.9459996005584457,
                        "val_acc": 0.7297413793103449,
                        "val_ce_original": 0.7643099275231362,
                        "val_ce_sample_weighted": 0.7839847155172249
                      },
                      "91-100": {
                        "gradient_l2": 19.109624004364015,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7250271739130436,
                        "train_loss": 2.8893310966162846,
                        "val_acc": 0.7308189655172415,
                        "val_ce_original": 0.756228362818559,
                        "val_ce_sample_weighted": 0.7765054062008858
                      }
                    },
                    "selected": {
                      "gradient_l2": 23.60517692565918,
                      "learning_rate": 0.001,
                      "train_acc": 0.7138586956521739,
                      "train_loss": 3.005511000238616,
                      "val_acc": 0.7467672413793104,
                      "val_ce_original": 0.7581268578767777,
                      "val_ce_sample_weighted": 0.7777811735868454
                    },
                    "selected_epoch": 77,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed17-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 18.593663692474365,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5203260869565217,
                        "train_loss": 4.461538290977478,
                        "val_acc": 0.5547413793103447,
                        "val_ce_original": 1.07636008699735,
                        "val_ce_sample_weighted": 1.0772276352191796
                      },
                      "11-20": {
                        "gradient_l2": 22.306575298309326,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.623233695652174,
                        "train_loss": 3.7364027241180677,
                        "val_acc": 0.6466594827586207,
                        "val_ce_original": 0.9002610103289286,
                        "val_ce_sample_weighted": 0.9077708751990876
                      },
                      "21-30": {
                        "gradient_l2": 20.962994480133055,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6571195652173912,
                        "train_loss": 3.47998798386804,
                        "val_acc": 0.6695043103448276,
                        "val_ce_original": 0.8477561302979787,
                        "val_ce_sample_weighted": 0.856884606131192
                      },
                      "81-90": {
                        "gradient_l2": 18.990368556976318,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7246739130434783,
                        "train_loss": 2.8957304646228916,
                        "val_acc": 0.7243534482758621,
                        "val_ce_original": 0.7635581781466803,
                        "val_ce_sample_weighted": 0.7756948655021602
                      },
                      "91-100": {
                        "gradient_l2": 17.894429683685303,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7285869565217391,
                        "train_loss": 2.8430876674323247,
                        "val_acc": 0.7261853448275861,
                        "val_ce_original": 0.7540364660819371,
                        "val_ce_sample_weighted": 0.7660100171278262
                      }
                    },
                    "selected": {
                      "gradient_l2": 14.11712646484375,
                      "learning_rate": 0.001,
                      "train_acc": 0.7369565217391304,
                      "train_loss": 2.8330743682795556,
                      "val_acc": 0.7424568965517241,
                      "val_ce_original": 0.7315075437227885,
                      "val_ce_sample_weighted": 0.744702672136241
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed16-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 29.981524848937987,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5561956521739131,
                        "train_loss": 4.1772053940542815,
                        "val_acc": 0.5952586206896552,
                        "val_ce_original": 0.9874861188729602,
                        "val_ce_sample_weighted": 0.9932231613274277
                      },
                      "11-20": {
                        "gradient_l2": 28.667960739135744,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6739402173913043,
                        "train_loss": 3.3138143054370217,
                        "val_acc": 0.684698275862069,
                        "val_ce_original": 0.8099914125601451,
                        "val_ce_sample_weighted": 0.8157699624012256
                      },
                      "21-30": {
                        "gradient_l2": 31.10246524810791,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.70875,
                        "train_loss": 3.0007549388655304,
                        "val_acc": 0.7145474137931035,
                        "val_ce_original": 0.7365106429656347,
                        "val_ce_sample_weighted": 0.743347226134662
                      },
                      "81-90": {
                        "gradient_l2": 25.27905864715576,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7726902173913043,
                        "train_loss": 2.3666606140547786,
                        "val_acc": 0.7699353448275863,
                        "val_ce_original": 0.6300952810049056,
                        "val_ce_sample_weighted": 0.6399992791743114
                      },
                      "91-100": {
                        "gradient_l2": 29.637674140930176,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7805163043478262,
                        "train_loss": 2.3017338103261484,
                        "val_acc": 0.7705818965517242,
                        "val_ce_original": 0.6208045057455698,
                        "val_ce_sample_weighted": 0.6321184136744205
                      }
                    },
                    "selected": {
                      "gradient_l2": 23.698699951171875,
                      "learning_rate": 0.001,
                      "train_acc": 0.7739130434782608,
                      "train_loss": 2.423638035511148,
                      "val_acc": 0.7887931034482759,
                      "val_ce_original": 0.6373274763425191,
                      "val_ce_sample_weighted": 0.6475499611476372
                    },
                    "selected_epoch": 82,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed16-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 27.08421173095703,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5801630434782609,
                        "train_loss": 4.033634171403687,
                        "val_acc": 0.6272629310344828,
                        "val_ce_original": 0.9480398205916087,
                        "val_ce_sample_weighted": 0.9515365847225847
                      },
                      "11-20": {
                        "gradient_l2": 27.668392181396484,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6973097826086957,
                        "train_loss": 3.104654723200305,
                        "val_acc": 0.7217672413793104,
                        "val_ce_original": 0.7487967431545257,
                        "val_ce_sample_weighted": 0.751798429571349
                      },
                      "21-30": {
                        "gradient_l2": 33.138990020751955,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7306521739130435,
                        "train_loss": 2.821507306345578,
                        "val_acc": 0.7452586206896552,
                        "val_ce_original": 0.6935516764720281,
                        "val_ce_sample_weighted": 0.6941960190904551
                      },
                      "81-90": {
                        "gradient_l2": 24.872266960144042,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7900271739130436,
                        "train_loss": 2.22343673849928,
                        "val_acc": 0.7830818965517241,
                        "val_ce_original": 0.5952946203947066,
                        "val_ce_sample_weighted": 0.5989261029095485
                      },
                      "91-100": {
                        "gradient_l2": 25.095023345947265,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7984239130434783,
                        "train_loss": 2.1717548843087817,
                        "val_acc": 0.7859913793103448,
                        "val_ce_original": 0.5849275213479995,
                        "val_ce_sample_weighted": 0.5892422231106924
                      }
                    },
                    "selected": {
                      "gradient_l2": 22.210830688476562,
                      "learning_rate": 0.001,
                      "train_acc": 0.7918478260869565,
                      "train_loss": 2.1551800226343087,
                      "val_acc": 0.8038793103448276,
                      "val_ce_original": 0.5664515097935995,
                      "val_ce_sample_weighted": 0.5683351611268932
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed16-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 25.61575050354004,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5441032608695652,
                        "train_loss": 4.279161467634398,
                        "val_acc": 0.5869612068965517,
                        "val_ce_original": 1.0116102596124013,
                        "val_ce_sample_weighted": 1.0175431286466534
                      },
                      "11-20": {
                        "gradient_l2": 26.121224021911623,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6707608695652174,
                        "train_loss": 3.32167770081553,
                        "val_acc": 0.6876077586206897,
                        "val_ce_original": 0.8122770750522612,
                        "val_ce_sample_weighted": 0.8176487059428774
                      },
                      "21-30": {
                        "gradient_l2": 35.256408882141116,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7028804347826088,
                        "train_loss": 3.04083289236858,
                        "val_acc": 0.705603448275862,
                        "val_ce_original": 0.7578105133771895,
                        "val_ce_sample_weighted": 0.7626222585809642
                      },
                      "81-90": {
                        "gradient_l2": 27.343074607849122,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7640760869565216,
                        "train_loss": 2.4729106329638384,
                        "val_acc": 0.7454741379310343,
                        "val_ce_original": 0.6730024460951487,
                        "val_ce_sample_weighted": 0.6850781460260522
                      },
                      "91-100": {
                        "gradient_l2": 26.301551818847656,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7678532608695652,
                        "train_loss": 2.419381220998435,
                        "val_acc": 0.7478448275862069,
                        "val_ce_original": 0.6709625574946403,
                        "val_ce_sample_weighted": 0.682065427611614
                      }
                    },
                    "selected": {
                      "gradient_l2": 31.907644271850586,
                      "learning_rate": 0.001,
                      "train_acc": 0.7682065217391304,
                      "train_loss": 2.4302891739483536,
                      "val_acc": 0.7586206896551724,
                      "val_ce_original": 0.6499752223491668,
                      "val_ce_sample_weighted": 0.6608668319110212
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed16-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 27.55483913421631,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5639130434782609,
                        "train_loss": 4.1412990191887165,
                        "val_acc": 0.6047413793103449,
                        "val_ce_original": 0.9697018869717917,
                        "val_ce_sample_weighted": 0.9748418142055645
                      },
                      "11-20": {
                        "gradient_l2": 27.84627456665039,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.690625,
                        "train_loss": 3.1719034182614294,
                        "val_acc": 0.7054956896551724,
                        "val_ce_original": 0.7625384918848673,
                        "val_ce_sample_weighted": 0.7658092854351833
                      },
                      "21-30": {
                        "gradient_l2": 31.934398651123047,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7245380434782609,
                        "train_loss": 2.879279446190801,
                        "val_acc": 0.7266163793103448,
                        "val_ce_original": 0.7135020111004512,
                        "val_ce_sample_weighted": 0.7147834309216202
                      },
                      "81-90": {
                        "gradient_l2": 24.565005493164062,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7809782608695651,
                        "train_loss": 2.3170117513886814,
                        "val_acc": 0.7646551724137931,
                        "val_ce_original": 0.6189765087763469,
                        "val_ce_sample_weighted": 0.627609493711899
                      },
                      "91-100": {
                        "gradient_l2": 25.422466850280763,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7832608695652173,
                        "train_loss": 2.279246535177888,
                        "val_acc": 0.7672413793103448,
                        "val_ce_original": 0.6065820115804673,
                        "val_ce_sample_weighted": 0.6164486988865095
                      }
                    },
                    "selected": {
                      "gradient_l2": 21.530550003051758,
                      "learning_rate": 0.001,
                      "train_acc": 0.7883152173913044,
                      "train_loss": 2.2353330172341446,
                      "val_acc": 0.7769396551724138,
                      "val_ce_original": 0.6041128913561503,
                      "val_ce_sample_weighted": 0.6141412412298137
                    },
                    "selected_epoch": 96,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed16-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 25.746199989318846,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5627717391304348,
                        "train_loss": 4.122123118104605,
                        "val_acc": 0.5936422413793103,
                        "val_ce_original": 0.9820439406236015,
                        "val_ce_sample_weighted": 0.9877082019016662
                      },
                      "11-20": {
                        "gradient_l2": 28.7292121887207,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6877445652173912,
                        "train_loss": 3.163099309493755,
                        "val_acc": 0.6949353448275863,
                        "val_ce_original": 0.781054667631785,
                        "val_ce_sample_weighted": 0.7849608986542143
                      },
                      "21-30": {
                        "gradient_l2": 32.43010635375977,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7210326086956522,
                        "train_loss": 2.8682577977920403,
                        "val_acc": 0.7148706896551724,
                        "val_ce_original": 0.7408816442886988,
                        "val_ce_sample_weighted": 0.7423563663301798
                      },
                      "81-90": {
                        "gradient_l2": 24.47879238128662,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7811684782608695,
                        "train_loss": 2.280307824241704,
                        "val_acc": 0.757219827586207,
                        "val_ce_original": 0.636706345876058,
                        "val_ce_sample_weighted": 0.6422434019631353
                      },
                      "91-100": {
                        "gradient_l2": 23.761539459228516,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7898641304347827,
                        "train_loss": 2.205595695972442,
                        "val_acc": 0.7594827586206896,
                        "val_ce_original": 0.6323163533210754,
                        "val_ce_sample_weighted": 0.6398834558396505
                      }
                    },
                    "selected": {
                      "gradient_l2": 21.648366928100586,
                      "learning_rate": 0.001,
                      "train_acc": 0.7883152173913044,
                      "train_loss": 2.1791015308478783,
                      "val_acc": 0.7683189655172413,
                      "val_ce_original": 0.6254522562026977,
                      "val_ce_sample_weighted": 0.6317185913694316
                    },
                    "selected_epoch": 100,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed16-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 26.667880058288574,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5667119565217391,
                        "train_loss": 4.0984780685655,
                        "val_acc": 0.6146551724137931,
                        "val_ce_original": 0.9575501441955566,
                        "val_ce_sample_weighted": 0.963890978180129
                      },
                      "11-20": {
                        "gradient_l2": 31.210997581481934,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6940489130434783,
                        "train_loss": 3.125346718985459,
                        "val_acc": 0.7200431034482758,
                        "val_ce_original": 0.7384945698579152,
                        "val_ce_sample_weighted": 0.7453924588088332
                      },
                      "21-30": {
                        "gradient_l2": 32.60390071868896,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7273369565217391,
                        "train_loss": 2.8237348470194585,
                        "val_acc": 0.7437499999999999,
                        "val_ce_original": 0.677435576915741,
                        "val_ce_sample_weighted": 0.682435566495205
                      },
                      "81-90": {
                        "gradient_l2": 23.628897666931152,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7961684782608696,
                        "train_loss": 2.1906559450873013,
                        "val_acc": 0.7952586206896551,
                        "val_ce_original": 0.559216381708781,
                        "val_ce_sample_weighted": 0.5649021080855665
                      },
                      "91-100": {
                        "gradient_l2": 21.04981927871704,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7981521739130436,
                        "train_loss": 2.1299258145792734,
                        "val_acc": 0.7932112068965518,
                        "val_ce_original": 0.5567293862501781,
                        "val_ce_sample_weighted": 0.5647311033873722
                      }
                    },
                    "selected": {
                      "gradient_l2": 26.401371002197266,
                      "learning_rate": 0.001,
                      "train_acc": 0.8076086956521739,
                      "train_loss": 2.1276483926279792,
                      "val_acc": 0.8038793103448276,
                      "val_ce_original": 0.536340578397115,
                      "val_ce_sample_weighted": 0.5461819696015325
                    },
                    "selected_epoch": 99,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed16-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 26.740290069580077,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5544021739130435,
                        "train_loss": 4.182505899462206,
                        "val_acc": 0.5852370689655173,
                        "val_ce_original": 1.0010285532474517,
                        "val_ce_sample_weighted": 1.0080597571257885
                      },
                      "11-20": {
                        "gradient_l2": 27.086586952209473,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6797554347826088,
                        "train_loss": 3.2484355453787175,
                        "val_acc": 0.690301724137931,
                        "val_ce_original": 0.8003942797581354,
                        "val_ce_sample_weighted": 0.8062920521045553
                      },
                      "21-30": {
                        "gradient_l2": 29.58905162811279,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7083152173913042,
                        "train_loss": 2.9856544406249608,
                        "val_acc": 0.7137931034482758,
                        "val_ce_original": 0.7532641543944678,
                        "val_ce_sample_weighted": 0.7569151674879008
                      },
                      "81-90": {
                        "gradient_l2": 25.48918228149414,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7722282608695652,
                        "train_loss": 2.401943769126103,
                        "val_acc": 0.7543103448275862,
                        "val_ce_original": 0.6542704067627589,
                        "val_ce_sample_weighted": 0.6618976771831513
                      },
                      "91-100": {
                        "gradient_l2": 24.531542778015137,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7752989130434782,
                        "train_loss": 2.349816163243919,
                        "val_acc": 0.749676724137931,
                        "val_ce_original": 0.6535044870773951,
                        "val_ce_sample_weighted": 0.663424644285235
                      }
                    },
                    "selected": {
                      "gradient_l2": 21.981603622436523,
                      "learning_rate": 0.001,
                      "train_acc": 0.7421195652173913,
                      "train_loss": 2.666536466828708,
                      "val_acc": 0.7618534482758621,
                      "val_ce_original": 0.6630111118157704,
                      "val_ce_sample_weighted": 0.670961864035705
                    },
                    "selected_epoch": 53,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed16-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 30.12449207305908,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5562771739130434,
                        "train_loss": 4.188661772218244,
                        "val_acc": 0.6046336206896552,
                        "val_ce_original": 0.9839741563796996,
                        "val_ce_sample_weighted": 0.9881323031310378
                      },
                      "11-20": {
                        "gradient_l2": 28.689234924316406,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6764673913043479,
                        "train_loss": 3.2904124847773843,
                        "val_acc": 0.696875,
                        "val_ce_original": 0.7918565777937572,
                        "val_ce_sample_weighted": 0.7943922566956487
                      },
                      "21-30": {
                        "gradient_l2": 31.562686157226562,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7051902173913044,
                        "train_loss": 3.0150453094778387,
                        "val_acc": 0.7191810344827586,
                        "val_ce_original": 0.7423891979455949,
                        "val_ce_sample_weighted": 0.7447336797056525
                      },
                      "81-90": {
                        "gradient_l2": 26.205237007141115,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7672010869565217,
                        "train_loss": 2.4697292790330687,
                        "val_acc": 0.7548491379310344,
                        "val_ce_original": 0.6546234174569447,
                        "val_ce_sample_weighted": 0.659964346063548
                      },
                      "91-100": {
                        "gradient_l2": 23.017836570739746,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7720380434782609,
                        "train_loss": 2.405817709092436,
                        "val_acc": 0.7573275862068967,
                        "val_ce_original": 0.6569488116105398,
                        "val_ce_sample_weighted": 0.6641875456119405
                      }
                    },
                    "selected": {
                      "gradient_l2": 27.58869171142578,
                      "learning_rate": 0.001,
                      "train_acc": 0.7654891304347826,
                      "train_loss": 2.4848718170461983,
                      "val_acc": 0.7726293103448276,
                      "val_ce_original": 0.6490183214346568,
                      "val_ce_sample_weighted": 0.6546533056374254
                    },
                    "selected_epoch": 73,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed16-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 28.311309623718262,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5551358695652173,
                        "train_loss": 4.161091607603533,
                        "val_acc": 0.5921336206896551,
                        "val_ce_original": 1.0115721162160238,
                        "val_ce_sample_weighted": 1.0092792948772167
                      },
                      "11-20": {
                        "gradient_l2": 29.09538326263428,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6821739130434783,
                        "train_loss": 3.203213239538259,
                        "val_acc": 0.6964439655172414,
                        "val_ce_original": 0.8174666539827982,
                        "val_ce_sample_weighted": 0.813063702706633
                      },
                      "21-30": {
                        "gradient_l2": 28.57652168273926,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.712282608695652,
                        "train_loss": 2.928195880199301,
                        "val_acc": 0.7080818965517242,
                        "val_ce_original": 0.7702963147560756,
                        "val_ce_sample_weighted": 0.7679396555341523
                      },
                      "81-90": {
                        "gradient_l2": 28.083767127990722,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7740217391304348,
                        "train_loss": 2.3577212942057644,
                        "val_acc": 0.7476293103448276,
                        "val_ce_original": 0.6938949827353158,
                        "val_ce_sample_weighted": 0.6920114406223955
                      },
                      "91-100": {
                        "gradient_l2": 22.5585919380188,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7779347826086958,
                        "train_loss": 2.3055004761136813,
                        "val_acc": 0.7464439655172413,
                        "val_ce_original": 0.7009388703107835,
                        "val_ce_sample_weighted": 0.698769799183155
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.229825973510742,
                      "learning_rate": 0.001,
                      "train_acc": 0.7785326086956522,
                      "train_loss": 2.334099457181733,
                      "val_acc": 0.759698275862069,
                      "val_ce_original": 0.6986456831296285,
                      "val_ce_sample_weighted": 0.6936359158877669
                    },
                    "selected_epoch": 91,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed17-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 30.55371971130371,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5610326086956523,
                        "train_loss": 4.159228566597248,
                        "val_acc": 0.5957974137931034,
                        "val_ce_original": 1.004322078625361,
                        "val_ce_sample_weighted": 1.0050783145016637
                      },
                      "11-20": {
                        "gradient_l2": 41.38507213592529,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6744021739130434,
                        "train_loss": 3.2784732358209014,
                        "val_acc": 0.690301724137931,
                        "val_ce_original": 0.7944627292950949,
                        "val_ce_sample_weighted": 0.8004146968496256
                      },
                      "21-30": {
                        "gradient_l2": 32.700839042663574,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7082880434782609,
                        "train_loss": 2.9775791020228946,
                        "val_acc": 0.7237068965517242,
                        "val_ce_original": 0.7346278804540634,
                        "val_ce_sample_weighted": 0.7445068699532541
                      },
                      "81-90": {
                        "gradient_l2": 25.901820945739747,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7721195652173912,
                        "train_loss": 2.3433451578534883,
                        "val_acc": 0.7615301724137931,
                        "val_ce_original": 0.6511327614386876,
                        "val_ce_sample_weighted": 0.6637199150077228
                      },
                      "91-100": {
                        "gradient_l2": 24.267588806152343,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7826902173913043,
                        "train_loss": 2.3079457911951784,
                        "val_acc": 0.7591594827586207,
                        "val_ce_original": 0.6677021726965903,
                        "val_ce_sample_weighted": 0.6809372108044296
                      }
                    },
                    "selected": {
                      "gradient_l2": 30.30998420715332,
                      "learning_rate": 0.001,
                      "train_acc": 0.7722826086956521,
                      "train_loss": 2.3455970205109695,
                      "val_acc": 0.7747844827586207,
                      "val_ce_original": 0.6355046570301056,
                      "val_ce_sample_weighted": 0.6484485525509407
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed17-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 28.58507194519043,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5751358695652175,
                        "train_loss": 4.057400722339235,
                        "val_acc": 0.5976293103448276,
                        "val_ce_original": 0.9904786948362986,
                        "val_ce_sample_weighted": 0.9911761390751807
                      },
                      "11-20": {
                        "gradient_l2": 29.675464820861816,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7055434782608696,
                        "train_loss": 3.064839564931804,
                        "val_acc": 0.7026939655172414,
                        "val_ce_original": 0.784037637313207,
                        "val_ce_sample_weighted": 0.7895080459528956
                      },
                      "21-30": {
                        "gradient_l2": 30.767079544067382,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7345108695652174,
                        "train_loss": 2.7725406256215326,
                        "val_acc": 0.7275862068965517,
                        "val_ce_original": 0.720576315720876,
                        "val_ce_sample_weighted": 0.7282015826167731
                      },
                      "81-90": {
                        "gradient_l2": 27.216547966003418,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8007065217391304,
                        "train_loss": 2.1288587901098976,
                        "val_acc": 0.7619612068965518,
                        "val_ce_original": 0.6436016583442687,
                        "val_ce_sample_weighted": 0.6534391776241105
                      },
                      "91-100": {
                        "gradient_l2": 26.140618515014648,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8054347826086957,
                        "train_loss": 2.090331977194753,
                        "val_acc": 0.7664870689655172,
                        "val_ce_original": 0.6320571835835775,
                        "val_ce_sample_weighted": 0.6424257169509756
                      }
                    },
                    "selected": {
                      "gradient_l2": 23.757970809936523,
                      "learning_rate": 0.001,
                      "train_acc": 0.8057065217391305,
                      "train_loss": 2.0675973686678657,
                      "val_acc": 0.7790948275862069,
                      "val_ce_original": 0.6077791154384613,
                      "val_ce_sample_weighted": 0.6174967247864296
                    },
                    "selected_epoch": 99,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed17-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 29.00514316558838,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5472010869565217,
                        "train_loss": 4.253252439663329,
                        "val_acc": 0.5688577586206897,
                        "val_ce_original": 1.0488026014963787,
                        "val_ce_sample_weighted": 1.0489029561651164
                      },
                      "11-20": {
                        "gradient_l2": 30.24088611602783,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.663070652173913,
                        "train_loss": 3.360366415155345,
                        "val_acc": 0.6648706896551724,
                        "val_ce_original": 0.8586565240224203,
                        "val_ce_sample_weighted": 0.8628486125633634
                      },
                      "21-30": {
                        "gradient_l2": 28.637523651123047,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6980434782608695,
                        "train_loss": 3.0791519424010962,
                        "val_acc": 0.7014008620689656,
                        "val_ce_original": 0.7888700715700785,
                        "val_ce_sample_weighted": 0.7970024136633709
                      },
                      "81-90": {
                        "gradient_l2": 26.725986289978028,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.764320652173913,
                        "train_loss": 2.4390649818140884,
                        "val_acc": 0.7328663793103448,
                        "val_ce_original": 0.7228839602073033,
                        "val_ce_sample_weighted": 0.7354539334774017
                      },
                      "91-100": {
                        "gradient_l2": 25.27415065765381,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7692391304347825,
                        "train_loss": 2.387444002052834,
                        "val_acc": 0.739978448275862,
                        "val_ce_original": 0.7206243409713109,
                        "val_ce_sample_weighted": 0.7322253363913503
                      }
                    },
                    "selected": {
                      "gradient_l2": 29.556594848632812,
                      "learning_rate": 0.001,
                      "train_acc": 0.7652173913043478,
                      "train_loss": 2.421032019730272,
                      "val_acc": 0.7521551724137931,
                      "val_ce_original": 0.7145642201105754,
                      "val_ce_sample_weighted": 0.7265001083242482
                    },
                    "selected_epoch": 91,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed17-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 29.324752044677734,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5661684782608695,
                        "train_loss": 4.115999639445338,
                        "val_acc": 0.5964439655172414,
                        "val_ce_original": 1.006838586727778,
                        "val_ce_sample_weighted": 1.0067932406376148
                      },
                      "11-20": {
                        "gradient_l2": 29.53511848449707,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6927717391304349,
                        "train_loss": 3.134023608421457,
                        "val_acc": 0.694396551724138,
                        "val_ce_original": 0.8000770755608878,
                        "val_ce_sample_weighted": 0.8068553571043344
                      },
                      "21-30": {
                        "gradient_l2": 28.215739440917968,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7255434782608695,
                        "train_loss": 2.8435957067999347,
                        "val_acc": 0.7241379310344828,
                        "val_ce_original": 0.740915811061859,
                        "val_ce_sample_weighted": 0.7511035713656194
                      },
                      "81-90": {
                        "gradient_l2": 25.383532333374024,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7875543478260869,
                        "train_loss": 2.238107847756353,
                        "val_acc": 0.747198275862069,
                        "val_ce_original": 0.6752117641766866,
                        "val_ce_sample_weighted": 0.6884804935290896
                      },
                      "91-100": {
                        "gradient_l2": 25.951010131835936,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7908695652173913,
                        "train_loss": 2.197644000628899,
                        "val_acc": 0.7545258620689654,
                        "val_ce_original": 0.6748316208521524,
                        "val_ce_sample_weighted": 0.6883333598745282
                      }
                    },
                    "selected": {
                      "gradient_l2": 21.338184356689453,
                      "learning_rate": 0.001,
                      "train_acc": 0.7907608695652174,
                      "train_loss": 2.242107767483284,
                      "val_acc": 0.7650862068965517,
                      "val_ce_original": 0.6691763083140055,
                      "val_ce_sample_weighted": 0.680526784781752
                    },
                    "selected_epoch": 96,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed17-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 28.95576057434082,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5565489130434782,
                        "train_loss": 4.152441576020471,
                        "val_acc": 0.5941810344827586,
                        "val_ce_original": 1.0093069601058962,
                        "val_ce_sample_weighted": 1.011553052787123
                      },
                      "11-20": {
                        "gradient_l2": 31.609548377990723,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.686983695652174,
                        "train_loss": 3.167212890756541,
                        "val_acc": 0.6922413793103448,
                        "val_ce_original": 0.7955975242455801,
                        "val_ce_sample_weighted": 0.8033790218419042
                      },
                      "21-30": {
                        "gradient_l2": 27.41036777496338,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7224728260869565,
                        "train_loss": 2.8630792258114655,
                        "val_acc": 0.7178879310344828,
                        "val_ce_original": 0.7470235484838487,
                        "val_ce_sample_weighted": 0.7566785901784897
                      },
                      "81-90": {
                        "gradient_l2": 27.445618057250975,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7872282608695652,
                        "train_loss": 2.2467809925819267,
                        "val_acc": 0.7601293103448276,
                        "val_ce_original": 0.6492129581173262,
                        "val_ce_sample_weighted": 0.6613980467463363
                      },
                      "91-100": {
                        "gradient_l2": 25.818259620666502,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7939402173913044,
                        "train_loss": 2.174730336666107,
                        "val_acc": 0.7606681034482758,
                        "val_ce_original": 0.6541015615065893,
                        "val_ce_sample_weighted": 0.6666708888678714
                      }
                    },
                    "selected": {
                      "gradient_l2": 25.983779907226562,
                      "learning_rate": 0.001,
                      "train_acc": 0.7894021739130435,
                      "train_loss": 2.2105907468960204,
                      "val_acc": 0.7769396551724138,
                      "val_ce_original": 0.6302282353242238,
                      "val_ce_sample_weighted": 0.6422611033094341
                    },
                    "selected_epoch": 89,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed17-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 26.64033432006836,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5609782608695653,
                        "train_loss": 4.132744872570038,
                        "val_acc": 0.6029094827586208,
                        "val_ce_original": 0.9868581799666087,
                        "val_ce_sample_weighted": 0.987670412351345
                      },
                      "11-20": {
                        "gradient_l2": 26.794997215270996,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6911413043478261,
                        "train_loss": 3.1252932569076277,
                        "val_acc": 0.7066810344827587,
                        "val_ce_original": 0.7631196800867717,
                        "val_ce_sample_weighted": 0.7676113412298006
                      },
                      "21-30": {
                        "gradient_l2": 26.755924797058107,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7288315217391304,
                        "train_loss": 2.7918369521354807,
                        "val_acc": 0.736530172413793,
                        "val_ce_original": 0.6944764943917592,
                        "val_ce_sample_weighted": 0.7016533180557449
                      },
                      "81-90": {
                        "gradient_l2": 23.993676948547364,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7961141304347826,
                        "train_loss": 2.156377688564103,
                        "val_acc": 0.7741379310344827,
                        "val_ce_original": 0.6098261433839797,
                        "val_ce_sample_weighted": 0.6145117182156135
                      },
                      "91-100": {
                        "gradient_l2": 24.64881706237793,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7952445652173913,
                        "train_loss": 2.1471171101619455,
                        "val_acc": 0.7747844827586207,
                        "val_ce_original": 0.6162217149138451,
                        "val_ce_sample_weighted": 0.6223088221303348
                      }
                    },
                    "selected": {
                      "gradient_l2": 21.246240615844727,
                      "learning_rate": 0.001,
                      "train_acc": 0.7934782608695652,
                      "train_loss": 2.1729475403654166,
                      "val_acc": 0.7931034482758621,
                      "val_ce_original": 0.5956751197576523,
                      "val_ce_sample_weighted": 0.6018816767067745
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed17-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 25.90165271759033,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5508967391304348,
                        "train_loss": 4.21084426559251,
                        "val_acc": 0.575,
                        "val_ce_original": 1.0284501322110493,
                        "val_ce_sample_weighted": 1.0314644891640237
                      },
                      "11-20": {
                        "gradient_l2": 27.26012840270996,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6779347826086957,
                        "train_loss": 3.2834759457357996,
                        "val_acc": 0.6826508620689655,
                        "val_ce_original": 0.8292731761932373,
                        "val_ce_sample_weighted": 0.8362128409846076
                      },
                      "21-30": {
                        "gradient_l2": 24.572243690490723,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7052173913043479,
                        "train_loss": 2.9954587891184055,
                        "val_acc": 0.7023706896551725,
                        "val_ce_original": 0.7793049365282059,
                        "val_ce_sample_weighted": 0.7895632968894367
                      },
                      "81-90": {
                        "gradient_l2": 24.650089836120607,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7744021739130434,
                        "train_loss": 2.3546975026870594,
                        "val_acc": 0.7369612068965518,
                        "val_ce_original": 0.6958122776945432,
                        "val_ce_sample_weighted": 0.7087601487492693
                      },
                      "91-100": {
                        "gradient_l2": 24.127807903289796,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7791304347826087,
                        "train_loss": 2.3117809135338354,
                        "val_acc": 0.7426724137931034,
                        "val_ce_original": 0.682437251607577,
                        "val_ce_sample_weighted": 0.6951190093467976
                      }
                    },
                    "selected": {
                      "gradient_l2": 29.65127944946289,
                      "learning_rate": 0.001,
                      "train_acc": 0.7546195652173913,
                      "train_loss": 2.5551597619878836,
                      "val_acc": 0.7510775862068966,
                      "val_ce_original": 0.6831292470296224,
                      "val_ce_sample_weighted": 0.6938620528270458
                    },
                    "selected_epoch": 54,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed17-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 27.717469024658204,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5483152173913044,
                        "train_loss": 4.241429808222014,
                        "val_acc": 0.5866379310344827,
                        "val_ce_original": 1.026072976589203,
                        "val_ce_sample_weighted": 1.0276147581379989
                      },
                      "11-20": {
                        "gradient_l2": 29.970694160461427,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6695923913043478,
                        "train_loss": 3.3356799923140428,
                        "val_acc": 0.6931034482758621,
                        "val_ce_original": 0.82157865246137,
                        "val_ce_sample_weighted": 0.824937355518341
                      },
                      "21-30": {
                        "gradient_l2": 29.700872039794923,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.702608695652174,
                        "train_loss": 3.0643348722622314,
                        "val_acc": 0.7099137931034483,
                        "val_ce_original": 0.7736666190624237,
                        "val_ce_sample_weighted": 0.7794465067057774
                      },
                      "81-90": {
                        "gradient_l2": 24.532254028320313,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7690217391304348,
                        "train_loss": 2.441139887324695,
                        "val_acc": 0.753448275862069,
                        "val_ce_original": 0.6768118145068487,
                        "val_ce_sample_weighted": 0.686410456690295
                      },
                      "91-100": {
                        "gradient_l2": 24.06226501464844,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.768804347826087,
                        "train_loss": 2.39620315905275,
                        "val_acc": 0.7560344827586206,
                        "val_ce_original": 0.6650825774669646,
                        "val_ce_sample_weighted": 0.6753639599372601
                      }
                    },
                    "selected": {
                      "gradient_l2": 26.246049880981445,
                      "learning_rate": 0.001,
                      "train_acc": 0.7801630434782608,
                      "train_loss": 2.3848185826992165,
                      "val_acc": 0.7683189655172413,
                      "val_ce_original": 0.6350409726301829,
                      "val_ce_sample_weighted": 0.6455169073466597
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed17-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 33.54268836975098,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5525815217391303,
                        "train_loss": 4.197315184412331,
                        "val_acc": 0.5974137931034483,
                        "val_ce_original": 1.0125111556053161,
                        "val_ce_sample_weighted": 1.009303143928791
                      },
                      "11-20": {
                        "gradient_l2": 32.15509471893311,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6791847826086956,
                        "train_loss": 3.2189388468347744,
                        "val_acc": 0.6904094827586207,
                        "val_ce_original": 0.7999783905347189,
                        "val_ce_sample_weighted": 0.7999868742350873
                      },
                      "21-30": {
                        "gradient_l2": 31.17473449707031,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7132608695652174,
                        "train_loss": 2.930058380653118,
                        "val_acc": 0.7089439655172414,
                        "val_ce_original": 0.7594384984175364,
                        "val_ce_sample_weighted": 0.7593223205928146
                      },
                      "81-90": {
                        "gradient_l2": 26.66704730987549,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7749999999999999,
                        "train_loss": 2.3406235287929404,
                        "val_acc": 0.7435344827586208,
                        "val_ce_original": 0.6789793447653452,
                        "val_ce_sample_weighted": 0.6817052625376603
                      },
                      "91-100": {
                        "gradient_l2": 24.537294387817383,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7822282608695652,
                        "train_loss": 2.289931335531432,
                        "val_acc": 0.7467672413793103,
                        "val_ce_original": 0.68039788544178,
                        "val_ce_sample_weighted": 0.6840160940227837
                      }
                    },
                    "selected": {
                      "gradient_l2": 26.733497619628906,
                      "learning_rate": 0.001,
                      "train_acc": 0.7760869565217391,
                      "train_loss": 2.3483734850225777,
                      "val_acc": 0.7586206896551724,
                      "val_ce_original": 0.6647564808527628,
                      "val_ce_sample_weighted": 0.670642521874658
                    },
                    "selected_epoch": 85,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  }
                }
              },
              "disposition": "STOP_CROSS_GROUP_COST",
              "fold_metrics": {
                "seed16-outer0": {
                  "A": {
                    "brier": 0.46688009173356537,
                    "confusion": [
                      [
                        77,
                        27,
                        24,
                        16
                      ],
                      [
                        23,
                        108,
                        6,
                        7
                      ],
                      [
                        1,
                        8,
                        111,
                        24
                      ],
                      [
                        6,
                        5,
                        42,
                        91
                      ]
                    ],
                    "correct": 387,
                    "counts": [
                      107,
                      148,
                      183,
                      138
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.729166666666667,
                      "coarse_group_auc": 95.85021219135803,
                      "coarse_hands_feet_auc": 95.57291666666667,
                      "coarse_hands_tongue_auc": 96.12750771604938,
                      "cross_errors_saved": -73,
                      "feet_tongue_direct": 75.34722222222223,
                      "foot_tongue_auc": 82.58584104938272,
                      "full_group_auc": 94.00559413580247,
                      "full_hands_feet_auc": 93.51369598765432,
                      "full_hands_tongue_auc": 94.49749228395062,
                      "group_accuracy": 87.32638888888889,
                      "group_errors": 73,
                      "hand_auc": 85.25270061728395,
                      "hand_pred_pct": 44.270833333333336,
                      "hand_to_other": 53,
                      "left_hits": 77,
                      "nll_group": 0.3176518867692598,
                      "nll_within": 0.5441695906118426,
                      "other_to_hand": 20,
                      "right_hits": 108,
                      "true_hand_direct": 76.04166666666667,
                      "within_auc": 83.91927083333333,
                      "within_blocked": 49,
                      "within_correct": 436,
                      "within_errors_saved": -116
                    },
                    "macro_f1_pct": 66.93902494052804,
                    "minimum_count_errors": 43,
                    "nll": 0.8618214773811022,
                    "pairwise_auc": {
                      "0-1": 0.8525270061728395,
                      "0-2": 0.9465663580246914,
                      "0-3": 0.9385127314814815,
                      "1-2": 0.9676408179012346,
                      "1-3": 0.9677854938271605,
                      "2-3": 0.8258584104938271
                    },
                    "recall_pct": {
                      "0": 53.47222222222222,
                      "1": 75.0,
                      "2": 77.08333333333333,
                      "3": 63.19444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.4804413893945221,
                    "confusion": [
                      [
                        107,
                        16,
                        14,
                        7
                      ],
                      [
                        47,
                        88,
                        4,
                        5
                      ],
                      [
                        11,
                        7,
                        100,
                        26
                      ],
                      [
                        11,
                        4,
                        44,
                        85
                      ]
                    ],
                    "correct": 380,
                    "counts": [
                      176,
                      115,
                      162,
                      123
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.5208333333333334,
                      "coarse_group_auc": 95.77064043209876,
                      "coarse_hands_feet_auc": 96.19020061728395,
                      "coarse_hands_tongue_auc": 95.35108024691358,
                      "cross_errors_saved": -63,
                      "feet_tongue_direct": 71.875,
                      "foot_tongue_auc": 78.3371913580247,
                      "full_group_auc": 95.77064043209876,
                      "full_hands_feet_auc": 96.19020061728395,
                      "full_hands_tongue_auc": 95.35108024691358,
                      "group_accuracy": 89.0625,
                      "group_errors": 63,
                      "hand_auc": 83.5792824074074,
                      "hand_pred_pct": 50.520833333333336,
                      "hand_to_other": 30,
                      "left_hits": 107,
                      "nll_group": 0.30139233165460577,
                      "nll_within": 0.5627641762857374,
                      "other_to_hand": 33,
                      "right_hits": 88,
                      "true_hand_direct": 74.65277777777777,
                      "within_auc": 80.95823688271605,
                      "within_blocked": 42,
                      "within_correct": 422,
                      "within_errors_saved": -133
                    },
                    "macro_f1_pct": 65.96463926571742,
                    "minimum_count_errors": 50,
                    "nll": 0.8641565079403432,
                    "pairwise_auc": {
                      "0-1": 0.8357928240740741,
                      "0-2": 0.9627218364197531,
                      "0-3": 0.9329185956790124,
                      "1-2": 0.9723186728395061,
                      "1-3": 0.9785879629629629,
                      "2-3": 0.7833719135802469
                    },
                    "recall_pct": {
                      "0": 74.30555555555556,
                      "1": 61.111111111111114,
                      "2": 69.44444444444444,
                      "3": 59.02777777777778
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.5120437459601079,
                    "confusion": [
                      [
                        75,
                        18,
                        37,
                        14
                      ],
                      [
                        34,
                        87,
                        13,
                        10
                      ],
                      [
                        2,
                        7,
                        110,
                        25
                      ],
                      [
                        6,
                        7,
                        46,
                        85
                      ]
                    ],
                    "correct": 357,
                    "counts": [
                      117,
                      119,
                      206,
                      134
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 9.027777777777779,
                      "coarse_group_auc": 95.56688850308642,
                      "coarse_hands_feet_auc": 95.2956211419753,
                      "coarse_hands_tongue_auc": 95.83815586419753,
                      "cross_errors_saved": -96,
                      "feet_tongue_direct": 73.95833333333333,
                      "foot_tongue_auc": 81.31269290123457,
                      "full_group_auc": 92.95789930555556,
                      "full_hands_feet_auc": 92.84818672839506,
                      "full_hands_tongue_auc": 93.06761188271605,
                      "group_accuracy": 83.33333333333333,
                      "group_errors": 96,
                      "hand_auc": 82.48456790123457,
                      "hand_pred_pct": 40.97222222222222,
                      "hand_to_other": 74,
                      "left_hits": 75,
                      "nll_group": 0.34242056994641545,
                      "nll_within": 0.6111401825535423,
                      "other_to_hand": 22,
                      "right_hits": 87,
                      "true_hand_direct": 72.91666666666667,
                      "within_auc": 81.89863040123457,
                      "within_blocked": 66,
                      "within_correct": 423,
                      "within_errors_saved": -123
                    },
                    "macro_f1_pct": 61.90979554478502,
                    "minimum_count_errors": 62,
                    "nll": 0.9535607524999578,
                    "pairwise_auc": {
                      "0-1": 0.8248456790123457,
                      "0-2": 0.9292052469135802,
                      "0-3": 0.9353298611111112,
                      "1-2": 0.9584297839506173,
                      "1-3": 0.951147762345679,
                      "2-3": 0.8131269290123457
                    },
                    "recall_pct": {
                      "0": 52.083333333333336,
                      "1": 60.416666666666664,
                      "2": 76.38888888888889,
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
                "seed16-outer1": {
                  "A": {
                    "brier": 0.6268951818543766,
                    "confusion": [
                      [
                        43,
                        16,
                        49,
                        36
                      ],
                      [
                        11,
                        73,
                        36,
                        24
                      ],
                      [
                        10,
                        14,
                        96,
                        24
                      ],
                      [
                        5,
                        36,
                        20,
                        83
                      ]
                    ],
                    "correct": 295,
                    "counts": [
                      69,
                      139,
                      201,
                      167
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 13.88888888888889,
                      "coarse_group_auc": 67.06573109567901,
                      "coarse_hands_feet_auc": 73.8112461419753,
                      "coarse_hands_tongue_auc": 60.320216049382715,
                      "cross_errors_saved": -210,
                      "feet_tongue_direct": 77.77777777777777,
                      "foot_tongue_auc": 86.79591049382717,
                      "full_group_auc": 69.17197145061728,
                      "full_hands_feet_auc": 75.52083333333333,
                      "full_hands_tongue_auc": 62.823109567901234,
                      "group_accuracy": 63.541666666666664,
                      "group_errors": 210,
                      "hand_auc": 81.68402777777777,
                      "hand_pred_pct": 36.111111111111114,
                      "hand_to_other": 145,
                      "left_hits": 43,
                      "nll_group": 0.662785576559044,
                      "nll_within": 0.5113803232052653,
                      "other_to_hand": 65,
                      "right_hits": 73,
                      "true_hand_direct": 74.30555555555556,
                      "within_auc": 84.23996913580247,
                      "within_blocked": 143,
                      "within_correct": 438,
                      "within_errors_saved": -71
                    },
                    "macro_f1_pct": 50.24851814058802,
                    "minimum_count_errors": 80,
                    "nll": 1.1741658997643094,
                    "pairwise_auc": {
                      "0-1": 0.8168402777777778,
                      "0-2": 0.7606095679012346,
                      "0-3": 0.8336709104938271,
                      "1-2": 0.8395543981481481,
                      "1-3": 0.7726176697530864,
                      "2-3": 0.8679591049382716
                    },
                    "recall_pct": {
                      "0": 29.86111111111111,
                      "1": 50.69444444444444,
                      "2": 66.66666666666667,
                      "3": 57.638888888888886
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.6516346673729102,
                    "confusion": [
                      [
                        50,
                        19,
                        55,
                        20
                      ],
                      [
                        13,
                        60,
                        46,
                        25
                      ],
                      [
                        9,
                        12,
                        106,
                        17
                      ],
                      [
                        12,
                        35,
                        32,
                        65
                      ]
                    ],
                    "correct": 281,
                    "counts": [
                      84,
                      126,
                      239,
                      127
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 13.541666666666666,
                      "coarse_group_auc": 68.83198302469135,
                      "coarse_hands_feet_auc": 75.51601080246914,
                      "coarse_hands_tongue_auc": 62.14795524691358,
                      "cross_errors_saved": -214,
                      "feet_tongue_direct": 75.0,
                      "foot_tongue_auc": 84.10011574074075,
                      "full_group_auc": 68.83198302469135,
                      "full_hands_feet_auc": 75.51601080246914,
                      "full_hands_tongue_auc": 62.14795524691358,
                      "group_accuracy": 62.84722222222222,
                      "group_errors": 214,
                      "hand_auc": 76.20563271604938,
                      "hand_pred_pct": 36.458333333333336,
                      "hand_to_other": 146,
                      "left_hits": 50,
                      "nll_group": 0.6641005409008478,
                      "nll_within": 0.547223879851996,
                      "other_to_hand": 68,
                      "right_hits": 60,
                      "true_hand_direct": 69.79166666666667,
                      "within_auc": 80.15287422839506,
                      "within_blocked": 136,
                      "within_correct": 417,
                      "within_errors_saved": -81
                    },
                    "macro_f1_pct": 47.906763422450766,
                    "minimum_count_errors": 95,
                    "nll": 1.2113244207528437,
                    "pairwise_auc": {
                      "0-1": 0.7620563271604939,
                      "0-2": 0.7643711419753086,
                      "0-3": 0.789110725308642,
                      "1-2": 0.7921489197530864,
                      "1-3": 0.7511574074074074,
                      "2-3": 0.8410011574074074
                    },
                    "recall_pct": {
                      "0": 34.72222222222222,
                      "1": 41.666666666666664,
                      "2": 73.61111111111111,
                      "3": 45.138888888888886
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.6161273442529205,
                    "confusion": [
                      [
                        52,
                        26,
                        46,
                        20
                      ],
                      [
                        6,
                        95,
                        32,
                        11
                      ],
                      [
                        12,
                        21,
                        92,
                        19
                      ],
                      [
                        4,
                        58,
                        20,
                        62
                      ]
                    ],
                    "correct": 301,
                    "counts": [
                      74,
                      200,
                      190,
                      112
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.4305555555555554,
                      "coarse_group_auc": 63.48259066358025,
                      "coarse_hands_feet_auc": 75.35927854938272,
                      "coarse_hands_tongue_auc": 51.60590277777778,
                      "cross_errors_saved": -204,
                      "feet_tongue_direct": 76.38888888888889,
                      "foot_tongue_auc": 86.58371913580247,
                      "full_group_auc": 69.5167824074074,
                      "full_hands_feet_auc": 76.98929398148148,
                      "full_hands_tongue_auc": 62.044270833333336,
                      "group_accuracy": 64.58333333333333,
                      "group_errors": 204,
                      "hand_auc": 86.07735339506173,
                      "hand_pred_pct": 47.56944444444444,
                      "hand_to_other": 109,
                      "left_hits": 52,
                      "nll_group": 0.6466637546406341,
                      "nll_within": 0.5058048009892787,
                      "other_to_hand": 95,
                      "right_hits": 95,
                      "true_hand_direct": 75.69444444444444,
                      "within_auc": 86.3305362654321,
                      "within_blocked": 137,
                      "within_correct": 438,
                      "within_errors_saved": -71
                    },
                    "macro_f1_pct": 51.616575129291235,
                    "minimum_count_errors": 102,
                    "nll": 1.1524685556299128,
                    "pairwise_auc": {
                      "0-1": 0.8607735339506173,
                      "0-2": 0.7783564814814815,
                      "0-3": 0.8459201388888888,
                      "1-2": 0.8423032407407407,
                      "1-3": 0.7907503858024691,
                      "2-3": 0.8658371913580247
                    },
                    "recall_pct": {
                      "0": 36.111111111111114,
                      "1": 65.97222222222223,
                      "2": 63.888888888888886,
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
                "seed16-outer2": {
                  "A": {
                    "brier": 0.33440970862119174,
                    "confusion": [
                      [
                        106,
                        6,
                        20,
                        12
                      ],
                      [
                        17,
                        77,
                        40,
                        10
                      ],
                      [
                        5,
                        4,
                        130,
                        5
                      ],
                      [
                        5,
                        7,
                        7,
                        125
                      ]
                    ],
                    "correct": 438,
                    "counts": [
                      133,
                      94,
                      197,
                      152
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 10.590277777777779,
                      "coarse_group_auc": 95.30406057098766,
                      "coarse_hands_feet_auc": 94.07069830246914,
                      "coarse_hands_tongue_auc": 96.53742283950618,
                      "cross_errors_saved": -103,
                      "feet_tongue_direct": 94.79166666666667,
                      "foot_tongue_auc": 98.17226080246914,
                      "full_group_auc": 93.81148726851852,
                      "full_hands_feet_auc": 93.96460262345678,
                      "full_hands_tongue_auc": 93.65837191358025,
                      "group_accuracy": 82.11805555555556,
                      "group_errors": 103,
                      "hand_auc": 94.05864197530865,
                      "hand_pred_pct": 39.40972222222222,
                      "hand_to_other": 82,
                      "left_hits": 106,
                      "nll_group": 0.3838164539068154,
                      "nll_within": 0.2590030675065447,
                      "other_to_hand": 21,
                      "right_hits": 77,
                      "true_hand_direct": 84.02777777777777,
                      "within_auc": 96.11545138888889,
                      "within_blocked": 77,
                      "within_correct": 515,
                      "within_errors_saved": -35
                    },
                    "macro_f1_pct": 75.48649303803299,
                    "minimum_count_errors": 61,
                    "nll": 0.6428195214133602,
                    "pairwise_auc": {
                      "0-1": 0.9405864197530864,
                      "0-2": 0.9719328703703703,
                      "0-3": 0.9755979938271605,
                      "1-2": 0.9490740740740741,
                      "1-3": 0.9723668981481481,
                      "2-3": 0.9817226080246914
                    },
                    "recall_pct": {
                      "0": 73.61111111111111,
                      "1": 53.47222222222222,
                      "2": 90.27777777777777,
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
                    "brier": 0.31650385308324874,
                    "confusion": [
                      [
                        121,
                        9,
                        6,
                        8
                      ],
                      [
                        26,
                        106,
                        11,
                        1
                      ],
                      [
                        14,
                        7,
                        117,
                        6
                      ],
                      [
                        6,
                        8,
                        11,
                        119
                      ]
                    ],
                    "correct": 463,
                    "counts": [
                      167,
                      130,
                      145,
                      134
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.5625,
                      "coarse_group_auc": 95.64887152777777,
                      "coarse_hands_feet_auc": 95.03520447530865,
                      "coarse_hands_tongue_auc": 96.26253858024691,
                      "cross_errors_saved": -61,
                      "feet_tongue_direct": 92.01388888888889,
                      "foot_tongue_auc": 97.16917438271605,
                      "full_group_auc": 95.64887152777777,
                      "full_hands_feet_auc": 95.03520447530865,
                      "full_hands_tongue_auc": 96.26253858024691,
                      "group_accuracy": 89.40972222222223,
                      "group_errors": 61,
                      "hand_auc": 93.76929012345678,
                      "hand_pred_pct": 51.5625,
                      "hand_to_other": 26,
                      "left_hits": 121,
                      "nll_group": 0.32749664199166356,
                      "nll_within": 0.2929220568248226,
                      "other_to_hand": 35,
                      "right_hits": 106,
                      "true_hand_direct": 85.06944444444444,
                      "within_auc": 95.46923225308642,
                      "within_blocked": 47,
                      "within_correct": 510,
                      "within_errors_saved": -52
                    },
                    "macro_f1_pct": 80.44153412993214,
                    "minimum_count_errors": 24,
                    "nll": 0.6204186988164861,
                    "pairwise_auc": {
                      "0-1": 0.9376929012345679,
                      "0-2": 0.9784432870370371,
                      "0-3": 0.9672550154320988,
                      "1-2": 0.9712094907407407,
                      "1-3": 0.9792631172839507,
                      "2-3": 0.9716917438271605
                    },
                    "recall_pct": {
                      "0": 84.02777777777777,
                      "1": 73.61111111111111,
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
                  "S": {
                    "brier": 0.32085838392337235,
                    "confusion": [
                      [
                        105,
                        10,
                        20,
                        9
                      ],
                      [
                        13,
                        93,
                        32,
                        6
                      ],
                      [
                        6,
                        8,
                        122,
                        8
                      ],
                      [
                        6,
                        10,
                        9,
                        119
                      ]
                    ],
                    "correct": 439,
                    "counts": [
                      130,
                      121,
                      183,
                      142
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 6.423611111111111,
                      "coarse_group_auc": 93.59688464506173,
                      "coarse_hands_feet_auc": 91.07831790123457,
                      "coarse_hands_tongue_auc": 96.11545138888889,
                      "cross_errors_saved": -97,
                      "feet_tongue_direct": 92.36111111111111,
                      "foot_tongue_auc": 98.17226080246914,
                      "full_group_auc": 92.88194444444444,
                      "full_hands_feet_auc": 92.74209104938272,
                      "full_hands_tongue_auc": 93.02179783950618,
                      "group_accuracy": 83.15972222222223,
                      "group_errors": 97,
                      "hand_auc": 94.04417438271605,
                      "hand_pred_pct": 43.576388888888886,
                      "hand_to_other": 67,
                      "left_hits": 105,
                      "nll_group": 0.35380155570781535,
                      "nll_within": 0.2503288812928134,
                      "other_to_hand": 30,
                      "right_hits": 93,
                      "true_hand_direct": 85.06944444444444,
                      "within_auc": 96.1082175925926,
                      "within_blocked": 72,
                      "within_correct": 511,
                      "within_errors_saved": -40
                    },
                    "macro_f1_pct": 76.16638380788692,
                    "minimum_count_errors": 39,
                    "nll": 0.6041304370006287,
                    "pairwise_auc": {
                      "0-1": 0.9404417438271605,
                      "0-2": 0.9691358024691358,
                      "0-3": 0.9777681327160493,
                      "1-2": 0.9310378086419753,
                      "1-3": 0.9652295524691358,
                      "2-3": 0.9817226080246914
                    },
                    "recall_pct": {
                      "0": 72.91666666666667,
                      "1": 64.58333333333333,
                      "2": 84.72222222222223,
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
                "seed16-outer3": {
                  "A": {
                    "brier": 0.5930308412015954,
                    "confusion": [
                      [
                        64,
                        24,
                        55,
                        1
                      ],
                      [
                        14,
                        90,
                        34,
                        6
                      ],
                      [
                        7,
                        29,
                        104,
                        4
                      ],
                      [
                        6,
                        40,
                        36,
                        62
                      ]
                    ],
                    "correct": 320,
                    "counts": [
                      91,
                      183,
                      229,
                      73
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.4305555555555554,
                      "coarse_group_auc": 73.32417052469135,
                      "coarse_hands_feet_auc": 75.52565586419753,
                      "coarse_hands_tongue_auc": 71.12268518518519,
                      "cross_errors_saved": -178,
                      "feet_tongue_direct": 76.04166666666667,
                      "foot_tongue_auc": 89.62673611111111,
                      "full_group_auc": 74.26456404320987,
                      "full_hands_feet_auc": 76.69994212962963,
                      "full_hands_tongue_auc": 71.82918595679013,
                      "group_accuracy": 69.09722222222223,
                      "group_errors": 178,
                      "hand_auc": 86.75250771604938,
                      "hand_pred_pct": 47.56944444444444,
                      "hand_to_other": 96,
                      "left_hits": 64,
                      "nll_group": 0.5847095045941658,
                      "nll_within": 0.4863494630467638,
                      "other_to_hand": 82,
                      "right_hits": 90,
                      "true_hand_direct": 78.81944444444444,
                      "within_auc": 88.18962191358025,
                      "within_blocked": 126,
                      "within_correct": 446,
                      "within_errors_saved": -78
                    },
                    "macro_f1_pct": 55.605222218974326,
                    "minimum_count_errors": 124,
                    "nll": 1.0710589676409294,
                    "pairwise_auc": {
                      "0-1": 0.8675250771604939,
                      "0-2": 0.8360339506172839,
                      "0-3": 0.9507619598765432,
                      "1-2": 0.8127411265432098,
                      "1-3": 0.8641975308641975,
                      "2-3": 0.8962673611111112
                    },
                    "recall_pct": {
                      "0": 44.44444444444444,
                      "1": 62.5,
                      "2": 72.22222222222223,
                      "3": 43.05555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.6098044343857796,
                    "confusion": [
                      [
                        49,
                        43,
                        48,
                        4
                      ],
                      [
                        10,
                        93,
                        38,
                        3
                      ],
                      [
                        8,
                        31,
                        96,
                        9
                      ],
                      [
                        4,
                        49,
                        44,
                        47
                      ]
                    ],
                    "correct": 285,
                    "counts": [
                      71,
                      216,
                      226,
                      63
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.1736111111111111,
                      "coarse_group_auc": 74.91560570987654,
                      "coarse_hands_feet_auc": 78.28173225308642,
                      "coarse_hands_tongue_auc": 71.54947916666667,
                      "cross_errors_saved": -185,
                      "feet_tongue_direct": 72.22222222222223,
                      "foot_tongue_auc": 85.28163580246914,
                      "full_group_auc": 74.91560570987654,
                      "full_hands_feet_auc": 78.28173225308642,
                      "full_hands_tongue_auc": 71.54947916666667,
                      "group_accuracy": 67.88194444444444,
                      "group_errors": 185,
                      "hand_auc": 84.08564814814815,
                      "hand_pred_pct": 49.826388888888886,
                      "hand_to_other": 93,
                      "left_hits": 49,
                      "nll_group": 0.5570692463966158,
                      "nll_within": 0.542660663870679,
                      "other_to_hand": 92,
                      "right_hits": 93,
                      "true_hand_direct": 70.13888888888889,
                      "within_auc": 84.68364197530865,
                      "within_blocked": 125,
                      "within_correct": 410,
                      "within_errors_saved": -106
                    },
                    "macro_f1_pct": 48.63764548167986,
                    "minimum_count_errors": 154,
                    "nll": 1.099729910267295,
                    "pairwise_auc": {
                      "0-1": 0.8408564814814815,
                      "0-2": 0.837866512345679,
                      "0-3": 0.937548225308642,
                      "1-2": 0.8326581790123457,
                      "1-3": 0.8791956018518519,
                      "2-3": 0.8528163580246914
                    },
                    "recall_pct": {
                      "0": 34.02777777777778,
                      "1": 64.58333333333333,
                      "2": 66.66666666666667,
                      "3": 32.638888888888886
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.5506859558796793,
                    "confusion": [
                      [
                        112,
                        13,
                        19,
                        0
                      ],
                      [
                        44,
                        74,
                        19,
                        7
                      ],
                      [
                        35,
                        24,
                        81,
                        4
                      ],
                      [
                        31,
                        27,
                        22,
                        64
                      ]
                    ],
                    "correct": 331,
                    "counts": [
                      222,
                      138,
                      141,
                      75
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 12.5,
                      "coarse_group_auc": 74.06322337962963,
                      "coarse_hands_feet_auc": 75.5979938271605,
                      "coarse_hands_tongue_auc": 72.52845293209876,
                      "cross_errors_saved": -162,
                      "feet_tongue_direct": 80.55555555555556,
                      "foot_tongue_auc": 90.66840277777777,
                      "full_group_auc": 81.05589313271605,
                      "full_hands_feet_auc": 81.71537422839506,
                      "full_hands_tongue_auc": 80.39641203703704,
                      "group_accuracy": 71.875,
                      "group_errors": 162,
                      "hand_auc": 87.80381944444444,
                      "hand_pred_pct": 62.5,
                      "hand_to_other": 45,
                      "left_hits": 112,
                      "nll_group": 0.5510067163798938,
                      "nll_within": 0.4562287433120815,
                      "other_to_hand": 117,
                      "right_hits": 74,
                      "true_hand_direct": 76.38888888888889,
                      "within_auc": 89.23611111111111,
                      "within_blocked": 121,
                      "within_correct": 452,
                      "within_errors_saved": -83
                    },
                    "macro_f1_pct": 57.24351228588215,
                    "minimum_count_errors": 78,
                    "nll": 1.0072354596919755,
                    "pairwise_auc": {
                      "0-1": 0.8780381944444444,
                      "0-2": 0.8569637345679012,
                      "0-3": 0.9415027006172839,
                      "1-2": 0.8559027777777778,
                      "1-3": 0.8742283950617284,
                      "2-3": 0.9066840277777778
                    },
                    "recall_pct": {
                      "0": 77.77777777777777,
                      "1": 51.388888888888886,
                      "2": 56.25,
                      "3": 44.44444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed16-outer4": {
                  "A": {
                    "brier": 0.5596112626054971,
                    "confusion": [
                      [
                        129,
                        13,
                        0,
                        2
                      ],
                      [
                        14,
                        124,
                        0,
                        6
                      ],
                      [
                        41,
                        59,
                        41,
                        3
                      ],
                      [
                        51,
                        63,
                        0,
                        30
                      ]
                    ],
                    "correct": 324,
                    "counts": [
                      235,
                      259,
                      41,
                      41
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 35.763888888888886,
                      "coarse_group_auc": 77.00255594135803,
                      "coarse_hands_feet_auc": 80.53144290123457,
                      "coarse_hands_tongue_auc": 73.47366898148148,
                      "cross_errors_saved": -222,
                      "feet_tongue_direct": 82.98611111111111,
                      "foot_tongue_auc": 92.46238425925925,
                      "full_group_auc": 80.16493055555556,
                      "full_hands_feet_auc": 82.0264274691358,
                      "full_hands_tongue_auc": 78.3034336419753,
                      "group_accuracy": 61.458333333333336,
                      "group_errors": 222,
                      "hand_auc": 96.77372685185185,
                      "hand_pred_pct": 85.76388888888889,
                      "hand_to_other": 8,
                      "left_hits": 129,
                      "nll_group": 0.7696398817150123,
                      "nll_within": 0.31192729426548904,
                      "other_to_hand": 214,
                      "right_hits": 124,
                      "true_hand_direct": 89.58333333333333,
                      "within_auc": 94.61805555555556,
                      "within_blocked": 173,
                      "within_correct": 497,
                      "within_errors_saved": -30
                    },
                    "macro_f1_pct": 51.59227423079666,
                    "minimum_count_errors": 206,
                    "nll": 1.0815671759805012,
                    "pairwise_auc": {
                      "0-1": 0.9677372685185185,
                      "0-2": 0.9364390432098766,
                      "0-3": 0.8813657407407407,
                      "1-2": 0.931664737654321,
                      "1-3": 0.8165509259259259,
                      "2-3": 0.9246238425925926
                    },
                    "recall_pct": {
                      "0": 89.58333333333333,
                      "1": 86.11111111111111,
                      "2": 28.47222222222222,
                      "3": 20.833333333333332
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.6551088343692899,
                    "confusion": [
                      [
                        135,
                        8,
                        0,
                        1
                      ],
                      [
                        25,
                        116,
                        1,
                        2
                      ],
                      [
                        73,
                        52,
                        18,
                        1
                      ],
                      [
                        78,
                        60,
                        0,
                        6
                      ]
                    ],
                    "correct": 275,
                    "counts": [
                      311,
                      236,
                      19,
                      10
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 44.96527777777778,
                      "coarse_group_auc": 79.35715663580247,
                      "coarse_hands_feet_auc": 85.01157407407408,
                      "coarse_hands_tongue_auc": 73.70273919753086,
                      "cross_errors_saved": -267,
                      "feet_tongue_direct": 80.20833333333333,
                      "foot_tongue_auc": 90.6298225308642,
                      "full_group_auc": 79.35715663580247,
                      "full_hands_feet_auc": 85.01157407407408,
                      "full_hands_tongue_auc": 73.70273919753086,
                      "group_accuracy": 53.645833333333336,
                      "group_errors": 267,
                      "hand_auc": 95.36072530864197,
                      "hand_pred_pct": 94.96527777777777,
                      "hand_to_other": 4,
                      "left_hits": 135,
                      "nll_group": 0.903904143013309,
                      "nll_within": 0.387165678978316,
                      "other_to_hand": 263,
                      "right_hits": 116,
                      "true_hand_direct": 88.19444444444444,
                      "within_auc": 92.99527391975309,
                      "within_blocked": 210,
                      "within_correct": 485,
                      "within_errors_saved": -34
                    },
                    "macro_f1_pct": 37.56784707059167,
                    "minimum_count_errors": 259,
                    "nll": 1.2910698219916248,
                    "pairwise_auc": {
                      "0-1": 0.9536072530864198,
                      "0-2": 0.9410686728395061,
                      "0-3": 0.8221932870370371,
                      "1-2": 0.9116512345679012,
                      "1-3": 0.7941743827160493,
                      "2-3": 0.906298225308642
                    },
                    "recall_pct": {
                      "0": 93.75,
                      "1": 80.55555555555556,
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
                  "S": {
                    "brier": 0.5844374225662133,
                    "confusion": [
                      [
                        133,
                        8,
                        1,
                        2
                      ],
                      [
                        8,
                        126,
                        1,
                        9
                      ],
                      [
                        41,
                        60,
                        38,
                        5
                      ],
                      [
                        51,
                        60,
                        0,
                        33
                      ]
                    ],
                    "correct": 330,
                    "counts": [
                      233,
                      254,
                      40,
                      49
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 34.548611111111114,
                      "coarse_group_auc": 71.70259452160494,
                      "coarse_hands_feet_auc": 76.09953703703704,
                      "coarse_hands_tongue_auc": 67.30565200617283,
                      "cross_errors_saved": -225,
                      "feet_tongue_direct": 83.33333333333333,
                      "foot_tongue_auc": 91.43036265432099,
                      "full_group_auc": 77.15567129629629,
                      "full_hands_feet_auc": 78.45052083333333,
                      "full_hands_tongue_auc": 75.86082175925925,
                      "group_accuracy": 60.9375,
                      "group_errors": 225,
                      "hand_auc": 97.55497685185185,
                      "hand_pred_pct": 84.54861111111111,
                      "hand_to_other": 13,
                      "left_hits": 133,
                      "nll_group": 0.8236465403407519,
                      "nll_within": 0.310947166653515,
                      "other_to_hand": 212,
                      "right_hits": 126,
                      "true_hand_direct": 92.36111111111111,
                      "within_auc": 94.49266975308642,
                      "within_blocked": 176,
                      "within_correct": 506,
                      "within_errors_saved": -21
                    },
                    "macro_f1_pct": 52.34371277752212,
                    "minimum_count_errors": 199,
                    "nll": 1.134593706994267,
                    "pairwise_auc": {
                      "0-1": 0.9755497685185185,
                      "0-2": 0.9302662037037037,
                      "0-3": 0.8688271604938271,
                      "1-2": 0.9171489197530864,
                      "1-3": 0.7907503858024691,
                      "2-3": 0.9143036265432098
                    },
                    "recall_pct": {
                      "0": 92.36111111111111,
                      "1": 87.5,
                      "2": 26.38888888888889,
                      "3": 22.916666666666668
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed16-outer5": {
                  "A": {
                    "brier": 0.7649123055847138,
                    "confusion": [
                      [
                        47,
                        7,
                        34,
                        56
                      ],
                      [
                        5,
                        30,
                        55,
                        54
                      ],
                      [
                        7,
                        3,
                        100,
                        34
                      ],
                      [
                        6,
                        4,
                        18,
                        116
                      ]
                    ],
                    "correct": 293,
                    "counts": [
                      65,
                      44,
                      207,
                      260
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 31.07638888888889,
                      "coarse_group_auc": 76.30087770061728,
                      "coarse_hands_feet_auc": 79.35715663580247,
                      "coarse_hands_tongue_auc": 73.2445987654321,
                      "cross_errors_saved": -219,
                      "feet_tongue_direct": 78.81944444444444,
                      "foot_tongue_auc": 85.01639660493827,
                      "full_group_auc": 78.19492669753086,
                      "full_hands_feet_auc": 79.58140432098766,
                      "full_hands_tongue_auc": 76.80844907407408,
                      "group_accuracy": 61.979166666666664,
                      "group_errors": 219,
                      "hand_auc": 91.29050925925925,
                      "hand_pred_pct": 18.92361111111111,
                      "hand_to_other": 199,
                      "left_hits": 47,
                      "nll_group": 1.4915903329672116,
                      "nll_within": 0.5855294704994762,
                      "other_to_hand": 20,
                      "right_hits": 30,
                      "true_hand_direct": 82.98611111111111,
                      "within_auc": 88.15345293209876,
                      "within_blocked": 173,
                      "within_correct": 466,
                      "within_errors_saved": -64
                    },
                    "macro_f1_pct": 47.82419243158991,
                    "minimum_count_errors": 179,
                    "nll": 2.077119803466688,
                    "pairwise_auc": {
                      "0-1": 0.9129050925925926,
                      "0-2": 0.8777970679012346,
                      "0-3": 0.8563368055555556,
                      "1-2": 0.8356481481481481,
                      "1-3": 0.8216628086419753,
                      "2-3": 0.8501639660493827
                    },
                    "recall_pct": {
                      "0": 32.638888888888886,
                      "1": 20.833333333333332,
                      "2": 69.44444444444444,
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
                    "brier": 0.8415798748018337,
                    "confusion": [
                      [
                        35,
                        6,
                        44,
                        59
                      ],
                      [
                        7,
                        18,
                        58,
                        61
                      ],
                      [
                        4,
                        2,
                        100,
                        38
                      ],
                      [
                        9,
                        2,
                        28,
                        105
                      ]
                    ],
                    "correct": 258,
                    "counts": [
                      55,
                      28,
                      230,
                      263
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 35.59027777777778,
                      "coarse_group_auc": 76.90128279320987,
                      "coarse_hands_feet_auc": 78.56143904320987,
                      "coarse_hands_tongue_auc": 75.24112654320987,
                      "cross_errors_saved": -239,
                      "feet_tongue_direct": 75.69444444444444,
                      "foot_tongue_auc": 82.08429783950618,
                      "full_group_auc": 76.90128279320987,
                      "full_hands_feet_auc": 78.56143904320987,
                      "full_hands_tongue_auc": 75.24112654320987,
                      "group_accuracy": 58.50694444444444,
                      "group_errors": 239,
                      "hand_auc": 85.86033950617283,
                      "hand_pred_pct": 14.409722222222221,
                      "hand_to_other": 222,
                      "left_hits": 35,
                      "nll_group": 1.535339416917527,
                      "nll_within": 0.6387768266193112,
                      "other_to_hand": 17,
                      "right_hits": 18,
                      "true_hand_direct": 79.51388888888889,
                      "within_auc": 83.9723186728395,
                      "within_blocked": 189,
                      "within_correct": 447,
                      "within_errors_saved": -79
                    },
                    "macro_f1_pct": 40.29477484526327,
                    "minimum_count_errors": 205,
                    "nll": 2.1741162435368384,
                    "pairwise_auc": {
                      "0-1": 0.8586033950617284,
                      "0-2": 0.8686342592592593,
                      "0-3": 0.8354552469135802,
                      "1-2": 0.8116801697530864,
                      "1-3": 0.7942708333333334,
                      "2-3": 0.8208429783950617
                    },
                    "recall_pct": {
                      "0": 24.305555555555557,
                      "1": 12.5,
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
                  "S": {
                    "brier": 0.8327512705475577,
                    "confusion": [
                      [
                        36,
                        7,
                        21,
                        80
                      ],
                      [
                        3,
                        33,
                        35,
                        73
                      ],
                      [
                        3,
                        6,
                        80,
                        55
                      ],
                      [
                        3,
                        4,
                        9,
                        128
                      ]
                    ],
                    "correct": 277,
                    "counts": [
                      45,
                      50,
                      145,
                      336
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 33.50694444444444,
                      "coarse_group_auc": 75.35807291666667,
                      "coarse_hands_feet_auc": 76.7626350308642,
                      "coarse_hands_tongue_auc": 73.95351080246914,
                      "cross_errors_saved": -225,
                      "feet_tongue_direct": 76.04166666666667,
                      "foot_tongue_auc": 86.95023148148148,
                      "full_group_auc": 77.42091049382717,
                      "full_hands_feet_auc": 74.74199459876543,
                      "full_hands_tongue_auc": 80.09982638888889,
                      "group_accuracy": 60.9375,
                      "group_errors": 225,
                      "hand_auc": 92.08622685185185,
                      "hand_pred_pct": 16.493055555555557,
                      "hand_to_other": 209,
                      "left_hits": 36,
                      "nll_group": 1.7101127286846056,
                      "nll_within": 0.6351950115269926,
                      "other_to_hand": 16,
                      "right_hits": 33,
                      "true_hand_direct": 83.68055555555556,
                      "within_auc": 89.51822916666667,
                      "within_blocked": 183,
                      "within_correct": 460,
                      "within_errors_saved": -74
                    },
                    "macro_f1_pct": 45.2031279461451,
                    "minimum_count_errors": 193,
                    "nll": 2.3453077402115983,
                    "pairwise_auc": {
                      "0-1": 0.9208622685185185,
                      "0-2": 0.8796296296296297,
                      "0-3": 0.8770254629629629,
                      "1-2": 0.8158275462962963,
                      "1-3": 0.8340567129629629,
                      "2-3": 0.8695023148148148
                    },
                    "recall_pct": {
                      "0": 25.0,
                      "1": 22.916666666666668,
                      "2": 55.55555555555556,
                      "3": 88.88888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed16-outer6": {
                  "A": {
                    "brier": 0.3834898669100176,
                    "confusion": [
                      [
                        117,
                        7,
                        13,
                        7
                      ],
                      [
                        17,
                        100,
                        11,
                        16
                      ],
                      [
                        32,
                        7,
                        99,
                        6
                      ],
                      [
                        21,
                        15,
                        6,
                        102
                      ]
                    ],
                    "correct": 418,
                    "counts": [
                      187,
                      129,
                      129,
                      131
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.861111111111111,
                      "coarse_group_auc": 84.70052083333333,
                      "coarse_hands_feet_auc": 83.81558641975309,
                      "coarse_hands_tongue_auc": 85.58545524691358,
                      "cross_errors_saved": -122,
                      "feet_tongue_direct": 90.625,
                      "foot_tongue_auc": 96.8701774691358,
                      "full_group_auc": 86.35344328703704,
                      "full_hands_feet_auc": 85.83140432098766,
                      "full_hands_tongue_auc": 86.87548225308642,
                      "group_accuracy": 78.81944444444444,
                      "group_errors": 122,
                      "hand_auc": 96.4795524691358,
                      "hand_pred_pct": 54.861111111111114,
                      "hand_to_other": 47,
                      "left_hits": 117,
                      "nll_group": 0.462065541059137,
                      "nll_within": 0.24433645471976315,
                      "other_to_hand": 75,
                      "right_hits": 100,
                      "true_hand_direct": 88.19444444444444,
                      "within_auc": 96.6748649691358,
                      "within_blocked": 97,
                      "within_correct": 515,
                      "within_errors_saved": -36
                    },
                    "macro_f1_pct": 72.66605700442558,
                    "minimum_count_errors": 43,
                    "nll": 0.7064019957789002,
                    "pairwise_auc": {
                      "0-1": 0.964795524691358,
                      "0-2": 0.9144965277777778,
                      "0-3": 0.9536072530864198,
                      "1-2": 0.9529803240740741,
                      "1-3": 0.9175829475308642,
                      "2-3": 0.968701774691358
                    },
                    "recall_pct": {
                      "0": 81.25,
                      "1": 69.44444444444444,
                      "2": 68.75,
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
                    "brier": 0.43890505087981035,
                    "confusion": [
                      [
                        122,
                        4,
                        13,
                        5
                      ],
                      [
                        25,
                        97,
                        7,
                        15
                      ],
                      [
                        37,
                        16,
                        84,
                        7
                      ],
                      [
                        23,
                        25,
                        7,
                        89
                      ]
                    ],
                    "correct": 392,
                    "counts": [
                      207,
                      142,
                      111,
                      116
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 10.590277777777779,
                      "coarse_group_auc": 84.95490933641975,
                      "coarse_hands_feet_auc": 83.81317515432099,
                      "coarse_hands_tongue_auc": 86.09664351851852,
                      "cross_errors_saved": -141,
                      "feet_tongue_direct": 89.58333333333333,
                      "foot_tongue_auc": 94.95081018518519,
                      "full_group_auc": 84.95490933641975,
                      "full_hands_feet_auc": 83.81317515432099,
                      "full_hands_tongue_auc": 86.09664351851852,
                      "group_accuracy": 75.52083333333333,
                      "group_errors": 141,
                      "hand_auc": 94.93152006172839,
                      "hand_pred_pct": 60.59027777777778,
                      "hand_to_other": 40,
                      "left_hits": 122,
                      "nll_group": 0.49880249832613655,
                      "nll_within": 0.31545835298473235,
                      "other_to_hand": 101,
                      "right_hits": 97,
                      "true_hand_direct": 85.41666666666667,
                      "within_auc": 94.94116512345678,
                      "within_blocked": 112,
                      "within_correct": 504,
                      "within_errors_saved": -43
                    },
                    "macro_f1_pct": 67.92293218763807,
                    "minimum_count_errors": 63,
                    "nll": 0.8142608513108689,
                    "pairwise_auc": {
                      "0-1": 0.9493152006172839,
                      "0-2": 0.8991608796296297,
                      "0-3": 0.9398630401234568,
                      "1-2": 0.9494116512345679,
                      "1-3": 0.8996431327160493,
                      "2-3": 0.9495081018518519
                    },
                    "recall_pct": {
                      "0": 84.72222222222223,
                      "1": 67.36111111111111,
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
                  "S": {
                    "brier": 0.40096466254695595,
                    "confusion": [
                      [
                        103,
                        12,
                        20,
                        9
                      ],
                      [
                        10,
                        104,
                        11,
                        19
                      ],
                      [
                        23,
                        8,
                        106,
                        7
                      ],
                      [
                        17,
                        18,
                        7,
                        102
                      ]
                    ],
                    "correct": 415,
                    "counts": [
                      153,
                      142,
                      144,
                      137
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.2152777777777777,
                      "coarse_group_auc": 80.84611304012346,
                      "coarse_hands_feet_auc": 81.13425925925925,
                      "coarse_hands_tongue_auc": 80.55796682098766,
                      "cross_errors_saved": -125,
                      "feet_tongue_direct": 90.27777777777777,
                      "foot_tongue_auc": 97.11612654320987,
                      "full_group_auc": 84.24840856481481,
                      "full_hands_feet_auc": 83.93614969135803,
                      "full_hands_tongue_auc": 84.56066743827161,
                      "group_accuracy": 78.29861111111111,
                      "group_errors": 125,
                      "hand_auc": 95.92496141975309,
                      "hand_pred_pct": 51.21527777777778,
                      "hand_to_other": 59,
                      "left_hits": 103,
                      "nll_group": 0.4895021593842931,
                      "nll_within": 0.24240277287052456,
                      "other_to_hand": 66,
                      "right_hits": 104,
                      "true_hand_direct": 86.11111111111111,
                      "within_auc": 96.52054398148148,
                      "within_blocked": 93,
                      "within_correct": 508,
                      "within_errors_saved": -36
                    },
                    "macro_f1_pct": 72.07412949183411,
                    "minimum_count_errors": 9,
                    "nll": 0.7319049322548177,
                    "pairwise_auc": {
                      "0-1": 0.9592496141975309,
                      "0-2": 0.9017168209876543,
                      "0-3": 0.9428530092592593,
                      "1-2": 0.9391878858024691,
                      "1-3": 0.9085648148148148,
                      "2-3": 0.9711612654320988
                    },
                    "recall_pct": {
                      "0": 71.52777777777777,
                      "1": 72.22222222222223,
                      "2": 73.61111111111111,
                      "3": 70.83333333333333
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed16-outer7": {
                  "A": {
                    "brier": 0.3980815131624277,
                    "confusion": [
                      [
                        100,
                        4,
                        15,
                        25
                      ],
                      [
                        0,
                        105,
                        11,
                        28
                      ],
                      [
                        16,
                        26,
                        72,
                        30
                      ],
                      [
                        1,
                        3,
                        9,
                        131
                      ]
                    ],
                    "correct": 408,
                    "counts": [
                      117,
                      138,
                      107,
                      214
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.729166666666667,
                      "coarse_group_auc": 88.40181327160494,
                      "coarse_hands_feet_auc": 81.32716049382717,
                      "coarse_hands_tongue_auc": 95.47646604938272,
                      "cross_errors_saved": -125,
                      "feet_tongue_direct": 82.98611111111111,
                      "foot_tongue_auc": 93.29668209876543,
                      "full_group_auc": 88.49946952160494,
                      "full_hands_feet_auc": 80.52662037037037,
                      "full_hands_tongue_auc": 96.4723186728395,
                      "group_accuracy": 78.29861111111111,
                      "group_errors": 125,
                      "hand_auc": 98.6304012345679,
                      "hand_pred_pct": 44.270833333333336,
                      "hand_to_other": 79,
                      "left_hits": 100,
                      "nll_group": 0.458020447275206,
                      "nll_within": 0.2903157697085495,
                      "other_to_hand": 46,
                      "right_hits": 105,
                      "true_hand_direct": 94.09722222222223,
                      "within_auc": 95.96354166666667,
                      "within_blocked": 102,
                      "within_correct": 510,
                      "within_errors_saved": -43
                    },
                    "macro_f1_pct": 70.41282826674767,
                    "minimum_count_errors": 70,
                    "nll": 0.7483362169837554,
                    "pairwise_auc": {
                      "0-1": 0.986304012345679,
                      "0-2": 0.9165219907407407,
                      "0-3": 0.9757426697530864,
                      "1-2": 0.9296875,
                      "1-3": 0.9680266203703703,
                      "2-3": 0.9329668209876543
                    },
                    "recall_pct": {
                      "0": 69.44444444444444,
                      "1": 72.91666666666667,
                      "2": 50.0,
                      "3": 90.97222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.41376226374932,
                    "confusion": [
                      [
                        87,
                        11,
                        15,
                        31
                      ],
                      [
                        2,
                        116,
                        4,
                        22
                      ],
                      [
                        11,
                        32,
                        67,
                        34
                      ],
                      [
                        1,
                        8,
                        10,
                        125
                      ]
                    ],
                    "correct": 395,
                    "counts": [
                      101,
                      167,
                      96,
                      212
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.4722222222222223,
                      "coarse_group_auc": 88.0738811728395,
                      "coarse_hands_feet_auc": 81.12943672839506,
                      "coarse_hands_tongue_auc": 95.01832561728395,
                      "cross_errors_saved": -124,
                      "feet_tongue_direct": 79.86111111111111,
                      "foot_tongue_auc": 93.1520061728395,
                      "full_group_auc": 88.0738811728395,
                      "full_hands_feet_auc": 81.12943672839506,
                      "full_hands_tongue_auc": 95.01832561728395,
                      "group_accuracy": 78.47222222222223,
                      "group_errors": 124,
                      "hand_auc": 97.21739969135803,
                      "hand_pred_pct": 46.52777777777778,
                      "hand_to_other": 72,
                      "left_hits": 87,
                      "nll_group": 0.4362780182201547,
                      "nll_within": 0.34286860121084656,
                      "other_to_hand": 52,
                      "right_hits": 116,
                      "true_hand_direct": 89.93055555555556,
                      "within_auc": 95.18470293209876,
                      "within_blocked": 94,
                      "within_correct": 489,
                      "within_errors_saved": -57
                    },
                    "macro_f1_pct": 67.91913283431802,
                    "minimum_count_errors": 91,
                    "nll": 0.7791466194310013,
                    "pairwise_auc": {
                      "0-1": 0.9721739969135802,
                      "0-2": 0.9143036265432098,
                      "0-3": 0.9719810956790124,
                      "1-2": 0.9328703703703703,
                      "1-3": 0.9625289351851852,
                      "2-3": 0.9315200617283951
                    },
                    "recall_pct": {
                      "0": 60.416666666666664,
                      "1": 80.55555555555556,
                      "2": 46.52777777777778,
                      "3": 86.80555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.43948515145218564,
                    "confusion": [
                      [
                        94,
                        8,
                        15,
                        27
                      ],
                      [
                        1,
                        107,
                        10,
                        26
                      ],
                      [
                        17,
                        27,
                        70,
                        30
                      ],
                      [
                        0,
                        7,
                        15,
                        122
                      ]
                    ],
                    "correct": 393,
                    "counts": [
                      112,
                      149,
                      110,
                      205
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.6875,
                      "coarse_group_auc": 86.32209683641975,
                      "coarse_hands_feet_auc": 79.39091435185185,
                      "coarse_hands_tongue_auc": 93.25327932098766,
                      "cross_errors_saved": -129,
                      "feet_tongue_direct": 78.81944444444444,
                      "foot_tongue_auc": 89.61226851851852,
                      "full_group_auc": 86.88753858024691,
                      "full_hands_feet_auc": 78.21421682098766,
                      "full_hands_tongue_auc": 95.56086033950618,
                      "group_accuracy": 77.60416666666667,
                      "group_errors": 129,
                      "hand_auc": 98.12885802469135,
                      "hand_pred_pct": 45.3125,
                      "hand_to_other": 78,
                      "left_hits": 94,
                      "nll_group": 0.48032932858011346,
                      "nll_within": 0.3513629601525065,
                      "other_to_hand": 51,
                      "right_hits": 107,
                      "true_hand_direct": 93.05555555555556,
                      "within_auc": 93.87056327160494,
                      "within_blocked": 102,
                      "within_correct": 495,
                      "within_errors_saved": -54
                    },
                    "macro_f1_pct": 67.87679825323742,
                    "minimum_count_errors": 66,
                    "nll": 0.8316922887326199,
                    "pairwise_auc": {
                      "0-1": 0.9812885802469136,
                      "0-2": 0.9100597993827161,
                      "0-3": 0.9779128086419753,
                      "1-2": 0.9049479166666666,
                      "1-3": 0.9597318672839507,
                      "2-3": 0.8961226851851852
                    },
                    "recall_pct": {
                      "0": 65.27777777777777,
                      "1": 74.30555555555556,
                      "2": 48.611111111111114,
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
                "seed16-outer8": {
                  "A": {
                    "brier": 0.6159275679177942,
                    "confusion": [
                      [
                        72,
                        63,
                        8,
                        1
                      ],
                      [
                        2,
                        103,
                        33,
                        6
                      ],
                      [
                        8,
                        29,
                        92,
                        15
                      ],
                      [
                        5,
                        10,
                        37,
                        92
                      ]
                    ],
                    "correct": 359,
                    "counts": [
                      87,
                      205,
                      170,
                      114
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.6944444444444444,
                      "coarse_group_auc": 87.96778549382717,
                      "coarse_hands_feet_auc": 82.16628086419753,
                      "coarse_hands_tongue_auc": 93.76929012345678,
                      "cross_errors_saved": -100,
                      "feet_tongue_direct": 77.43055555555556,
                      "foot_tongue_auc": 87.43730709876543,
                      "full_group_auc": 88.11728395061728,
                      "full_hands_feet_auc": 83.79629629629629,
                      "full_hands_tongue_auc": 92.43827160493827,
                      "group_accuracy": 82.63888888888889,
                      "group_errors": 100,
                      "hand_auc": 89.4386574074074,
                      "hand_pred_pct": 50.69444444444444,
                      "hand_to_other": 48,
                      "left_hits": 72,
                      "nll_group": 0.6905795671532184,
                      "nll_within": 0.8341469175677223,
                      "other_to_hand": 52,
                      "right_hits": 103,
                      "true_hand_direct": 72.91666666666667,
                      "within_auc": 88.43798225308642,
                      "within_blocked": 74,
                      "within_correct": 433,
                      "within_errors_saved": -117
                    },
                    "macro_f1_pct": 62.820001468823094,
                    "minimum_count_errors": 87,
                    "nll": 1.524726484720941,
                    "pairwise_auc": {
                      "0-1": 0.8943865740740741,
                      "0-2": 0.9506172839506173,
                      "0-3": 0.9932484567901234,
                      "1-2": 0.8015046296296297,
                      "1-3": 0.9346547067901234,
                      "2-3": 0.8743730709876543
                    },
                    "recall_pct": {
                      "0": 50.0,
                      "1": 71.52777777777777,
                      "2": 63.888888888888886,
                      "3": 63.888888888888886
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.6158627319489167,
                    "confusion": [
                      [
                        76,
                        58,
                        8,
                        2
                      ],
                      [
                        2,
                        82,
                        47,
                        13
                      ],
                      [
                        8,
                        24,
                        80,
                        32
                      ],
                      [
                        3,
                        5,
                        33,
                        103
                      ]
                    ],
                    "correct": 341,
                    "counts": [
                      89,
                      169,
                      168,
                      150
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.208333333333333,
                      "coarse_group_auc": 87.7073688271605,
                      "coarse_hands_feet_auc": 82.32301311728395,
                      "coarse_hands_tongue_auc": 93.09172453703704,
                      "cross_errors_saved": -110,
                      "feet_tongue_direct": 73.61111111111111,
                      "foot_tongue_auc": 81.88657407407408,
                      "full_group_auc": 87.7073688271605,
                      "full_hands_feet_auc": 82.32301311728395,
                      "full_hands_tongue_auc": 93.09172453703704,
                      "group_accuracy": 80.90277777777777,
                      "group_errors": 110,
                      "hand_auc": 90.64429012345678,
                      "hand_pred_pct": 44.791666666666664,
                      "hand_to_other": 70,
                      "left_hits": 76,
                      "nll_group": 0.6921895456881989,
                      "nll_within": 0.6958098979252603,
                      "other_to_hand": 40,
                      "right_hits": 82,
                      "true_hand_direct": 74.65277777777777,
                      "within_auc": 86.26543209876543,
                      "within_blocked": 86,
                      "within_correct": 427,
                      "within_errors_saved": -125
                    },
                    "macro_f1_pct": 59.74557403231672,
                    "minimum_count_errors": 55,
                    "nll": 1.387999443613459,
                    "pairwise_auc": {
                      "0-1": 0.9064429012345679,
                      "0-2": 0.9520158179012346,
                      "0-3": 0.9951292438271605,
                      "1-2": 0.7864583333333334,
                      "1-3": 0.9306037808641975,
                      "2-3": 0.8188657407407407
                    },
                    "recall_pct": {
                      "0": 52.77777777777778,
                      "1": 56.94444444444444,
                      "2": 55.55555555555556,
                      "3": 71.52777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.5900554232975379,
                    "confusion": [
                      [
                        82,
                        50,
                        11,
                        1
                      ],
                      [
                        1,
                        94,
                        38,
                        11
                      ],
                      [
                        9,
                        26,
                        96,
                        13
                      ],
                      [
                        8,
                        7,
                        42,
                        87
                      ]
                    ],
                    "correct": 359,
                    "counts": [
                      100,
                      177,
                      187,
                      112
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.9097222222222223,
                      "coarse_group_auc": 88.24387538580247,
                      "coarse_hands_feet_auc": 82.59307484567901,
                      "coarse_hands_tongue_auc": 93.89467592592592,
                      "cross_errors_saved": -111,
                      "feet_tongue_direct": 76.38888888888889,
                      "foot_tongue_auc": 87.64467592592592,
                      "full_group_auc": 88.17394868827161,
                      "full_hands_feet_auc": 84.48350694444444,
                      "full_hands_tongue_auc": 91.86439043209876,
                      "group_accuracy": 80.72916666666667,
                      "group_errors": 111,
                      "hand_auc": 89.6460262345679,
                      "hand_pred_pct": 48.09027777777778,
                      "hand_to_other": 61,
                      "left_hits": 82,
                      "nll_group": 0.69951754685905,
                      "nll_within": 0.7716278782715023,
                      "other_to_hand": 50,
                      "right_hits": 94,
                      "true_hand_direct": 76.73611111111111,
                      "within_auc": 88.64535108024691,
                      "within_blocked": 82,
                      "within_correct": 441,
                      "within_errors_saved": -106
                    },
                    "macro_f1_pct": 62.938721310829315,
                    "minimum_count_errors": 76,
                    "nll": 1.471145425130552,
                    "pairwise_auc": {
                      "0-1": 0.896460262345679,
                      "0-2": 0.9478202160493827,
                      "0-3": 0.9869791666666666,
                      "1-2": 0.8217592592592593,
                      "1-3": 0.9279513888888888,
                      "2-3": 0.8764467592592593
                    },
                    "recall_pct": {
                      "0": 56.94444444444444,
                      "1": 65.27777777777777,
                      "2": 66.66666666666667,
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
                "seed17-outer0": {
                  "A": {
                    "brier": 0.5246551598544342,
                    "confusion": [
                      [
                        76,
                        14,
                        37,
                        17
                      ],
                      [
                        33,
                        88,
                        17,
                        6
                      ],
                      [
                        1,
                        10,
                        116,
                        17
                      ],
                      [
                        6,
                        3,
                        58,
                        77
                      ]
                    ],
                    "correct": 357,
                    "counts": [
                      116,
                      115,
                      228,
                      117
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 9.895833333333334,
                      "coarse_group_auc": 94.16112075617283,
                      "coarse_hands_feet_auc": 94.39621913580247,
                      "coarse_hands_tongue_auc": 93.92602237654322,
                      "cross_errors_saved": -97,
                      "feet_tongue_direct": 71.18055555555556,
                      "foot_tongue_auc": 81.20177469135803,
                      "full_group_auc": 93.06761188271605,
                      "full_hands_feet_auc": 92.94222608024691,
                      "full_hands_tongue_auc": 93.19299768518519,
                      "group_accuracy": 83.15972222222223,
                      "group_errors": 97,
                      "hand_auc": 84.86689814814815,
                      "hand_pred_pct": 40.104166666666664,
                      "hand_to_other": 77,
                      "left_hits": 76,
                      "nll_group": 0.35258217576376893,
                      "nll_within": 0.6213238834107874,
                      "other_to_hand": 20,
                      "right_hits": 88,
                      "true_hand_direct": 75.34722222222223,
                      "within_auc": 83.03433641975309,
                      "within_blocked": 65,
                      "within_correct": 422,
                      "within_errors_saved": -122
                    },
                    "macro_f1_pct": 61.946157307670106,
                    "minimum_count_errors": 84,
                    "nll": 0.9739060591745563,
                    "pairwise_auc": {
                      "0-1": 0.8486689814814815,
                      "0-2": 0.9469039351851852,
                      "0-3": 0.9282889660493827,
                      "1-2": 0.9597318672839507,
                      "1-3": 0.9496527777777778,
                      "2-3": 0.8120177469135802
                    },
                    "recall_pct": {
                      "0": 52.77777777777778,
                      "1": 61.111111111111114,
                      "2": 80.55555555555556,
                      "3": 53.47222222222222
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.4938843174927712,
                    "confusion": [
                      [
                        99,
                        22,
                        15,
                        8
                      ],
                      [
                        42,
                        93,
                        4,
                        5
                      ],
                      [
                        13,
                        8,
                        95,
                        28
                      ],
                      [
                        10,
                        2,
                        46,
                        86
                      ]
                    ],
                    "correct": 373,
                    "counts": [
                      164,
                      125,
                      160,
                      127
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.1736111111111111,
                      "coarse_group_auc": 94.81336805555556,
                      "coarse_hands_feet_auc": 94.61323302469135,
                      "coarse_hands_tongue_auc": 95.01350308641975,
                      "cross_errors_saved": -65,
                      "feet_tongue_direct": 71.52777777777777,
                      "foot_tongue_auc": 79.69714506172839,
                      "full_group_auc": 94.81336805555556,
                      "full_hands_feet_auc": 94.61323302469135,
                      "full_hands_tongue_auc": 95.01350308641975,
                      "group_accuracy": 88.71527777777777,
                      "group_errors": 65,
                      "hand_auc": 82.08912037037037,
                      "hand_pred_pct": 50.173611111111114,
                      "hand_to_other": 32,
                      "left_hits": 99,
                      "nll_group": 0.3238846992847543,
                      "nll_within": 0.5930522469975789,
                      "other_to_hand": 33,
                      "right_hits": 93,
                      "true_hand_direct": 74.30555555555556,
                      "within_auc": 80.89313271604938,
                      "within_blocked": 47,
                      "within_correct": 420,
                      "within_errors_saved": -138
                    },
                    "macro_f1_pct": 64.84983259617513,
                    "minimum_count_errors": 36,
                    "nll": 0.9169369462823332,
                    "pairwise_auc": {
                      "0-1": 0.8208912037037037,
                      "0-2": 0.9413097993827161,
                      "0-3": 0.921923225308642,
                      "1-2": 0.9639274691358025,
                      "1-3": 0.9607928240740741,
                      "2-3": 0.7969714506172839
                    },
                    "recall_pct": {
                      "0": 68.75,
                      "1": 64.58333333333333,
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
                  "S": {
                    "brier": 0.44575630188880705,
                    "confusion": [
                      [
                        82,
                        21,
                        23,
                        18
                      ],
                      [
                        23,
                        106,
                        8,
                        7
                      ],
                      [
                        4,
                        10,
                        111,
                        19
                      ],
                      [
                        5,
                        3,
                        44,
                        92
                      ]
                    ],
                    "correct": 391,
                    "counts": [
                      114,
                      140,
                      186,
                      136
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.902777777777778,
                      "coarse_group_auc": 95.41739004629629,
                      "coarse_hands_feet_auc": 94.68315972222223,
                      "coarse_hands_tongue_auc": 96.15162037037037,
                      "cross_errors_saved": -78,
                      "feet_tongue_direct": 74.65277777777777,
                      "foot_tongue_auc": 85.13213734567901,
                      "full_group_auc": 94.76996527777777,
                      "full_hands_feet_auc": 93.81510416666667,
                      "full_hands_tongue_auc": 95.72482638888889,
                      "group_accuracy": 86.45833333333333,
                      "group_errors": 78,
                      "hand_auc": 85.79764660493827,
                      "hand_pred_pct": 44.09722222222222,
                      "hand_to_other": 56,
                      "left_hits": 82,
                      "nll_group": 0.2992907075643881,
                      "nll_within": 0.5345507857978169,
                      "other_to_hand": 22,
                      "right_hits": 106,
                      "true_hand_direct": 78.125,
                      "within_auc": 85.46489197530865,
                      "within_blocked": 49,
                      "within_correct": 440,
                      "within_errors_saved": -107
                    },
                    "macro_f1_pct": 67.80019794595621,
                    "minimum_count_errors": 42,
                    "nll": 0.833841493362205,
                    "pairwise_auc": {
                      "0-1": 0.8579764660493827,
                      "0-2": 0.9575135030864198,
                      "0-3": 0.9425636574074074,
                      "1-2": 0.9702932098765432,
                      "1-3": 0.9683159722222222,
                      "2-3": 0.8513213734567902
                    },
                    "recall_pct": {
                      "0": 56.94444444444444,
                      "1": 73.61111111111111,
                      "2": 77.08333333333333,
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
                "seed17-outer1": {
                  "A": {
                    "brier": 0.6269838840769144,
                    "confusion": [
                      [
                        35,
                        21,
                        48,
                        40
                      ],
                      [
                        7,
                        77,
                        31,
                        29
                      ],
                      [
                        5,
                        20,
                        91,
                        28
                      ],
                      [
                        1,
                        30,
                        20,
                        93
                      ]
                    ],
                    "correct": 296,
                    "counts": [
                      48,
                      148,
                      190,
                      190
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 15.972222222222221,
                      "coarse_group_auc": 67.87712191358025,
                      "coarse_hands_feet_auc": 74.31037808641975,
                      "coarse_hands_tongue_auc": 61.44386574074074,
                      "cross_errors_saved": -204,
                      "feet_tongue_direct": 77.43055555555556,
                      "foot_tongue_auc": 86.23167438271605,
                      "full_group_auc": 70.60185185185185,
                      "full_hands_feet_auc": 74.10059799382717,
                      "full_hands_tongue_auc": 67.10310570987654,
                      "group_accuracy": 64.58333333333333,
                      "group_errors": 204,
                      "hand_auc": 83.17418981481481,
                      "hand_pred_pct": 34.02777777777778,
                      "hand_to_other": 148,
                      "left_hits": 35,
                      "nll_group": 0.6677643971154813,
                      "nll_within": 0.5225325674852255,
                      "other_to_hand": 56,
                      "right_hits": 77,
                      "true_hand_direct": 71.52777777777777,
                      "within_auc": 84.70293209876543,
                      "within_blocked": 133,
                      "within_correct": 429,
                      "within_errors_saved": -76
                    },
                    "macro_f1_pct": 49.84442501982337,
                    "minimum_count_errors": 96,
                    "nll": 1.1902969646007067,
                    "pairwise_auc": {
                      "0-1": 0.8317418981481481,
                      "0-2": 0.7666859567901234,
                      "0-3": 0.8503086419753086,
                      "1-2": 0.8254726080246914,
                      "1-3": 0.7932098765432098,
                      "2-3": 0.8623167438271605
                    },
                    "recall_pct": {
                      "0": 24.305555555555557,
                      "1": 53.47222222222222,
                      "2": 63.19444444444444,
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
                    "brier": 0.6592497518719456,
                    "confusion": [
                      [
                        37,
                        26,
                        50,
                        31
                      ],
                      [
                        9,
                        62,
                        41,
                        32
                      ],
                      [
                        6,
                        14,
                        96,
                        28
                      ],
                      [
                        6,
                        31,
                        31,
                        76
                      ]
                    ],
                    "correct": 271,
                    "counts": [
                      58,
                      133,
                      218,
                      167
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 16.84027777777778,
                      "coarse_group_auc": 70.35228587962963,
                      "coarse_hands_feet_auc": 75.44608410493827,
                      "coarse_hands_tongue_auc": 65.25848765432099,
                      "cross_errors_saved": -211,
                      "feet_tongue_direct": 70.83333333333333,
                      "foot_tongue_auc": 82.80285493827161,
                      "full_group_auc": 70.35228587962963,
                      "full_hands_feet_auc": 75.44608410493827,
                      "full_hands_tongue_auc": 65.25848765432099,
                      "group_accuracy": 63.36805555555556,
                      "group_errors": 211,
                      "hand_auc": 73.80883487654322,
                      "hand_pred_pct": 33.15972222222222,
                      "hand_to_other": 154,
                      "left_hits": 37,
                      "nll_group": 0.6609209229528068,
                      "nll_within": 0.5765803589768352,
                      "other_to_hand": 57,
                      "right_hits": 62,
                      "true_hand_direct": 67.36111111111111,
                      "within_auc": 78.3058449074074,
                      "within_blocked": 127,
                      "within_correct": 398,
                      "within_errors_saved": -94
                    },
                    "macro_f1_pct": 45.82806960762854,
                    "minimum_count_errors": 97,
                    "nll": 1.237501281929642,
                    "pairwise_auc": {
                      "0-1": 0.7380883487654321,
                      "0-2": 0.7588734567901234,
                      "0-3": 0.7771508487654321,
                      "1-2": 0.8029996141975309,
                      "1-3": 0.742139274691358,
                      "2-3": 0.8280285493827161
                    },
                    "recall_pct": {
                      "0": 25.694444444444443,
                      "1": 43.05555555555556,
                      "2": 66.66666666666667,
                      "3": 52.77777777777778
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.637044484099121,
                    "confusion": [
                      [
                        53,
                        12,
                        48,
                        31
                      ],
                      [
                        7,
                        61,
                        45,
                        31
                      ],
                      [
                        13,
                        8,
                        96,
                        27
                      ],
                      [
                        9,
                        28,
                        29,
                        78
                      ]
                    ],
                    "correct": 288,
                    "counts": [
                      82,
                      109,
                      218,
                      167
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 16.84027777777778,
                      "coarse_group_auc": 64.59177276234568,
                      "coarse_hands_feet_auc": 74.86014660493827,
                      "coarse_hands_tongue_auc": 54.32339891975309,
                      "cross_errors_saved": -213,
                      "feet_tongue_direct": 75.0,
                      "foot_tongue_auc": 84.47145061728395,
                      "full_group_auc": 69.83386381172839,
                      "full_hands_feet_auc": 74.75405092592592,
                      "full_hands_tongue_auc": 64.91367669753086,
                      "group_accuracy": 63.020833333333336,
                      "group_errors": 213,
                      "hand_auc": 85.5324074074074,
                      "hand_pred_pct": 33.15972222222222,
                      "hand_to_other": 155,
                      "left_hits": 53,
                      "nll_group": 0.6842357225831592,
                      "nll_within": 0.486604342982228,
                      "other_to_hand": 58,
                      "right_hits": 61,
                      "true_hand_direct": 79.51388888888889,
                      "within_auc": 85.00192901234568,
                      "within_blocked": 157,
                      "within_correct": 445,
                      "within_errors_saved": -75
                    },
                    "macro_f1_pct": 49.580861119525906,
                    "minimum_count_errors": 97,
                    "nll": 1.1708400655653872,
                    "pairwise_auc": {
                      "0-1": 0.8553240740740741,
                      "0-2": 0.7711709104938271,
                      "0-3": 0.8598572530864198,
                      "1-2": 0.839891975308642,
                      "1-3": 0.7632619598765432,
                      "2-3": 0.8447145061728395
                    },
                    "recall_pct": {
                      "0": 36.80555555555556,
                      "1": 42.361111111111114,
                      "2": 66.66666666666667,
                      "3": 54.166666666666664
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed17-outer2": {
                  "A": {
                    "brier": 0.3070419206266171,
                    "confusion": [
                      [
                        103,
                        13,
                        23,
                        5
                      ],
                      [
                        11,
                        103,
                        23,
                        7
                      ],
                      [
                        4,
                        5,
                        128,
                        7
                      ],
                      [
                        2,
                        9,
                        12,
                        121
                      ]
                    ],
                    "correct": 455,
                    "counts": [
                      120,
                      130,
                      186,
                      140
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 6.597222222222222,
                      "coarse_group_auc": 96.46629050925925,
                      "coarse_hands_feet_auc": 96.16367669753086,
                      "coarse_hands_tongue_auc": 96.76890432098766,
                      "cross_errors_saved": -78,
                      "feet_tongue_direct": 92.36111111111111,
                      "foot_tongue_auc": 98.21084104938272,
                      "full_group_auc": 94.47096836419753,
                      "full_hands_feet_auc": 95.20881558641975,
                      "full_hands_tongue_auc": 93.7331211419753,
                      "group_accuracy": 86.45833333333333,
                      "group_errors": 78,
                      "hand_auc": 94.80131172839506,
                      "hand_pred_pct": 43.40277777777778,
                      "hand_to_other": 58,
                      "left_hits": 103,
                      "nll_group": 0.3325297387377291,
                      "nll_within": 0.24503544024896634,
                      "other_to_hand": 20,
                      "right_hits": 103,
                      "true_hand_direct": 89.58333333333333,
                      "within_auc": 96.50607638888889,
                      "within_blocked": 69,
                      "within_correct": 524,
                      "within_errors_saved": -43
                    },
                    "macro_f1_pct": 78.9999524908798,
                    "minimum_count_errors": 42,
                    "nll": 0.5775651789866953,
                    "pairwise_auc": {
                      "0-1": 0.9480131172839507,
                      "0-2": 0.9707754629629629,
                      "0-3": 0.9840856481481481,
                      "1-2": 0.9596836419753086,
                      "1-3": 0.9746817129629629,
                      "2-3": 0.9821084104938271
                    },
                    "recall_pct": {
                      "0": 71.52777777777777,
                      "1": 71.52777777777777,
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
                  "M4": {
                    "brier": 0.35153440986138285,
                    "confusion": [
                      [
                        133,
                        3,
                        5,
                        3
                      ],
                      [
                        48,
                        74,
                        13,
                        9
                      ],
                      [
                        21,
                        3,
                        110,
                        10
                      ],
                      [
                        9,
                        6,
                        7,
                        122
                      ]
                    ],
                    "correct": 439,
                    "counts": [
                      211,
                      86,
                      135,
                      144
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.5625,
                      "coarse_group_auc": 94.48423032407408,
                      "coarse_hands_feet_auc": 93.06037808641975,
                      "coarse_hands_tongue_auc": 95.90808256172839,
                      "cross_errors_saved": -69,
                      "feet_tongue_direct": 90.27777777777777,
                      "foot_tongue_auc": 97.35725308641975,
                      "full_group_auc": 94.48423032407408,
                      "full_hands_feet_auc": 93.06037808641975,
                      "full_hands_tongue_auc": 95.90808256172839,
                      "group_accuracy": 88.02083333333333,
                      "group_errors": 69,
                      "hand_auc": 93.48958333333333,
                      "hand_pred_pct": 51.5625,
                      "hand_to_other": 30,
                      "left_hits": 133,
                      "nll_group": 0.3276170942709557,
                      "nll_within": 0.33799487468256684,
                      "other_to_hand": 39,
                      "right_hits": 74,
                      "true_hand_direct": 80.90277777777777,
                      "within_auc": 95.42341820987654,
                      "within_blocked": 54,
                      "within_correct": 493,
                      "within_errors_saved": -68
                    },
                    "macro_f1_pct": 75.7131680922374,
                    "minimum_count_errors": 67,
                    "nll": 0.6656119689535225,
                    "pairwise_auc": {
                      "0-1": 0.9348958333333334,
                      "0-2": 0.9613715277777778,
                      "0-3": 0.9764178240740741,
                      "1-2": 0.9725115740740741,
                      "1-3": 0.9735725308641975,
                      "2-3": 0.9735725308641975
                    },
                    "recall_pct": {
                      "0": 92.36111111111111,
                      "1": 51.388888888888886,
                      "2": 76.38888888888889,
                      "3": 84.72222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.35230034518647585,
                    "confusion": [
                      [
                        97,
                        7,
                        31,
                        9
                      ],
                      [
                        11,
                        87,
                        34,
                        12
                      ],
                      [
                        5,
                        7,
                        126,
                        6
                      ],
                      [
                        3,
                        7,
                        10,
                        124
                      ]
                    ],
                    "correct": 434,
                    "counts": [
                      116,
                      108,
                      201,
                      151
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 11.11111111111111,
                      "coarse_group_auc": 95.46320408950618,
                      "coarse_hands_feet_auc": 93.23398919753086,
                      "coarse_hands_tongue_auc": 97.69241898148148,
                      "cross_errors_saved": -108,
                      "feet_tongue_direct": 93.75,
                      "foot_tongue_auc": 98.47608024691358,
                      "full_group_auc": 93.01818094135803,
                      "full_hands_feet_auc": 92.71556712962963,
                      "full_hands_tongue_auc": 93.32079475308642,
                      "group_accuracy": 81.25,
                      "group_errors": 108,
                      "hand_auc": 92.55883487654322,
                      "hand_pred_pct": 38.888888888888886,
                      "hand_to_other": 86,
                      "left_hits": 97,
                      "nll_group": 0.39118957834779944,
                      "nll_within": 0.25934699116275417,
                      "other_to_hand": 22,
                      "right_hits": 87,
                      "true_hand_direct": 86.80555555555556,
                      "within_auc": 95.51745756172839,
                      "within_blocked": 86,
                      "within_correct": 520,
                      "within_errors_saved": -34
                    },
                    "macro_f1_pct": 75.19356963351068,
                    "minimum_count_errors": 64,
                    "nll": 0.6505365695105536,
                    "pairwise_auc": {
                      "0-1": 0.9255883487654321,
                      "0-2": 0.9585262345679012,
                      "0-3": 0.9839409722222222,
                      "1-2": 0.9397665895061729,
                      "1-3": 0.9652777777777778,
                      "2-3": 0.9847608024691358
                    },
                    "recall_pct": {
                      "0": 67.36111111111111,
                      "1": 60.416666666666664,
                      "2": 87.5,
                      "3": 86.11111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed17-outer3": {
                  "A": {
                    "brier": 0.5969839632355032,
                    "confusion": [
                      [
                        58,
                        21,
                        60,
                        5
                      ],
                      [
                        14,
                        81,
                        44,
                        5
                      ],
                      [
                        7,
                        28,
                        107,
                        2
                      ],
                      [
                        11,
                        24,
                        45,
                        64
                      ]
                    ],
                    "correct": 310,
                    "counts": [
                      90,
                      154,
                      256,
                      76
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 7.638888888888889,
                      "coarse_group_auc": 71.9581886574074,
                      "coarse_hands_feet_auc": 74.62866512345678,
                      "coarse_hands_tongue_auc": 69.28771219135803,
                      "cross_errors_saved": -184,
                      "feet_tongue_direct": 78.125,
                      "foot_tongue_auc": 89.52064043209876,
                      "full_group_auc": 74.74922839506173,
                      "full_hands_feet_auc": 75.82947530864197,
                      "full_hands_tongue_auc": 73.66898148148148,
                      "group_accuracy": 68.05555555555556,
                      "group_errors": 184,
                      "hand_auc": 87.73148148148148,
                      "hand_pred_pct": 42.361111111111114,
                      "hand_to_other": 114,
                      "left_hits": 58,
                      "nll_group": 0.5855360194345841,
                      "nll_within": 0.48287732139958844,
                      "other_to_hand": 70,
                      "right_hits": 81,
                      "true_hand_direct": 79.51388888888889,
                      "within_auc": 88.62606095679013,
                      "within_blocked": 144,
                      "within_correct": 454,
                      "within_errors_saved": -82
                    },
                    "macro_f1_pct": 53.90422096546257,
                    "minimum_count_errors": 122,
                    "nll": 1.0684133408341725,
                    "pairwise_auc": {
                      "0-1": 0.8773148148148148,
                      "0-2": 0.8438946759259259,
                      "0-3": 0.9432388117283951,
                      "1-2": 0.8081597222222222,
                      "1-3": 0.8871045524691358,
                      "2-3": 0.8952064043209876
                    },
                    "recall_pct": {
                      "0": 40.27777777777778,
                      "1": 56.25,
                      "2": 74.30555555555556,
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
                    "brier": 0.601659121203132,
                    "confusion": [
                      [
                        62,
                        21,
                        56,
                        5
                      ],
                      [
                        12,
                        83,
                        44,
                        5
                      ],
                      [
                        9,
                        17,
                        106,
                        12
                      ],
                      [
                        8,
                        36,
                        46,
                        54
                      ]
                    ],
                    "correct": 305,
                    "counts": [
                      91,
                      157,
                      252,
                      76
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 6.944444444444445,
                      "coarse_group_auc": 76.28882137345678,
                      "coarse_hands_feet_auc": 78.77121913580247,
                      "coarse_hands_tongue_auc": 73.80642361111111,
                      "cross_errors_saved": -180,
                      "feet_tongue_direct": 69.09722222222223,
                      "foot_tongue_auc": 83.09220679012346,
                      "full_group_auc": 76.28882137345678,
                      "full_hands_feet_auc": 78.77121913580247,
                      "full_hands_tongue_auc": 73.80642361111111,
                      "group_accuracy": 68.75,
                      "group_errors": 180,
                      "hand_auc": 85.22858796296296,
                      "hand_pred_pct": 43.05555555555556,
                      "hand_to_other": 110,
                      "left_hits": 62,
                      "nll_group": 0.5548178348302711,
                      "nll_within": 0.5322453017168739,
                      "other_to_hand": 70,
                      "right_hits": 83,
                      "true_hand_direct": 78.125,
                      "within_auc": 84.16039737654322,
                      "within_blocked": 119,
                      "within_correct": 424,
                      "within_errors_saved": -91
                    },
                    "macro_f1_pct": 52.63543043355017,
                    "minimum_count_errors": 121,
                    "nll": 1.0870631365471448,
                    "pairwise_auc": {
                      "0-1": 0.8522858796296297,
                      "0-2": 0.8109567901234568,
                      "0-3": 0.9283854166666666,
                      "1-2": 0.8475597993827161,
                      "1-3": 0.8695023148148148,
                      "2-3": 0.8309220679012346
                    },
                    "recall_pct": {
                      "0": 43.05555555555556,
                      "1": 57.638888888888886,
                      "2": 73.61111111111111,
                      "3": 37.5
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.5841477243444828,
                    "confusion": [
                      [
                        79,
                        22,
                        43,
                        0
                      ],
                      [
                        24,
                        91,
                        28,
                        1
                      ],
                      [
                        14,
                        32,
                        96,
                        2
                      ],
                      [
                        26,
                        33,
                        33,
                        52
                      ]
                    ],
                    "correct": 318,
                    "counts": [
                      143,
                      178,
                      200,
                      55
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.729166666666667,
                      "coarse_group_auc": 70.1003086419753,
                      "coarse_hands_feet_auc": 78.05025077160494,
                      "coarse_hands_tongue_auc": 62.15036651234568,
                      "cross_errors_saved": -177,
                      "feet_tongue_direct": 75.69444444444444,
                      "foot_tongue_auc": 89.02874228395062,
                      "full_group_auc": 76.23577353395062,
                      "full_hands_feet_auc": 78.7109375,
                      "full_hands_tongue_auc": 73.76060956790124,
                      "group_accuracy": 69.27083333333333,
                      "group_errors": 177,
                      "hand_auc": 86.66087962962963,
                      "hand_pred_pct": 55.729166666666664,
                      "hand_to_other": 72,
                      "left_hits": 79,
                      "nll_group": 0.5742528374506226,
                      "nll_within": 0.5062421634926836,
                      "other_to_hand": 105,
                      "right_hits": 91,
                      "true_hand_direct": 78.47222222222223,
                      "within_auc": 87.84481095679013,
                      "within_blocked": 126,
                      "within_correct": 444,
                      "within_errors_saved": -81
                    },
                    "macro_f1_pct": 54.91231598995814,
                    "minimum_count_errors": 90,
                    "nll": 1.080495000943306,
                    "pairwise_auc": {
                      "0-1": 0.8666087962962963,
                      "0-2": 0.8587962962962963,
                      "0-3": 0.9207658179012346,
                      "1-2": 0.8189139660493827,
                      "1-3": 0.8819926697530864,
                      "2-3": 0.8902874228395061
                    },
                    "recall_pct": {
                      "0": 54.861111111111114,
                      "1": 63.19444444444444,
                      "2": 66.66666666666667,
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
                "seed17-outer4": {
                  "A": {
                    "brier": 0.5713997537680766,
                    "confusion": [
                      [
                        134,
                        8,
                        1,
                        1
                      ],
                      [
                        20,
                        114,
                        1,
                        9
                      ],
                      [
                        48,
                        55,
                        33,
                        8
                      ],
                      [
                        57,
                        48,
                        0,
                        39
                      ]
                    ],
                    "correct": 320,
                    "counts": [
                      259,
                      225,
                      35,
                      57
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 34.02777777777778,
                      "coarse_group_auc": 73.73046875,
                      "coarse_hands_feet_auc": 73.98967978395062,
                      "coarse_hands_tongue_auc": 73.47125771604938,
                      "cross_errors_saved": -220,
                      "feet_tongue_direct": 84.375,
                      "foot_tongue_auc": 92.15856481481481,
                      "full_group_auc": 78.89298804012346,
                      "full_hands_feet_auc": 79.42949459876543,
                      "full_hands_tongue_auc": 78.35648148148148,
                      "group_accuracy": 61.80555555555556,
                      "group_errors": 220,
                      "hand_auc": 96.8701774691358,
                      "hand_pred_pct": 84.02777777777777,
                      "hand_to_other": 12,
                      "left_hits": 134,
                      "nll_group": 0.7930979905716994,
                      "nll_within": 0.3150737330871396,
                      "other_to_hand": 208,
                      "right_hits": 114,
                      "true_hand_direct": 88.88888888888889,
                      "within_auc": 94.5143711419753,
                      "within_blocked": 179,
                      "within_correct": 499,
                      "within_errors_saved": -36
                    },
                    "macro_f1_pct": 50.99183427752748,
                    "minimum_count_errors": 196,
                    "nll": 1.108171723658839,
                    "pairwise_auc": {
                      "0-1": 0.968701774691358,
                      "0-2": 0.9422743055555556,
                      "0-3": 0.8860435956790124,
                      "1-2": 0.91015625,
                      "1-3": 0.8156828703703703,
                      "2-3": 0.9215856481481481
                    },
                    "recall_pct": {
                      "0": 93.05555555555556,
                      "1": 79.16666666666667,
                      "2": 22.916666666666668,
                      "3": 27.083333333333332
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.6365967542705943,
                    "confusion": [
                      [
                        134,
                        9,
                        0,
                        1
                      ],
                      [
                        24,
                        115,
                        1,
                        4
                      ],
                      [
                        73,
                        44,
                        26,
                        1
                      ],
                      [
                        69,
                        63,
                        0,
                        12
                      ]
                    ],
                    "correct": 287,
                    "counts": [
                      300,
                      231,
                      27,
                      18
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 42.1875,
                      "coarse_group_auc": 78.5300925925926,
                      "coarse_hands_feet_auc": 81.48871527777777,
                      "coarse_hands_tongue_auc": 75.5714699074074,
                      "cross_errors_saved": -255,
                      "feet_tongue_direct": 79.51388888888889,
                      "foot_tongue_auc": 89.74247685185185,
                      "full_group_auc": 78.5300925925926,
                      "full_hands_feet_auc": 81.48871527777777,
                      "full_hands_tongue_auc": 75.5714699074074,
                      "group_accuracy": 55.729166666666664,
                      "group_errors": 255,
                      "hand_auc": 94.89776234567901,
                      "hand_pred_pct": 92.1875,
                      "hand_to_other": 6,
                      "left_hits": 134,
                      "nll_group": 0.8366795080922105,
                      "nll_within": 0.3970521624954472,
                      "other_to_hand": 249,
                      "right_hits": 115,
                      "true_hand_direct": 88.19444444444444,
                      "within_auc": 92.32011959876543,
                      "within_blocked": 196,
                      "within_correct": 483,
                      "within_errors_saved": -34
                    },
                    "macro_f1_pct": 41.72946630841368,
                    "minimum_count_errors": 243,
                    "nll": 1.2337316705876578,
                    "pairwise_auc": {
                      "0-1": 0.9489776234567902,
                      "0-2": 0.9196566358024691,
                      "0-3": 0.8352623456790124,
                      "1-2": 0.9115547839506173,
                      "1-3": 0.7785011574074074,
                      "2-3": 0.8974247685185185
                    },
                    "recall_pct": {
                      "0": 93.05555555555556,
                      "1": 79.86111111111111,
                      "2": 18.055555555555557,
                      "3": 8.333333333333334
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.553766907958002,
                    "confusion": [
                      [
                        123,
                        16,
                        3,
                        2
                      ],
                      [
                        6,
                        126,
                        3,
                        9
                      ],
                      [
                        24,
                        69,
                        44,
                        7
                      ],
                      [
                        33,
                        69,
                        0,
                        42
                      ]
                    ],
                    "correct": 335,
                    "counts": [
                      186,
                      280,
                      50,
                      60
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 30.90277777777778,
                      "coarse_group_auc": 71.39395254629629,
                      "coarse_hands_feet_auc": 77.50048225308642,
                      "coarse_hands_tongue_auc": 65.28742283950618,
                      "cross_errors_saved": -212,
                      "feet_tongue_direct": 86.80555555555556,
                      "foot_tongue_auc": 92.88194444444444,
                      "full_group_auc": 77.58728780864197,
                      "full_hands_feet_auc": 79.14255401234568,
                      "full_hands_tongue_auc": 76.03202160493827,
                      "group_accuracy": 63.19444444444444,
                      "group_errors": 212,
                      "hand_auc": 98.11921296296296,
                      "hand_pred_pct": 80.90277777777777,
                      "hand_to_other": 17,
                      "left_hits": 123,
                      "nll_group": 0.778864096437383,
                      "nll_within": 0.2883023540050145,
                      "other_to_hand": 195,
                      "right_hits": 126,
                      "true_hand_direct": 91.31944444444444,
                      "within_auc": 95.50057870370371,
                      "within_blocked": 178,
                      "within_correct": 513,
                      "within_errors_saved": -29
                    },
                    "macro_f1_pct": 55.1291780350272,
                    "minimum_count_errors": 178,
                    "nll": 1.0671664504423974,
                    "pairwise_auc": {
                      "0-1": 0.9811921296296297,
                      "0-2": 0.9430941358024691,
                      "0-3": 0.9033082561728395,
                      "1-2": 0.9038387345679012,
                      "1-3": 0.7967785493827161,
                      "2-3": 0.9288194444444444
                    },
                    "recall_pct": {
                      "0": 85.41666666666667,
                      "1": 87.5,
                      "2": 30.555555555555557,
                      "3": 29.166666666666668
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed17-outer5": {
                  "A": {
                    "brier": 0.7258202933904818,
                    "confusion": [
                      [
                        63,
                        5,
                        29,
                        47
                      ],
                      [
                        6,
                        34,
                        50,
                        54
                      ],
                      [
                        7,
                        4,
                        107,
                        26
                      ],
                      [
                        9,
                        4,
                        20,
                        111
                      ]
                    ],
                    "correct": 315,
                    "counts": [
                      85,
                      47,
                      206,
                      238
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 27.083333333333332,
                      "coarse_group_auc": 76.70476466049382,
                      "coarse_hands_feet_auc": 78.99546682098766,
                      "coarse_hands_tongue_auc": 74.4140625,
                      "cross_errors_saved": -204,
                      "feet_tongue_direct": 80.55555555555556,
                      "foot_tongue_auc": 87.09972993827161,
                      "full_group_auc": 78.7254050925926,
                      "full_hands_feet_auc": 79.64168595679013,
                      "full_hands_tongue_auc": 77.80912422839506,
                      "group_accuracy": 64.58333333333333,
                      "group_errors": 204,
                      "hand_auc": 92.61670524691358,
                      "hand_pred_pct": 22.916666666666668,
                      "hand_to_other": 180,
                      "left_hits": 63,
                      "nll_group": 1.4724743228034158,
                      "nll_within": 0.5433384234375788,
                      "other_to_hand": 24,
                      "right_hits": 34,
                      "true_hand_direct": 87.15277777777777,
                      "within_auc": 89.8582175925926,
                      "within_blocked": 168,
                      "within_correct": 483,
                      "within_errors_saved": -57
                    },
                    "macro_f1_pct": 52.47049217272588,
                    "minimum_count_errors": 156,
                    "nll": 2.0158127462409947,
                    "pairwise_auc": {
                      "0-1": 0.9261670524691358,
                      "0-2": 0.8802083333333334,
                      "0-3": 0.8753375771604939,
                      "1-2": 0.8454861111111112,
                      "1-3": 0.8248939043209876,
                      "2-3": 0.8709972993827161
                    },
                    "recall_pct": {
                      "0": 43.75,
                      "1": 23.61111111111111,
                      "2": 74.30555555555556,
                      "3": 77.08333333333333
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.8416764047193297,
                    "confusion": [
                      [
                        38,
                        7,
                        37,
                        62
                      ],
                      [
                        8,
                        22,
                        47,
                        67
                      ],
                      [
                        5,
                        4,
                        100,
                        35
                      ],
                      [
                        9,
                        2,
                        25,
                        108
                      ]
                    ],
                    "correct": 268,
                    "counts": [
                      60,
                      35,
                      209,
                      272
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 33.50694444444444,
                      "coarse_group_auc": 77.38353587962963,
                      "coarse_hands_feet_auc": 78.65065586419753,
                      "coarse_hands_tongue_auc": 76.11641589506173,
                      "cross_errors_saved": -233,
                      "feet_tongue_direct": 77.08333333333333,
                      "foot_tongue_auc": 81.69367283950618,
                      "full_group_auc": 77.38353587962963,
                      "full_hands_feet_auc": 78.65065586419753,
                      "full_hands_tongue_auc": 76.11641589506173,
                      "group_accuracy": 59.548611111111114,
                      "group_errors": 233,
                      "hand_auc": 85.62885802469135,
                      "hand_pred_pct": 16.493055555555557,
                      "hand_to_other": 213,
                      "left_hits": 38,
                      "nll_group": 1.6129560854072342,
                      "nll_within": 0.7021405928522709,
                      "other_to_hand": 20,
                      "right_hits": 22,
                      "true_hand_direct": 79.51388888888889,
                      "within_auc": 83.66126543209876,
                      "within_blocked": 183,
                      "within_correct": 451,
                      "within_errors_saved": -75
                    },
                    "macro_f1_pct": 42.604052066621854,
                    "minimum_count_errors": 193,
                    "nll": 2.3150966782595055,
                    "pairwise_auc": {
                      "0-1": 0.8562885802469136,
                      "0-2": 0.8667534722222222,
                      "0-3": 0.828125,
                      "1-2": 0.8325617283950617,
                      "1-3": 0.7865065586419753,
                      "2-3": 0.8169367283950617
                    },
                    "recall_pct": {
                      "0": 26.38888888888889,
                      "1": 15.277777777777779,
                      "2": 69.44444444444444,
                      "3": 75.0
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.8323902338578606,
                    "confusion": [
                      [
                        44,
                        5,
                        23,
                        72
                      ],
                      [
                        4,
                        29,
                        39,
                        72
                      ],
                      [
                        6,
                        3,
                        86,
                        49
                      ],
                      [
                        4,
                        5,
                        12,
                        123
                      ]
                    ],
                    "correct": 282,
                    "counts": [
                      58,
                      42,
                      160,
                      316
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 32.638888888888886,
                      "coarse_group_auc": 75.55579668209876,
                      "coarse_hands_feet_auc": 77.3558063271605,
                      "coarse_hands_tongue_auc": 73.75578703703704,
                      "cross_errors_saved": -224,
                      "feet_tongue_direct": 76.38888888888889,
                      "foot_tongue_auc": 84.43769290123457,
                      "full_group_auc": 77.74522569444444,
                      "full_hands_feet_auc": 77.43296682098766,
                      "full_hands_tongue_auc": 78.05748456790124,
                      "group_accuracy": 61.111111111111114,
                      "group_errors": 224,
                      "hand_auc": 93.06520061728395,
                      "hand_pred_pct": 17.36111111111111,
                      "hand_to_other": 206,
                      "left_hits": 44,
                      "nll_group": 1.6608697612699141,
                      "nll_within": 0.6271797894792805,
                      "other_to_hand": 18,
                      "right_hits": 29,
                      "true_hand_direct": 86.11111111111111,
                      "within_auc": 88.75144675925925,
                      "within_blocked": 186,
                      "within_correct": 468,
                      "within_errors_saved": -70
                    },
                    "macro_f1_pct": 46.20109009313864,
                    "minimum_count_errors": 188,
                    "nll": 2.2880495507491947,
                    "pairwise_auc": {
                      "0-1": 0.9306520061728395,
                      "0-2": 0.8798707561728395,
                      "0-3": 0.8715760030864198,
                      "1-2": 0.8376253858024691,
                      "1-3": 0.8099440586419753,
                      "2-3": 0.8443769290123457
                    },
                    "recall_pct": {
                      "0": 30.555555555555557,
                      "1": 20.13888888888889,
                      "2": 59.72222222222222,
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
                "seed17-outer6": {
                  "A": {
                    "brier": 0.4063108182607971,
                    "confusion": [
                      [
                        120,
                        12,
                        6,
                        6
                      ],
                      [
                        12,
                        120,
                        5,
                        7
                      ],
                      [
                        30,
                        24,
                        86,
                        4
                      ],
                      [
                        26,
                        37,
                        8,
                        73
                      ]
                    ],
                    "correct": 399,
                    "counts": [
                      188,
                      193,
                      105,
                      90
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 16.145833333333332,
                      "coarse_group_auc": 84.30386766975309,
                      "coarse_hands_feet_auc": 84.38464506172839,
                      "coarse_hands_tongue_auc": 84.22309027777777,
                      "cross_errors_saved": -141,
                      "feet_tongue_direct": 88.88888888888889,
                      "foot_tongue_auc": 96.22395833333333,
                      "full_group_auc": 86.79470486111111,
                      "full_hands_feet_auc": 86.56684027777777,
                      "full_hands_tongue_auc": 87.02256944444444,
                      "group_accuracy": 75.52083333333333,
                      "group_errors": 141,
                      "hand_auc": 96.92804783950618,
                      "hand_pred_pct": 66.14583333333333,
                      "hand_to_other": 24,
                      "left_hits": 120,
                      "nll_group": 0.5046338541515691,
                      "nll_within": 0.24427217596653517,
                      "other_to_hand": 117,
                      "right_hits": 120,
                      "true_hand_direct": 90.27777777777777,
                      "within_auc": 96.57600308641975,
                      "within_blocked": 117,
                      "within_correct": 516,
                      "within_errors_saved": -36
                    },
                    "macro_f1_pct": 68.74381036280862,
                    "minimum_count_errors": 93,
                    "nll": 0.7489060301181043,
                    "pairwise_auc": {
                      "0-1": 0.9692804783950617,
                      "0-2": 0.9278067129629629,
                      "0-3": 0.9496527777777778,
                      "1-2": 0.943383487654321,
                      "1-3": 0.9203317901234568,
                      "2-3": 0.9622395833333334
                    },
                    "recall_pct": {
                      "0": 83.33333333333333,
                      "1": 83.33333333333333,
                      "2": 59.72222222222222,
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
                    "brier": 0.4734575027796322,
                    "confusion": [
                      [
                        119,
                        16,
                        6,
                        3
                      ],
                      [
                        16,
                        113,
                        3,
                        12
                      ],
                      [
                        41,
                        30,
                        69,
                        4
                      ],
                      [
                        28,
                        38,
                        4,
                        74
                      ]
                    ],
                    "correct": 375,
                    "counts": [
                      204,
                      197,
                      82,
                      93
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 19.618055555555557,
                      "coarse_group_auc": 84.47868441358025,
                      "coarse_hands_feet_auc": 83.03192515432099,
                      "coarse_hands_tongue_auc": 85.9254436728395,
                      "cross_errors_saved": -161,
                      "feet_tongue_direct": 86.11111111111111,
                      "foot_tongue_auc": 93.83198302469135,
                      "full_group_auc": 84.47868441358025,
                      "full_hands_feet_auc": 83.03192515432099,
                      "full_hands_tongue_auc": 85.9254436728395,
                      "group_accuracy": 72.04861111111111,
                      "group_errors": 161,
                      "hand_auc": 94.15027006172839,
                      "hand_pred_pct": 69.61805555555556,
                      "hand_to_other": 24,
                      "left_hits": 119,
                      "nll_group": 0.5439902854303278,
                      "nll_within": 0.3350563226394587,
                      "other_to_hand": 137,
                      "right_hits": 113,
                      "true_hand_direct": 86.11111111111111,
                      "within_auc": 93.99112654320987,
                      "within_blocked": 121,
                      "within_correct": 496,
                      "within_errors_saved": -40
                    },
                    "macro_f1_pct": 64.5439171770923,
                    "minimum_count_errors": 113,
                    "nll": 0.8790466080697865,
                    "pairwise_auc": {
                      "0-1": 0.9415027006172839,
                      "0-2": 0.9118923611111112,
                      "0-3": 0.9284336419753086,
                      "1-2": 0.9459394290123457,
                      "1-3": 0.888647762345679,
                      "2-3": 0.9383198302469136
                    },
                    "recall_pct": {
                      "0": 82.63888888888889,
                      "1": 78.47222222222223,
                      "2": 47.916666666666664,
                      "3": 51.388888888888886
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.4090696400451793,
                    "confusion": [
                      [
                        121,
                        9,
                        8,
                        6
                      ],
                      [
                        13,
                        114,
                        6,
                        11
                      ],
                      [
                        41,
                        17,
                        84,
                        2
                      ],
                      [
                        24,
                        27,
                        4,
                        89
                      ]
                    ],
                    "correct": 408,
                    "counts": [
                      199,
                      167,
                      102,
                      108
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 13.541666666666666,
                      "coarse_group_auc": 80.78583140432099,
                      "coarse_hands_feet_auc": 80.2903163580247,
                      "coarse_hands_tongue_auc": 81.28134645061728,
                      "cross_errors_saved": -140,
                      "feet_tongue_direct": 92.36111111111111,
                      "foot_tongue_auc": 97.59355709876543,
                      "full_group_auc": 84.72463348765432,
                      "full_hands_feet_auc": 83.04639274691358,
                      "full_hands_tongue_auc": 86.40287422839506,
                      "group_accuracy": 75.69444444444444,
                      "group_errors": 140,
                      "hand_auc": 96.875,
                      "hand_pred_pct": 63.541666666666664,
                      "hand_to_other": 31,
                      "left_hits": 121,
                      "nll_group": 0.5160734355673349,
                      "nll_within": 0.2243984185899105,
                      "other_to_hand": 109,
                      "right_hits": 114,
                      "true_hand_direct": 89.93055555555556,
                      "within_auc": 97.23427854938272,
                      "within_blocked": 117,
                      "within_correct": 525,
                      "within_errors_saved": -28
                    },
                    "macro_f1_pct": 70.69835913197939,
                    "minimum_count_errors": 78,
                    "nll": 0.7404718541572453,
                    "pairwise_auc": {
                      "0-1": 0.96875,
                      "0-2": 0.9086130401234568,
                      "0-3": 0.9458912037037037,
                      "1-2": 0.9402006172839507,
                      "1-3": 0.9165219907407407,
                      "2-3": 0.9759355709876543
                    },
                    "recall_pct": {
                      "0": 84.02777777777777,
                      "1": 79.16666666666667,
                      "2": 58.333333333333336,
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
                "seed17-outer7": {
                  "A": {
                    "brier": 0.4395554900860673,
                    "confusion": [
                      [
                        84,
                        8,
                        16,
                        36
                      ],
                      [
                        0,
                        115,
                        9,
                        20
                      ],
                      [
                        6,
                        35,
                        68,
                        35
                      ],
                      [
                        0,
                        7,
                        7,
                        130
                      ]
                    ],
                    "correct": 397,
                    "counts": [
                      90,
                      165,
                      100,
                      221
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.729166666666667,
                      "coarse_group_auc": 87.21667631172839,
                      "coarse_hands_feet_auc": 79.5042438271605,
                      "coarse_hands_tongue_auc": 94.92910879629629,
                      "cross_errors_saved": -129,
                      "feet_tongue_direct": 80.20833333333333,
                      "foot_tongue_auc": 92.74691358024691,
                      "full_group_auc": 86.56925154320987,
                      "full_hands_feet_auc": 78.19733796296296,
                      "full_hands_tongue_auc": 94.94116512345678,
                      "group_accuracy": 77.60416666666667,
                      "group_errors": 129,
                      "hand_auc": 98.21566358024691,
                      "hand_pred_pct": 44.270833333333336,
                      "hand_to_other": 81,
                      "left_hits": 84,
                      "nll_group": 0.4712460984263992,
                      "nll_within": 0.37877115516394544,
                      "other_to_hand": 48,
                      "right_hits": 115,
                      "true_hand_direct": 90.625,
                      "within_auc": 95.48128858024691,
                      "within_blocked": 95,
                      "within_correct": 492,
                      "within_errors_saved": -50
                    },
                    "macro_f1_pct": 68.29977759579053,
                    "minimum_count_errors": 98,
                    "nll": 0.8500172535903447,
                    "pairwise_auc": {
                      "0-1": 0.9821566358024691,
                      "0-2": 0.9174382716049383,
                      "0-3": 0.9760320216049383,
                      "1-2": 0.9100597993827161,
                      "1-3": 0.9734278549382716,
                      "2-3": 0.9274691358024691
                    },
                    "recall_pct": {
                      "0": 58.333333333333336,
                      "1": 79.86111111111111,
                      "2": 47.22222222222222,
                      "3": 90.27777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.4125939244361378,
                    "confusion": [
                      [
                        82,
                        12,
                        19,
                        31
                      ],
                      [
                        0,
                        113,
                        8,
                        23
                      ],
                      [
                        6,
                        34,
                        76,
                        28
                      ],
                      [
                        0,
                        8,
                        11,
                        125
                      ]
                    ],
                    "correct": 396,
                    "counts": [
                      88,
                      167,
                      114,
                      207
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.729166666666667,
                      "coarse_group_auc": 88.24508101851852,
                      "coarse_hands_feet_auc": 82.03125,
                      "coarse_hands_tongue_auc": 94.45891203703704,
                      "cross_errors_saved": -129,
                      "feet_tongue_direct": 81.94444444444444,
                      "foot_tongue_auc": 91.8113425925926,
                      "full_group_auc": 88.24508101851852,
                      "full_hands_feet_auc": 82.03125,
                      "full_hands_tongue_auc": 94.45891203703704,
                      "group_accuracy": 77.60416666666667,
                      "group_errors": 129,
                      "hand_auc": 97.57908950617283,
                      "hand_pred_pct": 44.270833333333336,
                      "hand_to_other": 81,
                      "left_hits": 82,
                      "nll_group": 0.43070066668623275,
                      "nll_within": 0.3476857712540051,
                      "other_to_hand": 48,
                      "right_hits": 113,
                      "true_hand_direct": 89.23611111111111,
                      "within_auc": 94.69521604938272,
                      "within_blocked": 97,
                      "within_correct": 493,
                      "within_errors_saved": -51
                    },
                    "macro_f1_pct": 68.37456634226116,
                    "minimum_count_errors": 86,
                    "nll": 0.778386437940238,
                    "pairwise_auc": {
                      "0-1": 0.9757908950617284,
                      "0-2": 0.9230806327160493,
                      "0-3": 0.9759355709876543,
                      "1-2": 0.9324845679012346,
                      "1-3": 0.9605999228395061,
                      "2-3": 0.9181134259259259
                    },
                    "recall_pct": {
                      "0": 56.94444444444444,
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
                  "S": {
                    "brier": 0.4118408999128895,
                    "confusion": [
                      [
                        101,
                        5,
                        12,
                        26
                      ],
                      [
                        1,
                        111,
                        6,
                        26
                      ],
                      [
                        22,
                        24,
                        69,
                        29
                      ],
                      [
                        1,
                        5,
                        7,
                        131
                      ]
                    ],
                    "correct": 412,
                    "counts": [
                      125,
                      145,
                      94,
                      212
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.125,
                      "coarse_group_auc": 88.68031442901234,
                      "coarse_hands_feet_auc": 82.50868055555556,
                      "coarse_hands_tongue_auc": 94.85194830246914,
                      "cross_errors_saved": -122,
                      "feet_tongue_direct": 82.29166666666667,
                      "foot_tongue_auc": 93.32079475308642,
                      "full_group_auc": 86.97916666666667,
                      "full_hands_feet_auc": 78.22627314814815,
                      "full_hands_tongue_auc": 95.73206018518519,
                      "group_accuracy": 78.81944444444444,
                      "group_errors": 122,
                      "hand_auc": 98.60146604938272,
                      "hand_pred_pct": 46.875,
                      "hand_to_other": 70,
                      "left_hits": 101,
                      "nll_group": 0.4721918281153634,
                      "nll_within": 0.32783358423378484,
                      "other_to_hand": 52,
                      "right_hits": 111,
                      "true_hand_direct": 93.05555555555556,
                      "within_auc": 95.96113040123457,
                      "within_blocked": 93,
                      "within_correct": 505,
                      "within_errors_saved": -42
                    },
                    "macro_f1_pct": 70.87206117370056,
                    "minimum_count_errors": 69,
                    "nll": 0.8000254123491483,
                    "pairwise_auc": {
                      "0-1": 0.9860146604938271,
                      "0-2": 0.8965567129629629,
                      "0-3": 0.9798900462962963,
                      "1-2": 0.9234182098765432,
                      "1-3": 0.9624324845679012,
                      "2-3": 0.9332079475308642
                    },
                    "recall_pct": {
                      "0": 70.13888888888889,
                      "1": 77.08333333333333,
                      "2": 47.916666666666664,
                      "3": 90.97222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed17-outer8": {
                  "A": {
                    "brier": 0.5809262525646829,
                    "confusion": [
                      [
                        84,
                        46,
                        14,
                        0
                      ],
                      [
                        1,
                        91,
                        41,
                        11
                      ],
                      [
                        8,
                        26,
                        94,
                        16
                      ],
                      [
                        5,
                        6,
                        37,
                        96
                      ]
                    ],
                    "correct": 365,
                    "counts": [
                      98,
                      169,
                      186,
                      123
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.6458333333333335,
                      "coarse_group_auc": 87.82431520061728,
                      "coarse_hands_feet_auc": 82.46286651234568,
                      "coarse_hands_tongue_auc": 93.18576388888889,
                      "cross_errors_saved": -111,
                      "feet_tongue_direct": 78.125,
                      "foot_tongue_auc": 87.62056327160494,
                      "full_group_auc": 88.12692901234568,
                      "full_hands_feet_auc": 84.07118055555556,
                      "full_hands_tongue_auc": 92.1826774691358,
                      "group_accuracy": 80.72916666666667,
                      "group_errors": 111,
                      "hand_auc": 89.13483796296296,
                      "hand_pred_pct": 46.354166666666664,
                      "hand_to_other": 66,
                      "left_hits": 84,
                      "nll_group": 0.663701456178945,
                      "nll_within": 0.745625082607711,
                      "other_to_hand": 45,
                      "right_hits": 91,
                      "true_hand_direct": 78.47222222222223,
                      "within_auc": 88.37770061728395,
                      "within_blocked": 86,
                      "within_correct": 451,
                      "within_errors_saved": -100
                    },
                    "macro_f1_pct": 64.11206544719585,
                    "minimum_count_errors": 67,
                    "nll": 1.4093265387866563,
                    "pairwise_auc": {
                      "0-1": 0.8913483796296297,
                      "0-2": 0.9526909722222222,
                      "0-3": 0.9931037808641975,
                      "1-2": 0.8138020833333334,
                      "1-3": 0.9320023148148148,
                      "2-3": 0.8762056327160493
                    },
                    "recall_pct": {
                      "0": 58.333333333333336,
                      "1": 63.19444444444444,
                      "2": 65.27777777777777,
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
                    "brier": 0.5499282000400334,
                    "confusion": [
                      [
                        91,
                        45,
                        8,
                        0
                      ],
                      [
                        2,
                        88,
                        40,
                        14
                      ],
                      [
                        13,
                        26,
                        82,
                        23
                      ],
                      [
                        5,
                        4,
                        24,
                        111
                      ]
                    ],
                    "correct": 372,
                    "counts": [
                      111,
                      163,
                      154,
                      148
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.4305555555555554,
                      "coarse_group_auc": 88.32947530864197,
                      "coarse_hands_feet_auc": 83.54311342592592,
                      "coarse_hands_tongue_auc": 93.11583719135803,
                      "cross_errors_saved": -110,
                      "feet_tongue_direct": 79.51388888888889,
                      "foot_tongue_auc": 88.26195987654322,
                      "full_group_auc": 88.32947530864197,
                      "full_hands_feet_auc": 83.54311342592592,
                      "full_hands_tongue_auc": 93.11583719135803,
                      "group_accuracy": 80.90277777777777,
                      "group_errors": 110,
                      "hand_auc": 90.29224537037037,
                      "hand_pred_pct": 47.56944444444444,
                      "hand_to_other": 62,
                      "left_hits": 91,
                      "nll_group": 0.625326227190397,
                      "nll_within": 0.5854214883507427,
                      "other_to_hand": 48,
                      "right_hits": 88,
                      "true_hand_direct": 78.47222222222223,
                      "within_auc": 89.27710262345678,
                      "within_blocked": 83,
                      "within_correct": 455,
                      "within_errors_saved": -94
                    },
                    "macro_f1_pct": 64.94062338871868,
                    "minimum_count_errors": 33,
                    "nll": 1.2107477155411397,
                    "pairwise_auc": {
                      "0-1": 0.9029224537037037,
                      "0-2": 0.9592978395061729,
                      "0-3": 0.9967206790123457,
                      "1-2": 0.8068576388888888,
                      "1-3": 0.9436246141975309,
                      "2-3": 0.8826195987654321
                    },
                    "recall_pct": {
                      "0": 63.19444444444444,
                      "1": 61.111111111111114,
                      "2": 56.94444444444444,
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
                    "brier": 0.5884866888494587,
                    "confusion": [
                      [
                        81,
                        52,
                        11,
                        0
                      ],
                      [
                        3,
                        102,
                        33,
                        6
                      ],
                      [
                        7,
                        27,
                        101,
                        9
                      ],
                      [
                        10,
                        7,
                        50,
                        77
                      ]
                    ],
                    "correct": 361,
                    "counts": [
                      101,
                      188,
                      195,
                      92
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.1736111111111111,
                      "coarse_group_auc": 88.35961612654322,
                      "coarse_hands_feet_auc": 83.25858410493827,
                      "coarse_hands_tongue_auc": 93.46064814814815,
                      "cross_errors_saved": -101,
                      "feet_tongue_direct": 74.30555555555556,
                      "foot_tongue_auc": 88.50790895061728,
                      "full_group_auc": 88.98775077160494,
                      "full_hands_feet_auc": 85.76147762345678,
                      "full_hands_tongue_auc": 92.21402391975309,
                      "group_accuracy": 82.46527777777777,
                      "group_errors": 101,
                      "hand_auc": 88.79243827160494,
                      "hand_pred_pct": 50.173611111111114,
                      "hand_to_other": 50,
                      "left_hits": 81,
                      "nll_group": 0.6083848910404914,
                      "nll_within": 0.8175328448530531,
                      "other_to_hand": 51,
                      "right_hits": 102,
                      "true_hand_direct": 75.69444444444444,
                      "within_auc": 88.65017361111111,
                      "within_blocked": 71,
                      "within_correct": 432,
                      "within_errors_saved": -114
                    },
                    "macro_f1_pct": 63.10237251230628,
                    "minimum_count_errors": 95,
                    "nll": 1.4259177358935444,
                    "pairwise_auc": {
                      "0-1": 0.8879243827160493,
                      "0-2": 0.9602141203703703,
                      "0-3": 0.9876543209876543,
                      "1-2": 0.8286554783950617,
                      "1-3": 0.9272762345679012,
                      "2-3": 0.8850790895061729
                    },
                    "recall_pct": {
                      "0": 56.25,
                      "1": 70.83333333333333,
                      "2": 70.13888888888889,
                      "3": 53.47222222222222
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
                "A-M4": true,
                "A-S": false
              },
              "interpretation": {
                "coarse_and_full_ordering_repeated": true,
                "cross_guard": false,
                "diagnostic_both_seeds_positive": {
                  "coarse_group_auc": true,
                  "coarse_hands_feet_auc": false,
                  "coarse_hands_tongue_auc": true,
                  "full_group_auc": true,
                  "full_hands_feet_auc": true,
                  "full_hands_tongue_auc": false
                },
                "diagnostic_only": true,
                "directional_comparisons": {
                  "A-M4": {
                    "excess": {
                      "hand_to_other": 102,
                      "other_to_hand": -199
                    },
                    "net": -97,
                    "pp": {
                      "hand_to_other": 1.9675925925925926,
                      "other_to_hand": -3.8387345679012346
                    },
                    "within_limits": false
                  },
                  "A-S": {
                    "excess": {
                      "hand_to_other": 59,
                      "other_to_hand": -88
                    },
                    "net": -29,
                    "pp": {
                      "hand_to_other": 1.1381172839506173,
                      "other_to_hand": -1.6975308641975309
                    },
                    "within_limits": false
                  },
                  "S-M4": {
                    "excess": {
                      "hand_to_other": 43,
                      "other_to_hand": -111
                    },
                    "net": -68,
                    "pp": {
                      "hand_to_other": 0.8294753086419753,
                      "other_to_hand": -2.1412037037037037
                    },
                    "within_limits": true
                  }
                },
                "four_class_and_directional_changes": {
                  "A-M4": {
                    "by_seed": {
                      "16": {
                        "by_true_class": [
                          -27,
                          34,
                          77,
                          88
                        ],
                        "hand_to_other": 54,
                        "net_correct": 172,
                        "non_tongue": 84,
                        "other_to_hand": -106
                      },
                      "17": {
                        "by_true_class": [
                          -38,
                          60,
                          70,
                          36
                        ],
                        "hand_to_other": 48,
                        "net_correct": 128,
                        "non_tongue": 92,
                        "other_to_hand": -93
                      }
                    },
                    "by_subject": {
                      "A01": {
                        "by_true_class": [
                          -53,
                          15,
                          32,
                          -3
                        ],
                        "hand_to_other": 68,
                        "net_correct": -9,
                        "non_tongue": -6,
                        "other_to_hand": -26
                      },
                      "A02": {
                        "by_true_class": [
                          -9,
                          28,
                          -15,
                          35
                        ],
                        "hand_to_other": -7,
                        "net_correct": 39,
                        "non_tongue": 4,
                        "other_to_hand": -4
                      },
                      "A03": {
                        "by_true_class": [
                          -45,
                          0,
                          31,
                          5
                        ],
                        "hand_to_other": 84,
                        "net_correct": -9,
                        "non_tongue": -14,
                        "other_to_hand": -33
                      },
                      "A04": {
                        "by_true_class": [
                          11,
                          -5,
                          9,
                          25
                        ],
                        "hand_to_other": 7,
                        "net_correct": 40,
                        "non_tongue": 15,
                        "other_to_hand": -10
                      },
                      "A05": {
                        "by_true_class": [
                          -6,
                          7,
                          30,
                          51
                        ],
                        "hand_to_other": 10,
                        "net_correct": 82,
                        "non_tongue": 31,
                        "other_to_hand": -90
                      },
                      "A06": {
                        "by_true_class": [
                          37,
                          24,
                          7,
                          14
                        ],
                        "hand_to_other": -56,
                        "net_correct": 82,
                        "non_tongue": 68,
                        "other_to_hand": 7
                      },
                      "A07": {
                        "by_true_class": [
                          -4,
                          10,
                          32,
                          12
                        ],
                        "hand_to_other": 7,
                        "net_correct": 50,
                        "non_tongue": 38,
                        "other_to_hand": -46
                      },
                      "A08": {
                        "by_true_class": [
                          15,
                          -9,
                          -3,
                          11
                        ],
                        "hand_to_other": 7,
                        "net_correct": 14,
                        "non_tongue": 3,
                        "other_to_hand": -6
                      },
                      "A09": {
                        "by_true_class": [
                          -11,
                          24,
                          24,
                          -26
                        ],
                        "hand_to_other": -18,
                        "net_correct": 11,
                        "non_tongue": 37,
                        "other_to_hand": 9
                      }
                    },
                    "pooled": {
                      "by_true_class": [
                        -65,
                        94,
                        147,
                        124
                      ],
                      "hand_to_other": 102,
                      "net_correct": 300,
                      "non_tongue": 176,
                      "other_to_hand": -199
                    }
                  },
                  "A-S": {
                    "by_seed": {
                      "16": {
                        "by_true_class": [
                          -37,
                          -3,
                          50,
                          30
                        ],
                        "hand_to_other": 42,
                        "net_correct": 40,
                        "non_tongue": 10,
                        "other_to_hand": -64
                      },
                      "17": {
                        "by_true_class": [
                          -24,
                          -4,
                          17,
                          -4
                        ],
                        "hand_to_other": 17,
                        "net_correct": -15,
                        "non_tongue": -11,
                        "other_to_hand": -24
                      }
                    },
                    "by_subject": {
                      "A01": {
                        "by_true_class": [
                          -4,
                          3,
                          6,
                          -9
                        ],
                        "hand_to_other": 0,
                        "net_correct": -4,
                        "non_tongue": 5,
                        "other_to_hand": -4
                      },
                      "A02": {
                        "by_true_class": [
                          -27,
                          -6,
                          -1,
                          36
                        ],
                        "hand_to_other": 29,
                        "net_correct": 2,
                        "non_tongue": -34,
                        "other_to_hand": -32
                      },
                      "A03": {
                        "by_true_class": [
                          7,
                          0,
                          10,
                          3
                        ],
                        "hand_to_other": -13,
                        "net_correct": 20,
                        "non_tongue": 17,
                        "other_to_hand": -11
                      },
                      "A04": {
                        "by_true_class": [
                          -69,
                          6,
                          34,
                          10
                        ],
                        "hand_to_other": 93,
                        "net_correct": -19,
                        "non_tongue": -29,
                        "other_to_hand": -70
                      },
                      "A05": {
                        "by_true_class": [
                          7,
                          -14,
                          -8,
                          -6
                        ],
                        "hand_to_other": -10,
                        "net_correct": -21,
                        "non_tongue": -15,
                        "other_to_hand": 15
                      },
                      "A06": {
                        "by_true_class": [
                          30,
                          2,
                          41,
                          -24
                        ],
                        "hand_to_other": -36,
                        "net_correct": 49,
                        "non_tongue": 73,
                        "other_to_hand": 10
                      },
                      "A07": {
                        "by_true_class": [
                          13,
                          2,
                          -5,
                          -16
                        ],
                        "hand_to_other": -19,
                        "net_correct": -6,
                        "non_tongue": 10,
                        "other_to_hand": 17
                      },
                      "A08": {
                        "by_true_class": [
                          -11,
                          2,
                          1,
                          8
                        ],
                        "hand_to_other": 12,
                        "net_correct": 0,
                        "non_tongue": -8,
                        "other_to_hand": -9
                      },
                      "A09": {
                        "by_true_class": [
                          -7,
                          -2,
                          -11,
                          24
                        ],
                        "hand_to_other": 3,
                        "net_correct": 4,
                        "non_tongue": -20,
                        "other_to_hand": -4
                      }
                    },
                    "pooled": {
                      "by_true_class": [
                        -61,
                        -7,
                        67,
                        26
                      ],
                      "hand_to_other": 59,
                      "net_correct": 25,
                      "non_tongue": -1,
                      "other_to_hand": -88
                    }
                  },
                  "S-M4": {
                    "by_seed": {
                      "16": {
                        "by_true_class": [
                          10,
                          37,
                          27,
                          58
                        ],
                        "hand_to_other": 12,
                        "net_correct": 132,
                        "non_tongue": 74,
                        "other_to_hand": -42
                      },
                      "17": {
                        "by_true_class": [
                          -14,
                          64,
                          53,
                          40
                        ],
                        "hand_to_other": 31,
                        "net_correct": 143,
                        "non_tongue": 103,
                        "other_to_hand": -69
                      }
                    },
                    "by_subject": {
                      "A01": {
                        "by_true_class": [
                          -49,
                          12,
                          26,
                          6
                        ],
                        "hand_to_other": 68,
                        "net_correct": -5,
                        "non_tongue": -11,
                        "other_to_hand": -22
                      },
                      "A02": {
                        "by_true_class": [
                          18,
                          34,
                          -14,
                          -1
                        ],
                        "hand_to_other": -36,
                        "net_correct": 37,
                        "non_tongue": 38,
                        "other_to_hand": 28
                      },
                      "A03": {
                        "by_true_class": [
                          -52,
                          0,
                          21,
                          2
                        ],
                        "hand_to_other": 97,
                        "net_correct": -29,
                        "non_tongue": -31,
                        "other_to_hand": -22
                      },
                      "A04": {
                        "by_true_class": [
                          80,
                          -11,
                          -25,
                          15
                        ],
                        "hand_to_other": -86,
                        "net_correct": 59,
                        "non_tongue": 44,
                        "other_to_hand": 60
                      },
                      "A05": {
                        "by_true_class": [
                          -13,
                          21,
                          38,
                          57
                        ],
                        "hand_to_other": 20,
                        "net_correct": 103,
                        "non_tongue": 46,
                        "other_to_hand": -105
                      },
                      "A06": {
                        "by_true_class": [
                          7,
                          22,
                          -34,
                          38
                        ],
                        "hand_to_other": -20,
                        "net_correct": 33,
                        "non_tongue": -5,
                        "other_to_hand": -3
                      },
                      "A07": {
                        "by_true_class": [
                          -17,
                          8,
                          37,
                          28
                        ],
                        "hand_to_other": 26,
                        "net_correct": 56,
                        "non_tongue": 28,
                        "other_to_hand": -63
                      },
                      "A08": {
                        "by_true_class": [
                          26,
                          -11,
                          -4,
                          3
                        ],
                        "hand_to_other": -5,
                        "net_correct": 14,
                        "non_tongue": 11,
                        "other_to_hand": 3
                      },
                      "A09": {
                        "by_true_class": [
                          -4,
                          26,
                          35,
                          -50
                        ],
                        "hand_to_other": -21,
                        "net_correct": 7,
                        "non_tongue": 57,
                        "other_to_hand": 13
                      }
                    },
                    "pooled": {
                      "by_true_class": [
                        -4,
                        101,
                        80,
                        98
                      ],
                      "hand_to_other": 43,
                      "net_correct": 275,
                      "non_tongue": 177,
                      "other_to_hand": -111
                    }
                  }
                },
                "increment_over_S": false,
                "no_control_promotion": true,
                "slot_contribution": {
                  "A": {
                    "fifth_slot_net_fraction": 0.7630477778767562,
                    "mean_true_margin_by_slot": [
                      0.0020829241493910216,
                      0.0017435684000156142,
                      0.0024078948110160233,
                      0.005197229030350762,
                      0.4916746276968078,
                      0.07340642782130855,
                      0.054199641824927876,
                      0.013643966373482221
                    ]
                  },
                  "M4": {
                    "fifth_slot_net_fraction": null,
                    "mean_true_margin_by_slot": [
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0,
                      0.0
                    ]
                  },
                  "S": {
                    "fifth_slot_net_fraction": 0.7367200611421489,
                    "mean_true_margin_by_slot": [
                      0.0013591205347075067,
                      0.002177715320016029,
                      0.003518230669665041,
                      -0.0008442597820374915,
                      0.6977349697733034,
                      0.14304761781132444,
                      0.07203309417944931,
                      0.028056408478341857
                    ]
                  }
                },
                "whole_utility": false
              },
              "outcome": "NO_SIGNAL",
              "peak_mib": {
                "A": 1345,
                "M4": 1333,
                "S": 1345
              },
              "secondary_differences": {
                "abs_hand_bias_pp_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 7.465277777777778,
                    "1": -0.2604166666666667,
                    "2": 7.03125,
                    "3": 1.4756944444444444,
                    "4": -8.680555555555555,
                    "5": -5.46875,
                    "6": -4.600694444444445,
                    "7": 1.1284722222222223,
                    "8": -1.6493055555555556
                  },
                  "by_seed": {
                    "16": -0.5401234567901234,
                    "17": -0.2507716049382716
                  },
                  "mean": -0.39544753086419754
                },
                "abs_hand_bias_pp_A-S": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.3472222222222222,
                    "1": 5.295138888888889,
                    "2": -0.1736111111111111,
                    "3": -4.079861111111111,
                    "4": 2.170138888888889,
                    "5": -3.9930555555555554,
                    "6": 3.125,
                    "7": 1.8229166666666667,
                    "8": 1.1284722222222223
                  },
                  "by_seed": {
                    "16": 0.5015432098765432,
                    "17": 0.7523148148148148
                  },
                  "mean": 0.626929012345679
                },
                "abs_hand_bias_pp_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 7.118055555555555,
                    "1": -5.555555555555555,
                    "2": 7.204861111111111,
                    "3": 5.555555555555555,
                    "4": -10.850694444444445,
                    "5": -1.4756944444444444,
                    "6": -7.725694444444445,
                    "7": -0.6944444444444444,
                    "8": -2.7777777777777777
                  },
                  "by_seed": {
                    "16": -1.0416666666666667,
                    "17": -1.0030864197530864
                  },
                  "mean": -1.0223765432098766
                },
                "coarse_group_auc_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.2863377700617284,
                    "1": -2.1207079475308643,
                    "2": 0.8186246141975309,
                    "3": -2.961033950617284,
                    "4": -3.5771122685185186,
                    "5": -0.6395881558641975,
                    "6": -0.21460262345679013,
                    "7": -0.3502363040123457,
                    "8": -0.12237172067901235
                  },
                  "by_seed": {
                    "16": -0.6937746484910837,
                    "17": -1.4069733796296295
                  },
                  "mean": -1.0503740140603566
                },
                "coarse_group_auc_A-S": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.48647280092592593,
                    "1": 3.4342447916666665,
                    "2": 1.3551311728395061,
                    "3": 0.5594135802469136,
                    "4": 3.818238811728395,
                    "5": 1.0458863811728396,
                    "6": 3.6862220293209877,
                    "7": 0.3080391589506173,
                    "8": -0.4056954089506173
                  },
                  "by_seed": {
                    "16": 1.8594875257201646,
                    "17": 1.0994030778463648
                  },
                  "mean": 1.4794453017832647
                },
                "coarse_group_auc_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.20013503086419754,
                    "1": -5.554952739197531,
                    "2": -0.5365065586419753,
                    "3": -3.5204475308641974,
                    "4": -7.395351080246914,
                    "5": -1.685474537037037,
                    "6": -3.9008246527777777,
                    "7": -0.6582754629629629,
                    "8": 0.2833236882716049
                  },
                  "by_seed": {
                    "16": -2.5532621742112482,
                    "17": -2.5063764574759944
                  },
                  "mean": -2.5298193158436213
                },
                "coarse_hands_feet_auc_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.41714891975308643,
                    "1": -1.4202353395061729,
                    "2": 1.0693962191358024,
                    "3": -3.449315200617284,
                    "4": -5.989583333333333,
                    "5": 0.570264274691358,
                    "6": 0.6775655864197531,
                    "7": -1.1646412037037037,
                    "8": -0.6184895833333334
                  },
                  "by_seed": {
                    "16": -1.075960219478738,
                    "17": -1.3111925582990398
                  },
                  "mean": -1.1935763888888888
                },
                "coarse_hands_feet_auc_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.004822530864197531,
                    "1": -1.048900462962963,
                    "2": 2.961033950617284,
                    "3": -1.7469618055555556,
                    "4": 0.4605516975308642,
                    "5": 2.117091049382716,
                    "6": 3.3878279320987654,
                    "7": -0.5340952932098766,
                    "8": -0.6112557870370371
                  },
                  "by_seed": {
                    "16": 1.4296124828532235,
                    "17": -0.32284164951989025
                  },
                  "mean": 0.5533854166666666
                },
                "coarse_hands_feet_auc_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.4123263888888889,
                    "1": -0.3713348765432099,
                    "2": -1.8916377314814814,
                    "3": -1.7023533950617284,
                    "4": -6.450135030864198,
                    "5": -1.546826774691358,
                    "6": -2.7102623456790123,
                    "7": -0.6305459104938271,
                    "8": -0.007233796296296296
                  },
                  "by_seed": {
                    "16": -2.5055727023319614,
                    "17": -0.9883509087791496
                  },
                  "mean": -1.7469618055555556
                },
                "coarse_hands_tongue_auc_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.15552662037037038,
                    "1": -2.8211805555555554,
                    "2": 0.5678530092592593,
                    "3": -2.472752700617284,
                    "4": -1.1646412037037037,
                    "5": -1.8494405864197532,
                    "6": -1.1067708333333333,
                    "7": 0.46416859567901236,
                    "8": 0.37374614197530864
                  },
                  "by_seed": {
                    "16": -0.31158907750342935,
                    "17": -1.5027542009602195
                  },
                  "mean": -0.9071716392318244
                },
                "coarse_hands_tongue_auc_A-S": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.9681230709876543,
                    "1": 7.917390046296297,
                    "2": -0.2507716049382716,
                    "3": 2.865788966049383,
                    "4": 7.175925925925926,
                    "5": -0.02531828703703704,
                    "6": 3.98461612654321,
                    "7": 1.1501736111111112,
                    "8": -0.20013503086419754
                  },
                  "by_seed": {
                    "16": 2.2893625685871055,
                    "17": 2.52164780521262
                  },
                  "mean": 2.405505186899863
                },
                "coarse_hands_tongue_auc_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.8125964506172839,
                    "1": -10.738570601851851,
                    "2": 0.8186246141975309,
                    "3": -5.338541666666667,
                    "4": -8.34056712962963,
                    "5": -1.824122299382716,
                    "6": -5.0913869598765435,
                    "7": -0.6860050154320988,
                    "8": 0.5738811728395061
                  },
                  "by_seed": {
                    "16": -2.600951646090535,
                    "17": -4.024402006172839
                  },
                  "mean": -3.3126768261316872
                },
                "cross_errors_saved_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -21.0,
                    "1": 5.5,
                    "2": -25.5,
                    "3": 1.5,
                    "4": 40.0,
                    "5": 24.5,
                    "6": 19.5,
                    "7": -0.5,
                    "8": 4.5
                  },
                  "by_seed": {
                    "16": 5.777777777777778,
                    "17": 5.0
                  },
                  "mean": 5.388888888888889
                },
                "cross_errors_saved_A-S": {
                  "both_positive": true,
                  "by_person": {
                    "0": 2.0,
                    "1": 1.5,
                    "2": 12.0,
                    "3": -11.5,
                    "4": -2.5,
                    "5": 13.0,
                    "6": 1.0,
                    "7": -1.5,
                    "8": 0.5
                  },
                  "by_seed": {
                    "16": 2.4444444444444446,
                    "17": 0.7777777777777778
                  },
                  "mean": 1.6111111111111112
                },
                "cross_errors_saved_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -23.0,
                    "1": 4.0,
                    "2": -37.5,
                    "3": 13.0,
                    "4": 42.5,
                    "5": 11.5,
                    "6": 18.5,
                    "7": 1.0,
                    "8": 4.0
                  },
                  "by_seed": {
                    "16": 3.3333333333333335,
                    "17": 4.222222222222222
                  },
                  "mean": 3.7777777777777777
                },
                "feet_tongue_direct_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.5625,
                    "1": 4.6875,
                    "2": 2.4305555555555554,
                    "3": 6.423611111111111,
                    "4": 3.8194444444444446,
                    "5": 3.298611111111111,
                    "6": 1.9097222222222223,
                    "7": 0.6944444444444444,
                    "8": 1.2152777777777777
                  },
                  "by_seed": {
                    "16": 2.970679012345679,
                    "17": 2.816358024691358
                  },
                  "mean": 2.8935185185185186
                },
                "feet_tongue_direct_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.0416666666666667,
                    "1": 1.9097222222222223,
                    "2": 0.5208333333333334,
                    "3": -1.0416666666666667,
                    "4": -1.3888888888888888,
                    "5": 3.4722222222222223,
                    "6": -1.5625,
                    "7": 1.0416666666666667,
                    "8": 2.4305555555555554
                  },
                  "by_seed": {
                    "16": 0.9645061728395061,
                    "17": 0.0
                  },
                  "mean": 0.48225308641975306
                },
                "feet_tongue_direct_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 2.6041666666666665,
                    "1": 2.7777777777777777,
                    "2": 1.9097222222222223,
                    "3": 7.465277777777778,
                    "4": 5.208333333333333,
                    "5": -0.1736111111111111,
                    "6": 3.4722222222222223,
                    "7": -0.3472222222222222,
                    "8": -1.2152777777777777
                  },
                  "by_seed": {
                    "16": 2.006172839506173,
                    "17": 2.816358024691358
                  },
                  "mean": 2.4112654320987654
                },
                "foot_tongue_auc_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 2.876639660493827,
                    "1": 3.062307098765432,
                    "2": 0.9283371913580247,
                    "3": 5.386766975308642,
                    "4": 2.1243248456790123,
                    "5": 4.169077932098766,
                    "6": 2.1556712962962963,
                    "7": 0.5401234567901234,
                    "8": 2.454668209876543
                  },
                  "by_seed": {
                    "16": 2.741340877914952,
                    "17": 2.5248628257887518
                  },
                  "mean": 2.6331018518518516
                },
                "foot_tongue_auc_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.3286072530864197,
                    "1": 0.9862075617283951,
                    "2": -0.1326195987654321,
                    "3": -0.27488425925925924,
                    "4": 0.15432098765432098,
                    "5": 0.36410108024691357,
                    "6": -0.8077739197530864,
                    "7": 1.5552662037037037,
                    "8": -0.5473572530864198
                  },
                  "by_seed": {
                    "16": 0.30810613854595337,
                    "17": -0.3150720164609053
                  },
                  "mean": -0.0034829389574759944
                },
                "foot_tongue_auc_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 4.205246913580247,
                    "1": 2.076099537037037,
                    "2": 1.060956790123457,
                    "3": 5.661651234567901,
                    "4": 1.9700038580246915,
                    "5": 3.8049768518518516,
                    "6": 2.963445216049383,
                    "7": -1.0151427469135803,
                    "8": 3.002025462962963
                  },
                  "by_seed": {
                    "16": 2.4332347393689986,
                    "17": 2.839934842249657
                  },
                  "mean": 2.636584790809328
                },
                "full_group_auc_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.7554012345679013,
                    "1": 0.29477719907407407,
                    "2": -0.9253231095679012,
                    "3": -1.0953173225308641,
                    "4": 0.5853346836419753,
                    "5": 1.3177565586419753,
                    "6": 1.8572771990740742,
                    "7": -0.6251205632716049,
                    "8": 0.10368441358024691
                  },
                  "by_seed": {
                    "16": 0.046885716735253775,
                    "17": -0.10073731138545954
                  },
                  "mean": -0.02692579732510288
                },
                "full_group_auc_A-S": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.3273292824074074,
                    "1": 0.21158854166666666,
                    "2": 1.1911651234567902,
                    "3": -4.138937114197531,
                    "4": 2.1574797453703702,
                    "5": 0.8770978009259259,
                    "6": 2.0875530478395063,
                    "7": 0.6010079089506173,
                    "8": -0.4587432484567901
                  },
                  "by_seed": {
                    "16": 0.25385266632373116,
                    "17": 0.23523233882030178
                  },
                  "mean": 0.24454250257201646
                },
                "full_group_auc_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.4280719521604939,
                    "1": 0.08318865740740741,
                    "2": -2.1164882330246915,
                    "3": 3.0436197916666665,
                    "4": -1.572145061728395,
                    "5": 0.4406587577160494,
                    "6": -0.2302758487654321,
                    "7": -1.2261284722222223,
                    "8": 0.5624276620370371
                  },
                  "by_seed": {
                    "16": -0.20696694958847736,
                    "17": -0.3359696502057613
                  },
                  "mean": -0.27146829989711935
                },
                "full_hands_feet_auc_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -2.173755787037037,
                    "1": -0.6703317901234568,
                    "2": 0.5389178240740741,
                    "3": -2.261766975308642,
                    "4": -2.5221836419753085,
                    "5": 1.0054976851851851,
                    "6": 2.7765721450617282,
                    "7": -2.2183641975308643,
                    "8": 1.0006751543209877
                  },
                  "by_seed": {
                    "16": -0.48895104595336075,
                    "17": -0.5165466392318244
                  },
                  "mean": -0.5027488425925926
                },
                "full_hands_feet_auc_A-S": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.10368441358024691,
                    "1": -1.060956790123457,
                    "2": 1.8578800154320987,
                    "3": -3.9484471450617282,
                    "4": 1.9314236111111112,
                    "5": 3.5240644290123457,
                    "6": 2.707851080246914,
                    "7": 1.1417341820987654,
                    "8": -1.1887538580246915
                  },
                  "by_seed": {
                    "16": 0.8155435528120714,
                    "17": 0.2647033607681756
                  },
                  "mean": 0.5401234567901234
                },
                "full_hands_feet_auc_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -2.07007137345679,
                    "1": 0.390625,
                    "2": -1.3189621913580247,
                    "3": 1.6866801697530864,
                    "4": -4.45360725308642,
                    "5": -2.5185667438271606,
                    "6": 0.06872106481481481,
                    "7": -3.3600983796296298,
                    "8": 2.189429012345679
                  },
                  "by_seed": {
                    "16": -1.3044945987654322,
                    "17": -0.78125
                  },
                  "mean": -1.042872299382716
                },
                "full_hands_tongue_auc_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -1.3370466820987654,
                    "1": 1.259886188271605,
                    "2": -2.3895640432098766,
                    "3": 0.07113233024691358,
                    "4": 3.692853009259259,
                    "5": 1.6300154320987654,
                    "6": 0.9379822530864198,
                    "7": 0.9681230709876543,
                    "8": -0.7933063271604939
                  },
                  "by_seed": {
                    "16": 0.5827224794238683,
                    "17": 0.3150720164609053
                  },
                  "mean": 0.44889724794238683
                },
                "full_hands_tongue_auc_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.5509741512345679,
                    "1": 1.4841338734567902,
                    "2": 0.5244502314814815,
                    "3": -4.329427083333333,
                    "4": 2.3835358796296298,
                    "5": -1.7698688271604939,
                    "6": 1.4672550154320987,
                    "7": 0.06028163580246913,
                    "8": 0.2712673611111111
                  },
                  "by_seed": {
                    "16": -0.30783822016460904,
                    "17": 0.205761316872428
                  },
                  "mean": -0.051038451646090534
                },
                "full_hands_tongue_auc_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.7860725308641975,
                    "1": -0.22424768518518517,
                    "2": -2.914014274691358,
                    "3": 4.400559413580247,
                    "4": 1.3093171296296295,
                    "5": 3.399884259259259,
                    "6": -0.529272762345679,
                    "7": 0.9078414351851852,
                    "8": -1.064573688271605
                  },
                  "by_seed": {
                    "16": 0.8905606995884774,
                    "17": 0.10931069958847736
                  },
                  "mean": 0.4999356995884774
                },
                "group_accuracy_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -3.6458333333333335,
                    "1": 0.9548611111111112,
                    "2": -4.427083333333333,
                    "3": 0.2604166666666667,
                    "4": 6.944444444444445,
                    "5": 4.253472222222222,
                    "6": 3.3854166666666665,
                    "7": -0.08680555555555555,
                    "8": 0.78125
                  },
                  "by_seed": {
                    "16": 1.0030864197530864,
                    "17": 0.8680555555555556
                  },
                  "mean": 0.935570987654321
                },
                "group_accuracy_A-S": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.3472222222222222,
                    "1": 0.2604166666666667,
                    "2": 2.0833333333333335,
                    "3": -1.9965277777777777,
                    "4": -0.4340277777777778,
                    "5": 2.2569444444444446,
                    "6": 0.1736111111111111,
                    "7": -0.2604166666666667,
                    "8": 0.08680555555555555
                  },
                  "by_seed": {
                    "16": 0.4243827160493827,
                    "17": 0.13503086419753085
                  },
                  "mean": 0.2797067901234568
                },
                "group_accuracy_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -3.9930555555555554,
                    "1": 0.6944444444444444,
                    "2": -6.510416666666667,
                    "3": 2.2569444444444446,
                    "4": 7.378472222222222,
                    "5": 1.9965277777777777,
                    "6": 3.2118055555555554,
                    "7": 0.1736111111111111,
                    "8": 0.6944444444444444
                  },
                  "by_seed": {
                    "16": 0.5787037037037037,
                    "17": 0.7330246913580247
                  },
                  "mean": 0.6558641975308642
                },
                "group_errors_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 21.0,
                    "1": -5.5,
                    "2": 25.5,
                    "3": -1.5,
                    "4": -40.0,
                    "5": -24.5,
                    "6": -19.5,
                    "7": 0.5,
                    "8": -4.5
                  },
                  "by_seed": {
                    "16": -5.777777777777778,
                    "17": -5.0
                  },
                  "mean": -5.388888888888889
                },
                "group_errors_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -2.0,
                    "1": -1.5,
                    "2": -12.0,
                    "3": 11.5,
                    "4": 2.5,
                    "5": -13.0,
                    "6": -1.0,
                    "7": 1.5,
                    "8": -0.5
                  },
                  "by_seed": {
                    "16": -2.4444444444444446,
                    "17": -0.7777777777777778
                  },
                  "mean": -1.6111111111111112
                },
                "group_errors_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 23.0,
                    "1": -4.0,
                    "2": 37.5,
                    "3": -13.0,
                    "4": -42.5,
                    "5": -11.5,
                    "6": -18.5,
                    "7": -1.0,
                    "8": -4.0
                  },
                  "by_seed": {
                    "16": -3.3333333333333335,
                    "17": -4.222222222222222
                  },
                  "mean": -3.7777777777777777
                },
                "hand_auc_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 2.2255979938271606,
                    "1": 7.421875,
                    "2": 0.8005401234567902,
                    "3": 2.5848765432098766,
                    "4": 1.6927083333333333,
                    "5": 6.209008487654321,
                    "6": 2.1629050925925926,
                    "7": 1.0247878086419753,
                    "8": -1.181520061728395
                  },
                  "by_seed": {
                    "16": 2.0785108024691357,
                    "17": 3.019440157750343
                  },
                  "mean": 2.5489754801097395
                },
                "hand_auc_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.9186921296296297,
                    "1": -3.3757716049382718,
                    "2": 1.1284722222222223,
                    "3": 0.009645061728395061,
                    "4": -1.0151427469135803,
                    "5": -0.6221064814814815,
                    "6": 0.3038194444444444,
                    "7": 0.05787037037037037,
                    "8": 0.06751543209876543
                  },
                  "by_seed": {
                    "16": -0.37669324417009603,
                    "17": -0.184863683127572
                  },
                  "mean": -0.280778463648834
                },
                "hand_auc_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.3069058641975309,
                    "1": 10.797646604938272,
                    "2": -0.3279320987654321,
                    "3": 2.5752314814814814,
                    "4": 2.707851080246914,
                    "5": 6.831114969135802,
                    "6": 1.8590856481481481,
                    "7": 0.9669174382716049,
                    "8": -1.2490354938271604
                  },
                  "by_seed": {
                    "16": 2.4552040466392318,
                    "17": 3.2043038408779148
                  },
                  "mean": 2.8297539437585733
                },
                "hand_pred_pct_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -8.159722222222221,
                    "1": 0.2604166666666667,
                    "2": -10.15625,
                    "3": -1.4756944444444444,
                    "4": -8.680555555555555,
                    "5": 5.46875,
                    "6": -4.600694444444445,
                    "7": -1.1284722222222223,
                    "8": 2.34375
                  },
                  "by_seed": {
                    "16": -3.0864197530864197,
                    "17": -2.7199074074074074
                  },
                  "mean": -2.903163580246914
                },
                "hand_pred_pct_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.3472222222222222,
                    "1": -5.295138888888889,
                    "2": 0.1736111111111111,
                    "3": -14.149305555555555,
                    "4": 2.170138888888889,
                    "5": 3.9930555555555554,
                    "6": 3.125,
                    "7": -1.8229166666666667,
                    "8": -0.6076388888888888
                  },
                  "by_seed": {
                    "16": -2.044753086419753,
                    "17": -0.7908950617283951
                  },
                  "mean": -1.4178240740740742
                },
                "hand_pred_pct_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -7.8125,
                    "1": 5.555555555555555,
                    "2": -10.32986111111111,
                    "3": 12.67361111111111,
                    "4": -10.850694444444445,
                    "5": 1.4756944444444444,
                    "6": -7.725694444444445,
                    "7": 0.6944444444444444,
                    "8": 2.951388888888889
                  },
                  "by_seed": {
                    "16": -1.0416666666666667,
                    "17": -1.9290123456790123
                  },
                  "mean": -1.4853395061728396
                },
                "hand_to_other_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 34.0,
                    "1": -3.5,
                    "2": 42.0,
                    "3": 3.5,
                    "4": 5.0,
                    "5": -28.0,
                    "6": 3.5,
                    "7": 3.5,
                    "8": -9.0
                  },
                  "by_seed": {
                    "16": 6.0,
                    "17": 5.333333333333333
                  },
                  "mean": 5.666666666666667
                },
                "hand_to_other_A-S": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.0,
                    "1": 14.5,
                    "2": -6.5,
                    "3": 46.5,
                    "4": -5.0,
                    "5": -18.0,
                    "6": -9.5,
                    "7": 6.0,
                    "8": 1.5
                  },
                  "by_seed": {
                    "16": 4.666666666666667,
                    "17": 1.8888888888888888
                  },
                  "mean": 3.2777777777777777
                },
                "hand_to_other_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 34.0,
                    "1": -18.0,
                    "2": 48.5,
                    "3": -43.0,
                    "4": 10.0,
                    "5": -10.0,
                    "6": 13.0,
                    "7": -2.5,
                    "8": -10.5
                  },
                  "by_seed": {
                    "16": 1.3333333333333333,
                    "17": 3.4444444444444446
                  },
                  "mean": 2.388888888888889
                },
                "left_hits_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -26.5,
                    "1": -4.5,
                    "2": -22.5,
                    "3": 5.5,
                    "4": -3.0,
                    "5": 18.5,
                    "6": -2.0,
                    "7": 7.5,
                    "8": -5.5
                  },
                  "by_seed": {
                    "16": -3.0,
                    "17": -4.222222222222222
                  },
                  "mean": -3.611111111111111
                },
                "left_hits_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -2.0,
                    "1": -13.5,
                    "2": 3.5,
                    "3": -34.5,
                    "4": 3.5,
                    "5": 15.0,
                    "6": 6.5,
                    "7": -5.5,
                    "8": -3.5
                  },
                  "by_seed": {
                    "16": -4.111111111111111,
                    "17": -2.6666666666666665
                  },
                  "mean": -3.388888888888889
                },
                "left_hits_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -24.5,
                    "1": 9.0,
                    "2": -26.0,
                    "3": 40.0,
                    "4": -6.5,
                    "5": 3.5,
                    "6": -8.5,
                    "7": 13.0,
                    "8": -2.0
                  },
                  "by_seed": {
                    "16": 1.1111111111111112,
                    "17": -1.5555555555555556
                  },
                  "mean": -0.2222222222222222
                },
                "nll_group_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.022478515796834353,
                    "1": 0.0027642549104353598,
                    "2": 0.03061622819096263,
                    "3": 0.029179221400931488,
                    "4": -0.0889228894094039,
                    "5": -0.0921154232770669,
                    "6": -0.0380466942728791,
                    "7": 0.031143930397608877,
                    "8": 0.0183826252267838
                  },
                  "by_seed": {
                    "16": -0.010634799012220968,
                    "17": -0.008147474551288676
                  },
                  "mean": -0.009391136781754822
                },
                "nll_group_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.014261392511112608,
                    "1": -0.0001747517746339966,
                    "2": -0.014322470705535134,
                    "3": 0.022492985099116736,
                    "4": -0.019886382245711598,
                    "5": -0.2034589170919462,
                    "6": -0.019438099870460912,
                    "7": -0.01162730549693583,
                    "8": 0.02318929271631104
                  },
                  "by_seed": {
                    "16": -0.030682412058278048,
                    "17": -0.015754089465873793
                  },
                  "mean": -0.02321825076207592
                },
                "nll_group_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.008217123285721745,
                    "1": 0.0029390066850693564,
                    "2": 0.044938698896497764,
                    "3": 0.006686236301814752,
                    "4": -0.0690365071636923,
                    "5": 0.11134349381487929,
                    "6": -0.018608594402418188,
                    "7": 0.04277123589454471,
                    "8": -0.004806667489527239
                  },
                  "by_seed": {
                    "16": 0.02004761304605708,
                    "17": 0.007606614914585117
                  },
                  "mean": 0.013827113980321097
                },
                "nll_within_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.004838525369656843,
                    "1": -0.04494567406917027,
                    "2": -0.06343921187593918,
                    "3": -0.05283959057060034,
                    "4": -0.07860840706056729,
                    "5": -0.10602476276726358,
                    "6": -0.08095302246894638,
                    "7": -0.010733723796178374,
                    "8": 0.14927030694971516
                  },
                  "by_seed": {
                    "16": -0.028721309268920543,
                    "17": -0.034264370795366886
                  },
                  "mean": -0.03149284003214372
                },
                "nll_within_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.009901252835635366,
                    "1": 0.020751873359492023,
                    "2": -0.0028186823500282454,
                    "3": 0.003377938820793569,
                    "4": 0.013875753347049546,
                    "5": -0.0667534535346091,
                    "6": 0.010903719612931628,
                    "7": -0.005054809756898204,
                    "8": -0.004694361474561037
                  },
                  "by_seed": {
                    "16": -0.007542227387926703,
                    "17": 0.002984278690105714
                  },
                  "mean": -0.0022789743489104947
                },
                "nll_within_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.005062727465978523,
                    "1": -0.0656975474286623,
                    "2": -0.06062052952591093,
                    "3": -0.056217529391393906,
                    "4": -0.09248416040761684,
                    "5": -0.03927130923265448,
                    "6": -0.09185674208187801,
                    "7": -0.00567891403928017,
                    "8": 0.1539646684242762
                  },
                  "by_seed": {
                    "16": -0.021179081880993836,
                    "17": -0.0372486494854726
                  },
                  "mean": -0.029213865683233215
                },
                "other_to_hand_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -13.0,
                    "1": -2.0,
                    "2": -16.5,
                    "3": -5.0,
                    "4": -45.0,
                    "5": 3.5,
                    "6": -23.0,
                    "7": -3.0,
                    "8": 4.5
                  },
                  "by_seed": {
                    "16": -11.777777777777779,
                    "17": -10.333333333333334
                  },
                  "mean": -11.055555555555555
                },
                "other_to_hand_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -2.0,
                    "1": -16.0,
                    "2": -5.5,
                    "3": -35.0,
                    "4": 7.5,
                    "5": 5.0,
                    "6": 8.5,
                    "7": -4.5,
                    "8": -2.0
                  },
                  "by_seed": {
                    "16": -7.111111111111111,
                    "17": -2.6666666666666665
                  },
                  "mean": -4.888888888888889
                },
                "other_to_hand_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -11.0,
                    "1": 14.0,
                    "2": -11.0,
                    "3": 30.0,
                    "4": -52.5,
                    "5": -1.5,
                    "6": -31.5,
                    "7": 1.5,
                    "8": 6.5
                  },
                  "by_seed": {
                    "16": -4.666666666666667,
                    "17": -7.666666666666667
                  },
                  "mean": -6.166666666666667
                },
                "right_hits_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 7.5,
                    "1": 14.0,
                    "2": 0.0,
                    "3": -2.5,
                    "4": 3.5,
                    "5": 12.0,
                    "6": 5.0,
                    "7": -4.5,
                    "8": 12.0
                  },
                  "by_seed": {
                    "16": 3.7777777777777777,
                    "17": 6.666666666666667
                  },
                  "mean": 5.222222222222222
                },
                "right_hits_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.5,
                    "1": -3.0,
                    "2": 0.0,
                    "3": 3.0,
                    "4": -7.0,
                    "5": 1.0,
                    "6": 1.0,
                    "7": 1.0,
                    "8": -1.0
                  },
                  "by_seed": {
                    "16": -0.3333333333333333,
                    "17": -0.4444444444444444
                  },
                  "mean": -0.3888888888888889
                },
                "right_hits_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 6.0,
                    "1": 17.0,
                    "2": 0.0,
                    "3": -5.5,
                    "4": 10.5,
                    "5": 11.0,
                    "6": 4.0,
                    "7": -5.5,
                    "8": 13.0
                  },
                  "by_seed": {
                    "16": 4.111111111111111,
                    "17": 7.111111111111111
                  },
                  "mean": 5.611111111111111
                },
                "true_hand_direct_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.2152777777777777,
                    "1": 4.340277777777778,
                    "2": 3.8194444444444446,
                    "3": 5.034722222222222,
                    "4": 1.0416666666666667,
                    "5": 5.555555555555555,
                    "6": 3.4722222222222223,
                    "7": 2.7777777777777777,
                    "8": -0.8680555555555556
                  },
                  "by_seed": {
                    "16": 2.623456790123457,
                    "17": 3.240740740740741
                  },
                  "mean": 2.932098765432099
                },
                "true_hand_direct_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.1736111111111111,
                    "1": -4.6875,
                    "2": 0.8680555555555556,
                    "3": 1.7361111111111112,
                    "4": -2.6041666666666665,
                    "5": 0.1736111111111111,
                    "6": 1.2152777777777777,
                    "7": -0.6944444444444444,
                    "8": -0.5208333333333334
                  },
                  "by_seed": {
                    "16": -0.11574074074074074,
                    "17": -0.8487654320987654
                  },
                  "mean": -0.48225308641975306
                },
                "true_hand_direct_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.0416666666666667,
                    "1": 9.027777777777779,
                    "2": 2.951388888888889,
                    "3": 3.298611111111111,
                    "4": 3.6458333333333335,
                    "5": 5.381944444444445,
                    "6": 2.2569444444444446,
                    "7": 3.4722222222222223,
                    "8": -0.3472222222222222
                  },
                  "by_seed": {
                    "16": 2.7391975308641974,
                    "17": 4.089506172839506
                  },
                  "mean": 3.4143518518518516
                },
                "within_auc_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 2.5511188271604937,
                    "1": 5.242091049382716,
                    "2": 0.8644386574074074,
                    "3": 3.985821759259259,
                    "4": 1.9085165895061729,
                    "5": 5.1890432098765435,
                    "6": 2.1592881944444446,
                    "7": 0.7824556327160493,
                    "8": 0.6365740740740741
                  },
                  "by_seed": {
                    "16": 2.409925840192044,
                    "17": 2.7721514917695473
                  },
                  "mean": 2.5910386659807956
                },
                "within_auc_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.20495756172839505,
                    "1": -1.1947820216049383,
                    "2": 0.4979263117283951,
                    "3": -0.1326195987654321,
                    "4": -0.43041087962962965,
                    "5": -0.12900270061728394,
                    "6": -0.251977237654321,
                    "7": 0.8065682870370371,
                    "8": -0.23992091049382716
                  },
                  "by_seed": {
                    "16": -0.03429355281207133,
                    "17": -0.2499678497942387
                  },
                  "mean": -0.142130701303155
                },
                "within_auc_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 2.756076388888889,
                    "1": 6.436873070987654,
                    "2": 0.36651234567901236,
                    "3": 4.1184413580246915,
                    "4": 2.3389274691358026,
                    "5": 5.318045910493828,
                    "6": 2.4112654320987654,
                    "7": -0.024112654320987654,
                    "8": 0.8764949845679012
                  },
                  "by_seed": {
                    "16": 2.4442193930041154,
                    "17": 3.022119341563786
                  },
                  "mean": 2.7331693672839505
                },
                "within_blocked_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 12.5,
                    "1": 6.5,
                    "2": 22.5,
                    "3": 13.0,
                    "4": -27.0,
                    "5": -15.5,
                    "6": -9.5,
                    "7": 3.0,
                    "8": -4.5
                  },
                  "by_seed": {
                    "16": -3.0,
                    "17": 3.2222222222222223
                  },
                  "mean": 0.1111111111111111
                },
                "within_blocked_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.5,
                    "1": -9.0,
                    "2": -6.0,
                    "3": 11.5,
                    "4": -1.0,
                    "5": -14.0,
                    "6": 2.0,
                    "7": 1.0,
                    "8": 3.5
                  },
                  "by_seed": {
                    "16": -2.0,
                    "17": -0.7777777777777778
                  },
                  "mean": -1.3888888888888888
                },
                "within_blocked_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 13.0,
                    "1": 15.5,
                    "2": 28.5,
                    "3": 1.5,
                    "4": -26.0,
                    "5": -1.5,
                    "6": -11.5,
                    "7": 2.0,
                    "8": -8.0
                  },
                  "by_seed": {
                    "16": -1.0,
                    "17": 4.0
                  },
                  "mean": 1.5
                },
                "within_correct_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 8.0,
                    "1": 26.0,
                    "2": 18.0,
                    "3": 33.0,
                    "4": 14.0,
                    "5": 25.5,
                    "6": 15.5,
                    "7": 10.0,
                    "8": 1.0
                  },
                  "by_seed": {
                    "16": 16.11111111111111,
                    "17": 17.444444444444443
                  },
                  "mean": 16.77777777777778
                },
                "within_correct_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -2.5,
                    "1": -8.0,
                    "2": 4.0,
                    "3": 2.0,
                    "4": -11.5,
                    "5": 10.5,
                    "6": -1.0,
                    "7": 1.0,
                    "8": 5.5
                  },
                  "by_seed": {
                    "16": 2.4444444444444446,
                    "17": -2.4444444444444446
                  },
                  "mean": 0.0
                },
                "within_correct_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 10.5,
                    "1": 34.0,
                    "2": 14.0,
                    "3": 31.0,
                    "4": 25.5,
                    "5": 15.0,
                    "6": 16.5,
                    "7": 9.0,
                    "8": -4.5
                  },
                  "by_seed": {
                    "16": 13.666666666666666,
                    "17": 19.88888888888889
                  },
                  "mean": 16.77777777777778
                },
                "within_errors_saved_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 16.5,
                    "1": 14.0,
                    "2": 21.0,
                    "3": 18.5,
                    "4": 1.0,
                    "5": 16.5,
                    "6": 5.5,
                    "7": 7.5,
                    "8": 1.0
                  },
                  "by_seed": {
                    "16": 13.333333333333334,
                    "17": 9.222222222222221
                  },
                  "mean": 11.277777777777779
                },
                "within_errors_saved_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -4.0,
                    "1": -0.5,
                    "2": -2.0,
                    "3": 2.0,
                    "4": -8.0,
                    "5": 11.5,
                    "6": -4.0,
                    "7": 1.5,
                    "8": 1.5
                  },
                  "by_seed": {
                    "16": 2.0,
                    "17": -2.4444444444444446
                  },
                  "mean": -0.2222222222222222
                },
                "within_errors_saved_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 20.5,
                    "1": 14.5,
                    "2": 23.0,
                    "3": 16.5,
                    "4": 9.0,
                    "5": 5.0,
                    "6": 9.5,
                    "7": 6.0,
                    "8": -0.5
                  },
                  "by_seed": {
                    "16": 11.333333333333334,
                    "17": 11.666666666666666
                  },
                  "mean": 11.5
                }
              },
              "selection_or_promotion": false
            }
          },
          "fit_count": 54,
          "fit_seal_sha256": "3d9104a9609d83afb8b1bcd8f6928bf19d8db59d0a139bc8dea36e075be80d51",
          "hosts_sha256": "71890e8889470da21e25a0c9ce9304c77b47c9b0455b9c93ee89e375b135b2db",
          "intake_proof": {
            "analysis_receipt_sha256": "4faf59a294d8f0992f75ecf35e447eda028dddb16f77da75dd14accdf7223d30",
            "artifact_manifest_sha256": "576f0afd74619c3eae49d00bb689f78c7a0abb9ddb288b144b160cb30f2b9a3c",
            "contract_sha256": "ebd9ba9db42c0e58398b0af2c9aa6f2c8b36ccbb4bebc75aef9057894551fdb6",
            "full_payload_local": false,
            "intake_scope": "analysis_v1",
            "run_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-full-w1",
            "transaction_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-tx",
            "transfer_bytes": 20226721,
            "verified": true
          },
          "next_training_authorized": false,
          "outcome": "NO_SIGNAL",
          "round_id": "mvcnet-coarse-recheck-001-v1",
          "run_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-full-w1",
          "source_only_weighted_ce_selection_changes": [],
          "transaction_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-tx"
        },
        "next_training_authorized": false,
        "reason": "STOP_CROSS_GROUP_COST",
        "round_id": "mvcnet-coarse-recheck-001-v1",
        "run_action": "STOP"
      },
      "decision_record": "ai4s/programs/mvcnet/research/mvcnet-coarse-recheck-001-v1_decision.yaml",
      "evidence_id": "AI4S-MVCNET-mvcnet-coarse-recheck-001-v1",
      "round_id": "mvcnet-coarse-recheck-001-v1",
      "run": {
        "bundle_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-bundle",
        "dispatch_status": "REMOTE_ACCEPTED",
        "estimated_training_hours": 18.0,
        "execution_mode": "user_managed",
        "executor_id": "lab10",
        "planned_units": 111,
        "recorded_at": "2026-12-22T13:53:07.438579+00:00",
        "round_id": "mvcnet-coarse-recheck-001-v1",
        "run_prefix": "2026-12-22_mvcnet_coarse_recheck_001_lab10",
        "transaction_operations": [
          {
            "operation": "upload",
            "recorded_at": "2026-12-22T13:56:06.886209+00:00",
            "result": {
              "action": "UPLOADED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-full-w1"
            }
          },
          {
            "operation": "launch",
            "recorded_at": "2026-12-22T13:56:41.437595+00:00",
            "result": {
              "action": "SUBMISSION_SENT_NOT_VERIFIED",
              "monitor_powershell": "[REDACTED_MACHINE]",
              "run_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-full-w1"
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-22T13:57:19.687152+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "qualification",
              "run_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ebd9ba9db42c0e58398b0af2c9aa6f2c8b36ccbb4bebc75aef9057894551fdb6",
                "execution_seconds": 35.9581401348114,
                "queue_seconds": 0.9576942920684814,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-full-w1",
                "transaction_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 36.91583442687988
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-22T13:58:10.003529+00:00",
            "result": {
              "action": "RECONCILE_SAME_NODE",
              "node_id": "science",
              "run_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-full-w1",
              "status": "RUNNING",
              "timing": {
                "contract_sha256": "ebd9ba9db42c0e58398b0af2c9aa6f2c8b36ccbb4bebc75aef9057894551fdb6",
                "execution_seconds": 85.28797101974487,
                "queue_seconds": 1.9085986614227295,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-full-w1",
                "transaction_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 87.1965696811676
              }
            }
          },
          {
            "operation": "probe",
            "recorded_at": "2026-12-22T14:21:27.733154+00:00",
            "result": {
              "action": "FETCH_VERIFY_INTAKE",
              "run_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-full-w1",
              "scientific_stop_boundary": "NEXT_SCIENTIFIC_DECISION",
              "timing": {
                "contract_sha256": "ebd9ba9db42c0e58398b0af2c9aa6f2c8b36ccbb4bebc75aef9057894551fdb6",
                "execution_seconds": 892.8420569896698,
                "queue_seconds": 2.9071433544158936,
                "queue_time_policy": "exclude_resource_wait",
                "run_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-full-w1",
                "transaction_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-tx",
                "waiting_for_resources": false,
                "wall_seconds": 895.7492003440857
              }
            }
          },
          {
            "operation": "fetch",
            "recorded_at": "2026-12-22T14:24:54.842546+00:00",
            "result": {
              "analysis_receipt_sha256": "4faf59a294d8f0992f75ecf35e447eda028dddb16f77da75dd14accdf7223d30",
              "artifact_manifest_sha256": "576f0afd74619c3eae49d00bb689f78c7a0abb9ddb288b144b160cb30f2b9a3c",
              "contract_sha256": "ebd9ba9db42c0e58398b0af2c9aa6f2c8b36ccbb4bebc75aef9057894551fdb6",
              "full_payload_local": false,
              "intake_scope": "analysis_v1",
              "run_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-full-w1",
              "transaction_id": "2026-12-22_mvcnet_coarse_recheck_001_lab10-tx",
              "transfer_bytes": 20226721,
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
        "mvcnet_sa4_analysis": {
          "arm_pass": {
            "A": false,
            "S": false
          },
          "check_count": 540,
          "contract_sha256": "197fd38971e236c03ed5fdd6f1689a9ddf9fe7770e3dd4514c65884f384a8a31",
          "datasets": {
            "BNCI2014001": {
              "arm_means_pct": {
                "A": 62.36882716049383,
                "B0": 56.40817901234568,
                "M4": 59.467592592592595,
                "S": 61.92515432098765,
                "S0": 58.692129629629626
              },
              "cell_accuracy_pct": {
                "A": [
                  [
                    61.111111111111114,
                    63.71527777777778,
                    64.40972222222223,
                    63.888888888888886,
                    63.020833333333336
                  ],
                  [
                    51.388888888888886,
                    52.083333333333336,
                    47.395833333333336,
                    48.611111111111114,
                    50.34722222222222
                  ],
                  [
                    78.29861111111111,
                    78.29861111111111,
                    79.86111111111111,
                    77.08333333333333,
                    77.08333333333333
                  ],
                  [
                    56.770833333333336,
                    53.47222222222222,
                    57.11805555555556,
                    55.38194444444444,
                    55.38194444444444
                  ],
                  [
                    56.076388888888886,
                    57.986111111111114,
                    54.6875,
                    57.291666666666664,
                    55.729166666666664
                  ],
                  [
                    49.479166666666664,
                    51.041666666666664,
                    50.69444444444444,
                    49.826388888888886,
                    51.5625
                  ],
                  [
                    72.04861111111111,
                    71.52777777777777,
                    72.22222222222223,
                    69.61805555555556,
                    73.26388888888889
                  ],
                  [
                    71.70138888888889,
                    71.00694444444444,
                    70.13888888888889,
                    71.52777777777777,
                    72.56944444444444
                  ],
                  [
                    63.888888888888886,
                    66.84027777777777,
                    61.979166666666664,
                    64.23611111111111,
                    64.93055555555556
                  ]
                ],
                "B0": [
                  [
                    64.40972222222223,
                    63.541666666666664,
                    64.75694444444444,
                    64.0625,
                    64.0625
                  ],
                  [
                    40.625,
                    40.104166666666664,
                    41.31944444444444,
                    38.541666666666664,
                    40.625
                  ],
                  [
                    79.16666666666667,
                    77.43055555555556,
                    79.86111111111111,
                    78.81944444444444,
                    75.69444444444444
                  ],
                  [
                    47.74305555555556,
                    50.69444444444444,
                    46.875,
                    49.13194444444444,
                    46.875
                  ],
                  [
                    43.40277777777778,
                    41.84027777777778,
                    43.576388888888886,
                    45.486111111111114,
                    45.3125
                  ],
                  [
                    44.09722222222222,
                    38.888888888888886,
                    39.583333333333336,
                    41.31944444444444,
                    40.451388888888886
                  ],
                  [
                    55.38194444444444,
                    55.38194444444444,
                    56.59722222222222,
                    54.166666666666664,
                    54.513888888888886
                  ],
                  [
                    69.61805555555556,
                    68.22916666666667,
                    66.49305555555556,
                    71.70138888888889,
                    68.22916666666667
                  ],
                  [
                    68.22916666666667,
                    66.49305555555556,
                    68.22916666666667,
                    67.70833333333333,
                    69.09722222222223
                  ]
                ],
                "M4": [
                  [
                    62.5,
                    63.541666666666664,
                    61.458333333333336,
                    64.75694444444444,
                    60.763888888888886
                  ],
                  [
                    43.576388888888886,
                    48.611111111111114,
                    45.138888888888886,
                    45.833333333333336,
                    47.74305555555556
                  ],
                  [
                    79.16666666666667,
                    76.21527777777777,
                    78.47222222222223,
                    76.38888888888889,
                    79.16666666666667
                  ],
                  [
                    51.90972222222222,
                    50.69444444444444,
                    50.86805555555556,
                    51.736111111111114,
                    52.951388888888886
                  ],
                  [
                    45.65972222222222,
                    50.69444444444444,
                    44.09722222222222,
                    47.916666666666664,
                    48.611111111111114
                  ],
                  [
                    46.701388888888886,
                    50.173611111111114,
                    47.22222222222222,
                    46.00694444444444,
                    45.3125
                  ],
                  [
                    68.22916666666667,
                    69.09722222222223,
                    70.3125,
                    67.36111111111111,
                    66.49305555555556
                  ],
                  [
                    71.00694444444444,
                    68.05555555555556,
                    69.79166666666667,
                    73.09027777777777,
                    69.61805555555556
                  ],
                  [
                    63.36805555555556,
                    63.541666666666664,
                    65.27777777777777,
                    63.36805555555556,
                    63.541666666666664
                  ]
                ],
                "S": [
                  [
                    66.66666666666667,
                    67.36111111111111,
                    64.40972222222223,
                    64.93055555555556,
                    63.888888888888886
                  ],
                  [
                    54.166666666666664,
                    51.21527777777778,
                    48.611111111111114,
                    47.916666666666664,
                    48.611111111111114
                  ],
                  [
                    72.56944444444444,
                    75.52083333333333,
                    77.77777777777777,
                    74.82638888888889,
                    75.34722222222223
                  ],
                  [
                    55.90277777777778,
                    54.513888888888886,
                    50.86805555555556,
                    56.94444444444444,
                    52.77777777777778
                  ],
                  [
                    55.729166666666664,
                    55.55555555555556,
                    60.06944444444444,
                    57.11805555555556,
                    55.03472222222222
                  ],
                  [
                    47.916666666666664,
                    51.388888888888886,
                    46.701388888888886,
                    46.701388888888886,
                    49.479166666666664
                  ],
                  [
                    72.91666666666667,
                    73.4375,
                    72.56944444444444,
                    70.13888888888889,
                    71.00694444444444
                  ],
                  [
                    70.83333333333333,
                    72.91666666666667,
                    72.22222222222223,
                    72.74305555555556,
                    71.35416666666667
                  ],
                  [
                    64.0625,
                    61.63194444444444,
                    61.28472222222222,
                    64.0625,
                    64.93055555555556
                  ]
                ],
                "S0": [
                  [
                    66.66666666666667,
                    68.57638888888889,
                    70.48611111111111,
                    67.01388888888889,
                    67.70833333333333
                  ],
                  [
                    44.44444444444444,
                    44.09722222222222,
                    42.1875,
                    42.88194444444444,
                    43.576388888888886
                  ],
                  [
                    77.43055555555556,
                    80.38194444444444,
                    79.51388888888889,
                    79.6875,
                    78.99305555555556
                  ],
                  [
                    53.81944444444444,
                    52.43055555555556,
                    52.25694444444444,
                    51.736111111111114,
                    51.90972222222222
                  ],
                  [
                    41.84027777777778,
                    43.40277777777778,
                    42.013888888888886,
                    43.40277777777778,
                    44.61805555555556
                  ],
                  [
                    43.229166666666664,
                    40.97222222222222,
                    41.49305555555556,
                    41.31944444444444,
                    41.666666666666664
                  ],
                  [
                    60.763888888888886,
                    62.326388888888886,
                    62.326388888888886,
                    59.375,
                    59.375
                  ],
                  [
                    73.09027777777777,
                    73.26388888888889,
                    70.65972222222223,
                    68.22916666666667,
                    71.52777777777777
                  ],
                  [
                    67.70833333333333,
                    71.52777777777777,
                    67.01388888888889,
                    65.45138888888889,
                    68.75
                  ]
                ]
              },
              "contrasts": {
                "A-B0": {
                  "average_pp": 5.960648148148148,
                  "by_person": [
                    -0.9375,
                    9.722222222222221,
                    -0.06944444444444445,
                    7.361111111111111,
                    12.430555555555555,
                    9.652777777777779,
                    16.52777777777778,
                    2.5347222222222223,
                    -3.576388888888889
                  ],
                  "by_seed": [
                    5.343364197530864,
                    7.040895061728395,
                    5.690586419753086,
                    5.169753086419753,
                    6.558641975308642
                  ],
                  "leave_one_min": 4.639756944444445,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 6,
                  "positive_seeds": 5,
                  "worst": -3.576388888888889
                },
                "A-M4": {
                  "auc_pp": 1.4354888260173908,
                  "average_pp": 2.9012345679012346,
                  "balanced_pp": 2.9012345679012346,
                  "by_person": [
                    0.625,
                    3.7847222222222223,
                    0.24305555555555555,
                    3.9930555555555554,
                    8.958333333333334,
                    3.4375,
                    3.4375,
                    1.0763888888888888,
                    0.5555555555555556
                  ],
                  "by_seed": [
                    3.1828703703703702,
                    2.816358024691358,
                    2.8742283950617282,
                    2.334104938271605,
                    3.298611111111111
                  ],
                  "cross_delta": -281,
                  "directional_count_delta": [
                    93,
                    -374
                  ],
                  "directional_pp": [
                    0.7175925925925926,
                    -2.8858024691358026
                  ],
                  "guard": true,
                  "leave_one_min": 2.1440972222222223,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 9,
                  "positive_seeds": 5,
                  "right_to_wrong": 1806,
                  "worst": 0.24305555555555555,
                  "wrong_to_right": 2558
                },
                "A-S": {
                  "auc_pp": 0.05740597850935103,
                  "average_pp": 0.44367283950617287,
                  "balanced_pp": 0.44367283950617287,
                  "by_person": [
                    -2.2222222222222223,
                    -0.1388888888888889,
                    2.9166666666666665,
                    1.4236111111111112,
                    -0.3472222222222222,
                    2.0833333333333335,
                    -0.2777777777777778,
                    -0.625,
                    1.1805555555555556
                  ],
                  "by_seed": [
                    0.0,
                    0.2700617283950617,
                    0.44367283950617287,
                    0.23148148148148148,
                    1.2731481481481481
                  ],
                  "cross_delta": -121,
                  "directional_count_delta": [
                    -35,
                    -86
                  ],
                  "directional_pp": [
                    -0.2700617283950617,
                    -0.6635802469135802
                  ],
                  "guard": true,
                  "leave_one_min": 0.1345486111111111,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 4,
                  "positive_seeds": 4,
                  "right_to_wrong": 1645,
                  "worst": -2.2222222222222223,
                  "wrong_to_right": 1760
                },
                "A-S0": {
                  "average_pp": 3.6766975308641974,
                  "by_person": [
                    -4.861111111111111,
                    6.527777777777778,
                    -1.0763888888888888,
                    3.1944444444444446,
                    13.29861111111111,
                    8.784722222222221,
                    10.902777777777779,
                    0.034722222222222224,
                    -3.7152777777777777
                  ],
                  "by_seed": [
                    3.5300925925925926,
                    3.2214506172839505,
                    3.3950617283950617,
                    4.263117283950617,
                    3.9737654320987654
                  ],
                  "leave_one_min": 2.4739583333333335,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 6,
                  "positive_seeds": 5,
                  "worst": -4.861111111111111
                },
                "M4-B0": {
                  "average_pp": 3.059413580246914,
                  "by_person": [
                    -1.5625,
                    5.9375,
                    -0.3125,
                    3.3680555555555554,
                    3.4722222222222223,
                    6.215277777777778,
                    13.090277777777779,
                    1.4583333333333333,
                    -4.131944444444445
                  ],
                  "by_seed": [
                    2.1604938271604937,
                    4.224537037037037,
                    2.816358024691358,
                    2.8356481481481484,
                    3.260030864197531
                  ],
                  "leave_one_min": 1.8055555555555556,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 6,
                  "positive_seeds": 5,
                  "worst": -4.131944444444445
                },
                "M4-S0": {
                  "average_pp": 0.7754629629629629,
                  "by_person": [
                    -5.486111111111111,
                    2.7430555555555554,
                    -1.3194444444444444,
                    -0.7986111111111112,
                    4.340277777777778,
                    5.347222222222222,
                    7.465277777777778,
                    -1.0416666666666667,
                    -4.270833333333333
                  ],
                  "by_seed": [
                    0.3472222222222222,
                    0.4050925925925926,
                    0.5208333333333334,
                    1.9290123456790123,
                    0.6751543209876543
                  ],
                  "leave_one_min": -0.06076388888888889,
                  "lose10": 0,
                  "lose5": 1,
                  "positive_people": 4,
                  "positive_seeds": 5,
                  "worst": -5.486111111111111
                },
                "S-B0": {
                  "average_pp": 5.5169753086419755,
                  "by_person": [
                    1.2847222222222223,
                    9.86111111111111,
                    -2.986111111111111,
                    5.9375,
                    12.777777777777779,
                    7.569444444444445,
                    16.805555555555557,
                    3.1597222222222223,
                    -4.756944444444445
                  ],
                  "by_seed": [
                    5.343364197530864,
                    6.770833333333333,
                    5.246913580246914,
                    4.938271604938271,
                    5.285493827160494
                  ],
                  "leave_one_min": 4.105902777777778,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 7,
                  "positive_seeds": 5,
                  "worst": -4.756944444444445
                },
                "S-M4": {
                  "auc_pp": 1.3780828475080398,
                  "average_pp": 2.4575617283950617,
                  "balanced_pp": 2.4575617283950617,
                  "by_person": [
                    2.8472222222222223,
                    3.923611111111111,
                    -2.673611111111111,
                    2.5694444444444446,
                    9.305555555555555,
                    1.3541666666666667,
                    3.7152777777777777,
                    1.7013888888888888,
                    -0.625
                  ],
                  "by_seed": [
                    3.1828703703703702,
                    2.5462962962962963,
                    2.4305555555555554,
                    2.1026234567901234,
                    2.025462962962963
                  ],
                  "cross_delta": -160,
                  "directional_count_delta": [
                    128,
                    -288
                  ],
                  "directional_pp": [
                    0.9876543209876543,
                    -2.2222222222222223
                  ],
                  "guard": true,
                  "leave_one_min": 1.6015625,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 7,
                  "positive_seeds": 5,
                  "right_to_wrong": 2376,
                  "worst": -2.673611111111111,
                  "wrong_to_right": 3013
                },
                "S-S0": {
                  "average_pp": 3.2330246913580245,
                  "by_person": [
                    -2.638888888888889,
                    6.666666666666667,
                    -3.9930555555555554,
                    1.7708333333333333,
                    13.645833333333334,
                    6.701388888888889,
                    11.180555555555555,
                    0.6597222222222222,
                    -4.895833333333333
                  ],
                  "by_seed": [
                    3.5300925925925926,
                    2.951388888888889,
                    2.951388888888889,
                    4.031635802469136,
                    2.700617283950617
                  ],
                  "leave_one_min": 1.9314236111111112,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 6,
                  "positive_seeds": 5,
                  "worst": -4.895833333333333
                }
              },
              "dataset": "BNCI2014001",
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "A": {
                    "selected": {
                      "gradient_l2": 20.478323300679524,
                      "train_acc": 0.7786231884057969,
                      "train_loss": 2.6209122923598898,
                      "val_acc": 0.7707375478927203,
                      "val_ce_original": 0.6568825859935195
                    },
                    "selected_epoch_median": 91.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 20.18672409481472,
                        "train_acc": 0.5664468599033816,
                        "train_loss": 4.293102081077766,
                        "val_acc": 0.597624521072797,
                        "val_ce_original": 0.9981480235523648
                      },
                      "11-20": {
                        "gradient_l2": 22.876617196400957,
                        "train_acc": 0.6873713768115942,
                        "train_loss": 3.4553370624849165,
                        "val_acc": 0.6929430076628352,
                        "val_ce_original": 0.8052120572990842
                      },
                      "21-30": {
                        "gradient_l2": 22.550493344200984,
                        "train_acc": 0.7201461352657005,
                        "train_loss": 3.175914105382459,
                        "val_acc": 0.7175598659003832,
                        "val_ce_original": 0.7485700738893616
                      },
                      "81-90": {
                        "gradient_l2": 21.309838326772052,
                        "train_acc": 0.7771654589371981,
                        "train_loss": 2.6264143244425457,
                        "val_acc": 0.7546599616858237,
                        "val_ce_original": 0.6706113279020344
                      },
                      "91-100": {
                        "gradient_l2": 21.08409017986721,
                        "train_acc": 0.780854468599034,
                        "train_loss": 2.589033243181148,
                        "val_acc": 0.7559506704980843,
                        "val_ce_original": 0.6686423636520351
                      }
                    }
                  },
                  "M4": {
                    "selected": {
                      "gradient_l2": 19.038584815131294,
                      "train_acc": 0.7365519323671499,
                      "train_loss": 2.7983352018042087,
                      "val_acc": 0.7481321839080459,
                      "val_ce_original": 0.7188562228944565
                    },
                    "selected_epoch_median": 90.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 16.444002297719315,
                        "train_acc": 0.5315748792270532,
                        "train_loss": 4.393926319363473,
                        "val_acc": 0.5707878352490421,
                        "val_ce_original": 1.054505639747337
                      },
                      "11-20": {
                        "gradient_l2": 19.991906831529402,
                        "train_acc": 0.6432977053140095,
                        "train_loss": 3.6094887780960487,
                        "val_acc": 0.6684841954022989,
                        "val_ce_original": 0.8695773308762801
                      },
                      "21-30": {
                        "gradient_l2": 19.87353438483344,
                        "train_acc": 0.6741159420289855,
                        "train_loss": 3.3502464080130916,
                        "val_acc": 0.6910344827586208,
                        "val_ce_original": 0.8171882237681637
                      },
                      "81-90": {
                        "gradient_l2": 19.907862305111355,
                        "train_acc": 0.7346944444444446,
                        "train_loss": 2.8010928014366105,
                        "val_acc": 0.7321168582375479,
                        "val_ce_original": 0.7310965110284311
                      },
                      "91-100": {
                        "gradient_l2": 19.773269935184057,
                        "train_acc": 0.7395247584541063,
                        "train_loss": 2.762537939100887,
                        "val_acc": 0.7331944444444444,
                        "val_ce_original": 0.7264157742703402
                      }
                    }
                  },
                  "S": {
                    "selected": {
                      "gradient_l2": 25.709965091281468,
                      "train_acc": 0.7840519323671498,
                      "train_loss": 2.2844894569952374,
                      "val_acc": 0.7655651340996168,
                      "val_ce_original": 0.6664737691040392
                    },
                    "selected_epoch_median": 90.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 28.023582331339522,
                        "train_acc": 0.5633786231884058,
                        "train_loss": 4.133084624115078,
                        "val_acc": 0.5907950191570881,
                        "val_ce_original": 1.0122840996362545
                      },
                      "11-20": {
                        "gradient_l2": 30.83516024695502,
                        "train_acc": 0.6867083333333334,
                        "train_loss": 3.189149825477051,
                        "val_acc": 0.6872198275862069,
                        "val_ce_original": 0.8187019049194125
                      },
                      "21-30": {
                        "gradient_l2": 29.631631240844733,
                        "train_acc": 0.7212826086956522,
                        "train_loss": 2.8762898150029312,
                        "val_acc": 0.709956896551724,
                        "val_ce_original": 0.7616349253875238
                      },
                      "81-90": {
                        "gradient_l2": 26.309942936367463,
                        "train_acc": 0.7820458937198069,
                        "train_loss": 2.290541783589513,
                        "val_acc": 0.7488984674329503,
                        "val_ce_original": 0.6799744259074882
                      },
                      "91-100": {
                        "gradient_l2": 25.732128770616317,
                        "train_acc": 0.786324275362319,
                        "train_loss": 2.24782088926012,
                        "val_acc": 0.7509913793103448,
                        "val_ce_original": 0.6775009453296662
                      }
                    }
                  }
                }
              },
              "profiles": {
                "A": {
                  "abs_detail_slot1": 0.20015883616007066,
                  "abs_detail_slot2": 0.19776406255868087,
                  "abs_detail_slot3": 0.18133620659959512,
                  "abs_detail_slot4": 0.18589034731765422,
                  "abs_detail_slot5": 0.792480875681428,
                  "abs_detail_slot6": 0.34040230475785904,
                  "abs_detail_slot7": 0.28458029822895753,
                  "abs_detail_slot8": 0.2279994599674179,
                  "accuracy": 62.36882716049383,
                  "balanced": 62.36882716049383,
                  "called_0": 22.604166666666668,
                  "called_1": 25.44753086419753,
                  "called_2": 26.63966049382716,
                  "called_3": 25.308641975308642,
                  "confusion": [
                    [
                      3906,
                      745,
                      1044,
                      785
                    ],
                    [
                      595,
                      4063,
                      977,
                      845
                    ],
                    [
                      728,
                      877,
                      4071,
                      804
                    ],
                    [
                      630,
                      911,
                      813,
                      4126
                    ]
                  ],
                  "detail_margin_slot1": 0.0014272045320987369,
                  "detail_margin_slot2": -0.011416775759666669,
                  "detail_margin_slot3": -0.011160079744081829,
                  "detail_margin_slot4": -0.008688029097040736,
                  "detail_margin_slot5": 0.2222113129473341,
                  "detail_margin_slot6": 0.013086612019344648,
                  "detail_margin_slot7": 0.013999033673161139,
                  "detail_margin_slot8": -0.006378381498339537,
                  "full_group_auc": 84.14887688614542,
                  "hands_out": 3651,
                  "main_accuracy": 58.69598765432099,
                  "main_group_auc": 83.45475394375856,
                  "main_pair_auc": 88.61938085848195,
                  "max_fit_mib": 1345,
                  "max_observed_fit_mib": 1345,
                  "median_fit_seconds": 424.526,
                  "nll": 1.0954727243072355,
                  "others_in": 3146,
                  "pair_auc": 90.52235153749429,
                  "per_seed": [
                    {
                      "accuracy": 62.3070987654321,
                      "balanced": 62.3070987654321,
                      "full_group_auc": 84.43153077846364,
                      "main_accuracy": 57.73533950617284,
                      "main_group_auc": 83.61799661351165,
                      "main_pair_auc": 88.76743255601279,
                      "pair_auc": 90.63455575560128
                    },
                    {
                      "accuracy": 62.885802469135804,
                      "balanced": 62.885802469135804,
                      "full_group_auc": 84.31820130315502,
                      "main_accuracy": 59.72222222222222,
                      "main_group_auc": 84.15289566186557,
                      "main_pair_auc": 89.08947045038866,
                      "pair_auc": 90.76646090534979
                    },
                    {
                      "accuracy": 62.05632716049383,
                      "balanced": 62.05632716049383,
                      "full_group_auc": 83.61906828703702,
                      "main_accuracy": 58.58410493827161,
                      "main_group_auc": 82.6672882373114,
                      "main_pair_auc": 88.4076181698674,
                      "pair_auc": 90.36360096593508
                    },
                    {
                      "accuracy": 61.94058641975309,
                      "balanced": 61.94058641975309,
                      "full_group_auc": 84.06542031035664,
                      "main_accuracy": 58.50694444444444,
                      "main_group_auc": 83.38236239711935,
                      "main_pair_auc": 88.32429555326934,
                      "pair_auc": 90.47487640032007
                    },
                    {
                      "accuracy": 62.65432098765432,
                      "balanced": 62.65432098765432,
                      "full_group_auc": 84.3101637517147,
                      "main_accuracy": 58.93132716049383,
                      "main_group_auc": 83.45322680898491,
                      "main_pair_auc": 88.50808756287151,
                      "pair_auc": 90.3722636602652
                    }
                  ],
                  "pred_change_pct": 21.064814814814813,
                  "recall_0": 60.27777777777778,
                  "recall_1": 62.70061728395062,
                  "recall_2": 62.824074074074076,
                  "recall_3": 63.67283950617284,
                  "uncontended": 0,
                  "unknown_fit_memory": 0,
                  "within": 2957
                },
                "M4": {
                  "abs_detail_slot1": 0.0,
                  "abs_detail_slot2": 0.0,
                  "abs_detail_slot3": 0.0,
                  "abs_detail_slot4": 0.0,
                  "abs_detail_slot5": 0.0,
                  "abs_detail_slot6": 0.0,
                  "abs_detail_slot7": 0.0,
                  "abs_detail_slot8": 0.0,
                  "accuracy": 59.467592592592595,
                  "balanced": 59.467592592592595,
                  "called_0": 24.39429012345679,
                  "called_1": 25.459104938271604,
                  "called_2": 26.608796296296298,
                  "called_3": 23.53780864197531,
                  "confusion": [
                    [
                      3925,
                      851,
                      1002,
                      702
                    ],
                    [
                      770,
                      3856,
                      1079,
                      775
                    ],
                    [
                      870,
                      959,
                      3830,
                      821
                    ],
                    [
                      758,
                      933,
                      986,
                      3803
                    ]
                  ],
                  "detail_margin_slot1": 0.0,
                  "detail_margin_slot2": 0.0,
                  "detail_margin_slot3": 0.0,
                  "detail_margin_slot4": 0.0,
                  "detail_margin_slot5": 0.0,
                  "detail_margin_slot6": 0.0,
                  "detail_margin_slot7": 0.0,
                  "detail_margin_slot8": 0.0,
                  "full_group_auc": 83.4714988425926,
                  "hands_out": 3558,
                  "main_accuracy": 59.467592592592595,
                  "main_group_auc": 83.4714988425926,
                  "main_pair_auc": 89.0868627114769,
                  "max_fit_mib": 1333,
                  "max_observed_fit_mib": 1333,
                  "median_fit_seconds": 354.32,
                  "nll": 1.1297124344455585,
                  "others_in": 3520,
                  "pair_auc": 89.0868627114769,
                  "per_seed": [
                    {
                      "accuracy": 59.12422839506173,
                      "balanced": 59.12422839506173,
                      "full_group_auc": 83.61330804183814,
                      "main_accuracy": 59.12422839506173,
                      "main_group_auc": 83.61330804183814,
                      "main_pair_auc": 89.24879258116141,
                      "pair_auc": 89.24879258116141
                    },
                    {
                      "accuracy": 60.06944444444444,
                      "balanced": 60.06944444444444,
                      "full_group_auc": 83.7164566186557,
                      "main_accuracy": 60.06944444444444,
                      "main_group_auc": 83.7164566186557,
                      "main_pair_auc": 89.12697902377687,
                      "pair_auc": 89.12697902377687
                    },
                    {
                      "accuracy": 59.1820987654321,
                      "balanced": 59.1820987654321,
                      "full_group_auc": 82.93842163923183,
                      "main_accuracy": 59.1820987654321,
                      "main_group_auc": 82.93842163923183,
                      "main_pair_auc": 89.08964906264288,
                      "pair_auc": 89.08964906264288
                    },
                    {
                      "accuracy": 59.60648148148148,
                      "balanced": 59.60648148148148,
                      "full_group_auc": 83.50493505658437,
                      "main_accuracy": 59.60648148148148,
                      "main_group_auc": 83.50493505658437,
                      "main_pair_auc": 89.00846979309556,
                      "pair_auc": 89.00846979309556
                    },
                    {
                      "accuracy": 59.35570987654321,
                      "balanced": 59.35570987654321,
                      "full_group_auc": 83.58437285665295,
                      "main_accuracy": 59.35570987654321,
                      "main_group_auc": 83.58437285665295,
                      "main_pair_auc": 88.96042309670783,
                      "pair_auc": 88.96042309670783
                    }
                  ],
                  "pred_change_pct": 0.0,
                  "recall_0": 60.57098765432099,
                  "recall_1": 59.50617283950617,
                  "recall_2": 59.10493827160494,
                  "recall_3": 58.68827160493827,
                  "uncontended": 0,
                  "unknown_fit_memory": 0,
                  "within": 3428
                },
                "S": {
                  "abs_detail_slot1": 0.2284717367425017,
                  "abs_detail_slot2": 0.22007305524591317,
                  "abs_detail_slot3": 0.20758926266152694,
                  "abs_detail_slot4": 0.22117983749491682,
                  "abs_detail_slot5": 1.1184694986173176,
                  "abs_detail_slot6": 0.5337325691964419,
                  "abs_detail_slot7": 0.36360422931491454,
                  "abs_detail_slot8": 0.29389024116843365,
                  "accuracy": 61.92515432098765,
                  "balanced": 61.92515432098765,
                  "called_0": 22.34182098765432,
                  "called_1": 25.906635802469136,
                  "called_2": 26.300154320987655,
                  "called_3": 25.45138888888889,
                  "confusion": [
                    [
                      3882,
                      781,
                      979,
                      838
                    ],
                    [
                      535,
                      4076,
                      990,
                      879
                    ],
                    [
                      735,
                      886,
                      4036,
                      823
                    ],
                    [
                      639,
                      972,
                      812,
                      4057
                    ]
                  ],
                  "detail_margin_slot1": -0.002756992626774938,
                  "detail_margin_slot2": -0.014335016272647364,
                  "detail_margin_slot3": -0.012397420194943594,
                  "detail_margin_slot4": -0.01241470126112005,
                  "detail_margin_slot5": 0.2771745329735708,
                  "detail_margin_slot6": 0.049277621040121004,
                  "detail_margin_slot7": 0.020703226912706776,
                  "detail_margin_slot8": -0.0040032799286270505,
                  "full_group_auc": 83.57470100308642,
                  "hands_out": 3686,
                  "main_accuracy": 55.33179012345679,
                  "main_group_auc": 81.2098658264746,
                  "main_pair_auc": 86.39556898719707,
                  "max_fit_mib": 1345,
                  "max_observed_fit_mib": 1345,
                  "median_fit_seconds": 406.366,
                  "nll": 1.1192132275062159,
                  "others_in": 3232,
                  "pair_auc": 90.46494555898494,
                  "per_seed": [
                    {
                      "accuracy": 62.3070987654321,
                      "balanced": 62.3070987654321,
                      "full_group_auc": 84.29743762860082,
                      "main_accuracy": 55.844907407407405,
                      "main_group_auc": 81.82254158093278,
                      "main_pair_auc": 86.84708290466392,
                      "pair_auc": 90.87184213534522
                    },
                    {
                      "accuracy": 62.61574074074074,
                      "balanced": 62.61574074074074,
                      "full_group_auc": 83.71431327160494,
                      "main_accuracy": 56.59722222222222,
                      "main_group_auc": 81.44491062242798,
                      "main_pair_auc": 86.42395047439415,
                      "pair_auc": 90.37851508916326
                    },
                    {
                      "accuracy": 61.61265432098765,
                      "balanced": 61.61265432098765,
                      "full_group_auc": 83.7380240483539,
                      "main_accuracy": 54.22453703703704,
                      "main_group_auc": 81.10545803326474,
                      "main_pair_auc": 86.17076760402377,
                      "pair_auc": 90.4326346021948
                    },
                    {
                      "accuracy": 61.70910493827161,
                      "balanced": 61.70910493827161,
                      "full_group_auc": 83.03768539951989,
                      "main_accuracy": 55.94135802469136,
                      "main_group_auc": 81.17310742455419,
                      "main_pair_auc": 86.37152777777777,
                      "pair_auc": 90.53801583219021
                    },
                    {
                      "accuracy": 61.38117283950617,
                      "balanced": 61.38117283950617,
                      "full_group_auc": 83.08604466735255,
                      "main_accuracy": 54.050925925925924,
                      "main_group_auc": 80.5033114711934,
                      "main_pair_auc": 86.16451617512575,
                      "pair_auc": 90.1037201360311
                    }
                  ],
                  "pred_change_pct": 30.79861111111111,
                  "recall_0": 59.907407407407405,
                  "recall_1": 62.901234567901234,
                  "recall_2": 62.28395061728395,
                  "recall_3": 62.608024691358025,
                  "uncontended": 0,
                  "unknown_fit_memory": 0,
                  "within": 2951
                }
              }
            },
            "BNCI2014002": {
              "arm_means_pct": {
                "A": 69.8125,
                "B0": 67.26785714285714,
                "M4": 69.35714285714286,
                "S": 70.08928571428571,
                "S0": 69.1875
              },
              "cell_accuracy_pct": {
                "A": [
                  [
                    49.375,
                    52.5,
                    52.5,
                    53.125,
                    50.625
                  ],
                  [
                    78.75,
                    78.125,
                    78.125,
                    78.125,
                    78.125
                  ],
                  [
                    81.875,
                    79.375,
                    75.625,
                    76.25,
                    76.25
                  ],
                  [
                    83.125,
                    90.0,
                    80.0,
                    81.875,
                    85.0
                  ],
                  [
                    61.25,
                    63.75,
                    65.625,
                    64.375,
                    65.0
                  ],
                  [
                    73.75,
                    74.375,
                    72.5,
                    73.125,
                    76.875
                  ],
                  [
                    90.625,
                    91.25,
                    90.625,
                    92.5,
                    88.75
                  ],
                  [
                    59.375,
                    58.75,
                    60.625,
                    55.625,
                    59.375
                  ],
                  [
                    95.625,
                    94.375,
                    94.375,
                    92.5,
                    95.0
                  ],
                  [
                    63.125,
                    69.375,
                    66.25,
                    64.375,
                    66.25
                  ],
                  [
                    73.125,
                    67.5,
                    68.125,
                    68.75,
                    71.25
                  ],
                  [
                    61.875,
                    59.375,
                    61.25,
                    58.75,
                    60.0
                  ],
                  [
                    58.75,
                    54.375,
                    57.5,
                    58.75,
                    56.875
                  ],
                  [
                    52.5,
                    50.625,
                    49.375,
                    48.125,
                    51.875
                  ]
                ],
                "B0": [
                  [
                    48.75,
                    51.875,
                    56.25,
                    48.125,
                    52.5
                  ],
                  [
                    83.75,
                    81.25,
                    81.25,
                    83.125,
                    79.375
                  ],
                  [
                    72.5,
                    76.875,
                    87.5,
                    77.5,
                    65.0
                  ],
                  [
                    78.75,
                    76.875,
                    68.125,
                    76.25,
                    75.0
                  ],
                  [
                    61.875,
                    74.375,
                    66.875,
                    69.375,
                    61.875
                  ],
                  [
                    76.875,
                    69.375,
                    72.5,
                    74.375,
                    74.375
                  ],
                  [
                    89.375,
                    90.625,
                    86.25,
                    87.5,
                    90.0
                  ],
                  [
                    58.125,
                    53.125,
                    54.375,
                    56.25,
                    55.0
                  ],
                  [
                    73.75,
                    81.25,
                    76.25,
                    74.375,
                    79.375
                  ],
                  [
                    61.875,
                    59.375,
                    66.25,
                    63.75,
                    64.375
                  ],
                  [
                    67.5,
                    73.75,
                    76.25,
                    70.625,
                    66.875
                  ],
                  [
                    65.0,
                    61.25,
                    57.5,
                    60.625,
                    55.0
                  ],
                  [
                    54.375,
                    58.125,
                    54.375,
                    53.75,
                    56.875
                  ],
                  [
                    47.5,
                    45.625,
                    47.5,
                    46.25,
                    46.25
                  ]
                ],
                "M4": [
                  [
                    50.0,
                    50.0,
                    49.375,
                    50.0,
                    50.0
                  ],
                  [
                    78.75,
                    72.5,
                    74.375,
                    74.375,
                    78.75
                  ],
                  [
                    77.5,
                    80.625,
                    65.625,
                    77.5,
                    83.125
                  ],
                  [
                    78.75,
                    86.875,
                    85.0,
                    86.875,
                    86.25
                  ],
                  [
                    61.25,
                    58.125,
                    66.875,
                    61.875,
                    66.875
                  ],
                  [
                    73.125,
                    73.75,
                    74.375,
                    74.375,
                    76.25
                  ],
                  [
                    95.625,
                    94.375,
                    93.75,
                    89.375,
                    95.0
                  ],
                  [
                    56.25,
                    56.25,
                    57.5,
                    55.625,
                    56.875
                  ],
                  [
                    95.625,
                    93.125,
                    94.375,
                    93.125,
                    93.75
                  ],
                  [
                    65.625,
                    72.5,
                    65.0,
                    63.125,
                    65.625
                  ],
                  [
                    69.375,
                    74.375,
                    76.25,
                    74.375,
                    74.375
                  ],
                  [
                    61.25,
                    56.875,
                    62.5,
                    53.75,
                    55.0
                  ],
                  [
                    53.125,
                    53.75,
                    53.75,
                    54.375,
                    53.75
                  ],
                  [
                    51.25,
                    51.25,
                    50.0,
                    50.0,
                    50.0
                  ]
                ],
                "S": [
                  [
                    50.0,
                    51.25,
                    52.5,
                    50.0,
                    50.625
                  ],
                  [
                    78.75,
                    78.125,
                    76.875,
                    74.375,
                    80.0
                  ],
                  [
                    78.75,
                    79.375,
                    80.625,
                    80.0,
                    83.125
                  ],
                  [
                    83.125,
                    83.125,
                    78.75,
                    85.0,
                    85.625
                  ],
                  [
                    63.125,
                    63.75,
                    58.75,
                    61.875,
                    60.0
                  ],
                  [
                    75.625,
                    76.875,
                    73.125,
                    75.625,
                    75.625
                  ],
                  [
                    90.625,
                    88.125,
                    91.875,
                    83.125,
                    91.875
                  ],
                  [
                    59.375,
                    60.625,
                    61.25,
                    58.75,
                    59.375
                  ],
                  [
                    95.0,
                    95.0,
                    95.0,
                    93.125,
                    95.625
                  ],
                  [
                    68.75,
                    73.75,
                    63.75,
                    66.875,
                    65.625
                  ],
                  [
                    70.625,
                    69.375,
                    76.875,
                    72.5,
                    72.5
                  ],
                  [
                    61.25,
                    62.5,
                    60.625,
                    63.75,
                    58.125
                  ],
                  [
                    53.75,
                    56.875,
                    53.125,
                    59.375,
                    56.875
                  ],
                  [
                    51.875,
                    49.375,
                    48.75,
                    51.25,
                    55.0
                  ]
                ],
                "S0": [
                  [
                    48.75,
                    50.0,
                    49.375,
                    49.375,
                    49.375
                  ],
                  [
                    81.875,
                    81.25,
                    83.125,
                    80.0,
                    82.5
                  ],
                  [
                    88.75,
                    80.625,
                    73.125,
                    87.5,
                    83.125
                  ],
                  [
                    86.25,
                    88.75,
                    80.625,
                    83.75,
                    90.625
                  ],
                  [
                    63.75,
                    65.0,
                    56.875,
                    63.75,
                    65.0
                  ],
                  [
                    77.5,
                    78.125,
                    75.0,
                    71.25,
                    76.875
                  ],
                  [
                    91.875,
                    93.125,
                    85.0,
                    78.75,
                    89.375
                  ],
                  [
                    54.375,
                    58.75,
                    58.125,
                    57.5,
                    57.5
                  ],
                  [
                    86.875,
                    86.875,
                    86.25,
                    90.0,
                    74.375
                  ],
                  [
                    61.25,
                    63.75,
                    60.625,
                    58.75,
                    61.25
                  ],
                  [
                    74.375,
                    75.0,
                    78.125,
                    75.0,
                    69.375
                  ],
                  [
                    65.0,
                    60.0,
                    60.625,
                    61.25,
                    58.75
                  ],
                  [
                    56.875,
                    53.75,
                    55.0,
                    55.0,
                    58.75
                  ],
                  [
                    45.0,
                    48.75,
                    51.25,
                    48.75,
                    46.25
                  ]
                ]
              },
              "contrasts": {
                "A-B0": {
                  "average_pp": 2.544642857142857,
                  "by_person": [
                    0.125,
                    -3.5,
                    2.0,
                    9.0,
                    -2.875,
                    0.625,
                    2.0,
                    3.375,
                    17.375,
                    2.75,
                    -1.25,
                    0.375,
                    1.75,
                    3.875
                  ],
                  "by_seed": [
                    3.080357142857143,
                    2.142857142857143,
                    1.5178571428571428,
                    1.7410714285714286,
                    4.241071428571429
                  ],
                  "leave_one_min": 1.4038461538461537,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 11,
                  "positive_seeds": 5,
                  "worst": -3.5
                },
                "A-M4": {
                  "auc_pp": -0.17544642857143344,
                  "average_pp": 0.45535714285714285,
                  "balanced_pp": 0.45535714285714285,
                  "by_person": [
                    1.75,
                    2.5,
                    1.0,
                    -0.75,
                    1.0,
                    -0.25,
                    -2.875,
                    2.25,
                    0.375,
                    -0.5,
                    -4.0,
                    2.375,
                    3.5,
                    0.0
                  ],
                  "by_seed": [
                    1.1160714285714286,
                    0.6696428571428571,
                    0.26785714285714285,
                    0.5357142857142857,
                    -0.3125
                  ],
                  "leave_one_min": 0.22115384615384615,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 8,
                  "positive_seeds": 4,
                  "right_to_wrong": 586,
                  "worst": -4.0,
                  "wrong_to_right": 637
                },
                "A-S": {
                  "auc_pp": -0.17767857142857224,
                  "average_pp": -0.2767857142857143,
                  "balanced_pp": -0.2767857142857143,
                  "by_person": [
                    0.75,
                    0.625,
                    -2.5,
                    0.875,
                    2.5,
                    -1.25,
                    1.625,
                    -1.125,
                    -0.375,
                    -1.875,
                    -2.625,
                    -1.0,
                    1.25,
                    -0.75
                  ],
                  "by_seed": [
                    0.17857142857142858,
                    -0.3125,
                    0.044642857142857144,
                    -0.6696428571428571,
                    -0.625
                  ],
                  "leave_one_min": -0.49038461538461536,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 6,
                  "positive_seeds": 2,
                  "right_to_wrong": 534,
                  "worst": -2.625,
                  "wrong_to_right": 503
                },
                "A-S0": {
                  "average_pp": 0.625,
                  "by_person": [
                    2.25,
                    -3.5,
                    -4.75,
                    -2.0,
                    1.125,
                    -1.625,
                    3.125,
                    1.5,
                    9.5,
                    4.75,
                    -4.625,
                    -0.875,
                    1.375,
                    2.5
                  ],
                  "by_seed": [
                    0.044642857142857144,
                    0.0,
                    1.3839285714285714,
                    0.4017857142857143,
                    1.2946428571428572
                  ],
                  "leave_one_min": -0.057692307692307696,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 8,
                  "positive_seeds": 4,
                  "worst": -4.75
                },
                "M4-B0": {
                  "average_pp": 2.0892857142857144,
                  "by_person": [
                    -1.625,
                    -6.0,
                    1.0,
                    9.75,
                    -3.875,
                    0.875,
                    4.875,
                    1.125,
                    17.0,
                    3.25,
                    2.75,
                    -2.0,
                    -1.75,
                    3.875
                  ],
                  "by_seed": [
                    1.9642857142857142,
                    1.4732142857142858,
                    1.25,
                    1.2053571428571428,
                    4.553571428571429
                  ],
                  "leave_one_min": 0.9423076923076923,
                  "lose10": 0,
                  "lose5": 1,
                  "positive_people": 9,
                  "positive_seeds": 5,
                  "worst": -6.0
                },
                "M4-S0": {
                  "average_pp": 0.16964285714285715,
                  "by_person": [
                    0.5,
                    -6.0,
                    -5.75,
                    -1.25,
                    0.125,
                    -1.375,
                    6.0,
                    -0.75,
                    9.125,
                    5.25,
                    -0.625,
                    -3.25,
                    -2.125,
                    2.5
                  ],
                  "by_seed": [
                    -1.0714285714285714,
                    -0.6696428571428571,
                    1.1160714285714286,
                    -0.13392857142857142,
                    1.6071428571428572
                  ],
                  "leave_one_min": -0.5192307692307693,
                  "lose10": 0,
                  "lose5": 2,
                  "positive_people": 6,
                  "positive_seeds": 2,
                  "worst": -6.0
                },
                "S-B0": {
                  "average_pp": 2.8214285714285716,
                  "by_person": [
                    -0.625,
                    -4.125,
                    4.5,
                    8.125,
                    -5.375,
                    1.875,
                    0.375,
                    4.5,
                    17.75,
                    4.625,
                    1.375,
                    1.375,
                    0.5,
                    4.625
                  ],
                  "by_seed": [
                    2.9017857142857144,
                    2.455357142857143,
                    1.4732142857142858,
                    2.4107142857142856,
                    4.866071428571429
                  ],
                  "leave_one_min": 1.6730769230769231,
                  "lose10": 0,
                  "lose5": 1,
                  "positive_people": 11,
                  "positive_seeds": 5,
                  "worst": -5.375
                },
                "S-M4": {
                  "auc_pp": 0.002232142857138797,
                  "average_pp": 0.7321428571428571,
                  "balanced_pp": 0.7321428571428571,
                  "by_person": [
                    1.0,
                    1.875,
                    3.5,
                    -1.625,
                    -1.5,
                    1.0,
                    -4.5,
                    3.375,
                    0.75,
                    1.375,
                    -1.375,
                    3.375,
                    2.25,
                    0.75
                  ],
                  "by_seed": [
                    0.9375,
                    0.9821428571428571,
                    0.22321428571428573,
                    1.2053571428571428,
                    0.3125
                  ],
                  "leave_one_min": 0.5192307692307693,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 10,
                  "positive_seeds": 5,
                  "right_to_wrong": 632,
                  "worst": -4.5,
                  "wrong_to_right": 714
                },
                "S-S0": {
                  "average_pp": 0.9017857142857143,
                  "by_person": [
                    1.5,
                    -4.125,
                    -2.25,
                    -2.875,
                    -1.375,
                    -0.375,
                    1.5,
                    2.625,
                    9.875,
                    6.625,
                    -2.0,
                    0.125,
                    0.125,
                    3.25
                  ],
                  "by_seed": [
                    -0.13392857142857142,
                    0.3125,
                    1.3392857142857142,
                    1.0714285714285714,
                    1.9196428571428572
                  ],
                  "leave_one_min": 0.21153846153846154,
                  "lose10": 0,
                  "lose5": 0,
                  "positive_people": 8,
                  "positive_seeds": 4,
                  "worst": -4.125
                }
              },
              "dataset": "BNCI2014002",
              "development_review": {
                "flags": [],
                "scope": "CURRENT_ONLY",
                "single_class": [],
                "status": "NO_EXACT_ALERT",
                "training_health": {
                  "A": {
                    "selected": {
                      "gradient_l2": 12.539443281718663,
                      "train_acc": 0.8132297390109888,
                      "train_loss": 1.660046825795383,
                      "val_acc": 0.7744505494505496,
                      "val_ce_original": 0.5277311304698185
                    },
                    "selected_epoch_median": 77.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 11.588524050712586,
                        "train_acc": 0.6715264423076924,
                        "train_loss": 2.38495421889719,
                        "val_acc": 0.6575240384615384,
                        "val_ce_original": 0.6243889901315679
                      },
                      "11-20": {
                        "gradient_l2": 12.15267749582018,
                        "train_acc": 0.7496419986263737,
                        "train_loss": 2.0390645194708648,
                        "val_acc": 0.7204876373626375,
                        "val_ce_original": 0.5729256658529748
                      },
                      "21-30": {
                        "gradient_l2": 12.322767163004196,
                        "train_acc": 0.7710989010989011,
                        "train_loss": 1.9145030064438726,
                        "val_acc": 0.7294471153846154,
                        "val_ce_original": 0.5600100156482385
                      },
                      "81-90": {
                        "gradient_l2": 12.894844433920724,
                        "train_acc": 0.8207898351648352,
                        "train_loss": 1.6154072420053431,
                        "val_acc": 0.7383653846153847,
                        "val_ce_original": 0.559244935579446
                      },
                      "91-100": {
                        "gradient_l2": 12.182561943190436,
                        "train_acc": 0.82359375,
                        "train_loss": 1.5962331357729305,
                        "val_acc": 0.7358207417582419,
                        "val_ce_original": 0.5667040027495549
                      }
                    }
                  },
                  "M4": {
                    "selected": {
                      "gradient_l2": 9.320932102203368,
                      "train_acc": 0.7932005494505494,
                      "train_loss": 1.7214904177319874,
                      "val_acc": 0.7701579670329669,
                      "val_ce_original": 0.5220230001271988
                    },
                    "selected_epoch_median": 63.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 10.432767337390356,
                        "train_acc": 0.6799244505494505,
                        "train_loss": 2.3671268646337165,
                        "val_acc": 0.6686401098901099,
                        "val_ce_original": 0.619158837415126
                      },
                      "11-20": {
                        "gradient_l2": 11.070329650470189,
                        "train_acc": 0.7477764423076922,
                        "train_loss": 2.036645015176836,
                        "val_acc": 0.7229292582417581,
                        "val_ce_original": 0.5670906794557766
                      },
                      "21-30": {
                        "gradient_l2": 10.884027267183576,
                        "train_acc": 0.7638796359890109,
                        "train_loss": 1.9241717217322243,
                        "val_acc": 0.7282932692307692,
                        "val_ce_original": 0.5566392766577858
                      },
                      "81-90": {
                        "gradient_l2": 11.705647809846058,
                        "train_acc": 0.8052661401098901,
                        "train_loss": 1.6505392084606398,
                        "val_acc": 0.7294299450549452,
                        "val_ce_original": 0.5625947548905197
                      },
                      "91-100": {
                        "gradient_l2": 11.55890013899122,
                        "train_acc": 0.8082666552197801,
                        "train_loss": 1.6317154999683192,
                        "val_acc": 0.7280185439560439,
                        "val_ce_original": 0.56884047739968
                      }
                    }
                  },
                  "S": {
                    "selected": {
                      "gradient_l2": 14.101512568337577,
                      "train_acc": 0.8140539148351648,
                      "train_loss": 1.594245385534161,
                      "val_acc": 0.7713598901098901,
                      "val_ce_original": 0.5274066572894855
                    },
                    "selected_epoch_median": 82.0,
                    "spikes": {},
                    "time_course": {
                      "1-10": {
                        "gradient_l2": 14.374544267654416,
                        "train_acc": 0.6628425480769232,
                        "train_loss": 2.4146383526233524,
                        "val_acc": 0.6516861263736263,
                        "val_ce_original": 0.6301169764873934
                      },
                      "11-20": {
                        "gradient_l2": 14.793079784938268,
                        "train_acc": 0.7432967032967033,
                        "train_loss": 2.047607906748961,
                        "val_acc": 0.7163358516483518,
                        "val_ce_original": 0.57412462840579
                      },
                      "21-30": {
                        "gradient_l2": 15.217675521033152,
                        "train_acc": 0.7673729395604395,
                        "train_loss": 1.8994954620023354,
                        "val_acc": 0.7283070054945054,
                        "val_ce_original": 0.5585129785963469
                      },
                      "81-90": {
                        "gradient_l2": 15.827631115232192,
                        "train_acc": 0.8206318681318683,
                        "train_loss": 1.5591854404748142,
                        "val_acc": 0.7405837912087913,
                        "val_ce_original": 0.5541834693995058
                      },
                      "91-100": {
                        "gradient_l2": 15.272044094630653,
                        "train_acc": 0.8248403159340658,
                        "train_loss": 1.5286014526591196,
                        "val_acc": 0.7415968406593406,
                        "val_ce_original": 0.5569022258173445
                      }
                    }
                  }
                }
              },
              "profiles": {
                "A": {
                  "abs_detail_slot1": 0.5551020022216755,
                  "abs_detail_slot2": 0.21379827339235002,
                  "abs_detail_slot3": 0.28680671871498564,
                  "abs_detail_slot4": 0.2091069801496978,
                  "abs_detail_slot5": 0.2831243096489266,
                  "abs_detail_slot6": 0.23660238868582714,
                  "abs_detail_slot7": 0.25792318094382033,
                  "abs_detail_slot8": 0.1877671675941556,
                  "accuracy": 69.8125,
                  "balanced": 69.8125,
                  "called_0": 51.723214285714285,
                  "called_1": 48.276785714285715,
                  "confusion": [
                    [
                      4006,
                      1594
                    ],
                    [
                      1787,
                      3813
                    ]
                  ],
                  "detail_margin_slot1": 0.14057928609647194,
                  "detail_margin_slot2": -0.00436185085055601,
                  "detail_margin_slot3": -0.06112925789631475,
                  "detail_margin_slot4": 0.0245665066752457,
                  "detail_margin_slot5": -0.007977677604136918,
                  "detail_margin_slot6": 0.04357923598552016,
                  "detail_margin_slot7": 0.011687219966642511,
                  "detail_margin_slot8": 0.008599031233480001,
                  "main_accuracy": 70.19642857142857,
                  "main_pair_auc": 77.38683035714286,
                  "max_fit_mib": null,
                  "max_observed_fit_mib": 1349,
                  "median_fit_seconds": 210.76,
                  "nll": 3.2947570190852034,
                  "pair_auc": 76.76495535714285,
                  "per_seed": [
                    {
                      "accuracy": 70.22321428571429,
                      "balanced": 70.22321428571429,
                      "main_accuracy": 70.80357142857143,
                      "main_pair_auc": 77.81473214285714,
                      "pair_auc": 77.1875
                    },
                    {
                      "accuracy": 70.26785714285714,
                      "balanced": 70.26785714285714,
                      "main_accuracy": 70.66964285714286,
                      "main_pair_auc": 76.9453125,
                      "pair_auc": 76.72767857142857
                    },
                    {
                      "accuracy": 69.46428571428571,
                      "balanced": 69.46428571428571,
                      "main_accuracy": 69.73214285714286,
                      "main_pair_auc": 77.41517857142857,
                      "pair_auc": 76.73995535714286
                    },
                    {
                      "accuracy": 69.01785714285714,
                      "balanced": 69.01785714285714,
                      "main_accuracy": 69.46428571428571,
                      "main_pair_auc": 76.97098214285714,
                      "pair_auc": 76.4765625
                    },
                    {
                      "accuracy": 70.08928571428571,
                      "balanced": 70.08928571428571,
                      "main_accuracy": 70.3125,
                      "main_pair_auc": 77.78794642857143,
                      "pair_auc": 76.69308035714286
                    }
                  ],
                  "pred_change_pct": 8.348214285714286,
                  "recall_0": 71.53571428571429,
                  "recall_1": 68.08928571428571,
                  "uncontended": 0,
                  "unknown_fit_memory": 2
                },
                "M4": {
                  "abs_detail_slot1": 0.0,
                  "abs_detail_slot2": 0.0,
                  "abs_detail_slot3": 0.0,
                  "abs_detail_slot4": 0.0,
                  "abs_detail_slot5": 0.0,
                  "abs_detail_slot6": 0.0,
                  "abs_detail_slot7": 0.0,
                  "abs_detail_slot8": 0.0,
                  "accuracy": 69.35714285714286,
                  "balanced": 69.35714285714286,
                  "called_0": 51.125,
                  "called_1": 48.875,
                  "confusion": [
                    [
                      3947,
                      1653
                    ],
                    [
                      1779,
                      3821
                    ]
                  ],
                  "detail_margin_slot1": 0.0,
                  "detail_margin_slot2": 0.0,
                  "detail_margin_slot3": 0.0,
                  "detail_margin_slot4": 0.0,
                  "detail_margin_slot5": 0.0,
                  "detail_margin_slot6": 0.0,
                  "detail_margin_slot7": 0.0,
                  "detail_margin_slot8": 0.0,
                  "main_accuracy": 69.35714285714286,
                  "main_pair_auc": 76.94040178571429,
                  "max_fit_mib": null,
                  "max_observed_fit_mib": 1333,
                  "median_fit_seconds": 191.296,
                  "nll": 2.859300913559334,
                  "pair_auc": 76.94040178571429,
                  "per_seed": [
                    {
                      "accuracy": 69.10714285714286,
                      "balanced": 69.10714285714286,
                      "main_accuracy": 69.10714285714286,
                      "main_pair_auc": 76.90736607142857,
                      "pair_auc": 76.90736607142857
                    },
                    {
                      "accuracy": 69.59821428571429,
                      "balanced": 69.59821428571429,
                      "main_accuracy": 69.59821428571429,
                      "main_pair_auc": 77.46316964285714,
                      "pair_auc": 77.46316964285714
                    },
                    {
                      "accuracy": 69.19642857142857,
                      "balanced": 69.19642857142857,
                      "main_accuracy": 69.19642857142857,
                      "main_pair_auc": 77.20870535714286,
                      "pair_auc": 77.20870535714286
                    },
                    {
                      "accuracy": 68.48214285714286,
                      "balanced": 68.48214285714286,
                      "main_accuracy": 68.48214285714286,
                      "main_pair_auc": 76.60825892857143,
                      "pair_auc": 76.60825892857143
                    },
                    {
                      "accuracy": 70.40178571428571,
                      "balanced": 70.40178571428571,
                      "main_accuracy": 70.40178571428571,
                      "main_pair_auc": 76.51450892857143,
                      "pair_auc": 76.51450892857143
                    }
                  ],
                  "pred_change_pct": 0.0,
                  "recall_0": 70.48214285714286,
                  "recall_1": 68.23214285714286,
                  "uncontended": 0,
                  "unknown_fit_memory": 1
                },
                "S": {
                  "abs_detail_slot1": 0.6753226538266172,
                  "abs_detail_slot2": 0.2700207913938758,
                  "abs_detail_slot3": 0.4706711948879421,
                  "abs_detail_slot4": 0.28319788486722536,
                  "abs_detail_slot5": 0.31236752381210786,
                  "abs_detail_slot6": 0.3338747477943339,
                  "abs_detail_slot7": 0.3054565973822494,
                  "abs_detail_slot8": 0.23293277962701545,
                  "accuracy": 70.08928571428571,
                  "balanced": 70.08928571428571,
                  "called_0": 50.767857142857146,
                  "called_1": 49.232142857142854,
                  "confusion": [
                    [
                      3968,
                      1632
                    ],
                    [
                      1718,
                      3882
                    ]
                  ],
                  "detail_margin_slot1": 0.13330899043282957,
                  "detail_margin_slot2": 0.019020357384162037,
                  "detail_margin_slot3": -0.2125636328284609,
                  "detail_margin_slot4": 0.020115218123940588,
                  "detail_margin_slot5": 0.028755513802280662,
                  "detail_margin_slot6": 0.02920029398359406,
                  "detail_margin_slot7": -0.015121700679767905,
                  "detail_margin_slot8": 0.004853965359193234,
                  "main_accuracy": 70.79464285714286,
                  "main_pair_auc": 77.66763392857143,
                  "max_fit_mib": null,
                  "max_observed_fit_mib": 1349,
                  "median_fit_seconds": 209.64249999999998,
                  "nll": 3.3614314426277714,
                  "pair_auc": 76.94263392857142,
                  "per_seed": [
                    {
                      "accuracy": 70.04464285714286,
                      "balanced": 70.04464285714286,
                      "main_accuracy": 71.07142857142857,
                      "main_pair_auc": 78.1328125,
                      "pair_auc": 77.28236607142857
                    },
                    {
                      "accuracy": 70.58035714285714,
                      "balanced": 70.58035714285714,
                  
```
