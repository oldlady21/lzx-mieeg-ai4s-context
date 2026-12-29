# State 阅读分段 50

完整脱敏文件：`ai4s/programs/mvcnet/research/STATE.yaml`（[原文件](../STATE.yaml)）。

完整公开文件 SHA-256：`093ed5a398310d9e5becd942186041c51e388fb87d426b0459019f9b9c783d1f`。UTF-8 字节范围：[24500000, 25000000) / 32954666。

这是连续文本片段，可能从 JSON 字段中间开始；按分段顺序拼接代码块可恢复完整脱敏正文。不是单独有效的 State，也不授予执行权限。

```yaml
"val_ce_original": 0.6282751939694087,
                        "val_ce_sample_weighted": 0.6079105835536431
                      }
                    },
                    "selected": {
                      "gradient_l2": 25.689599990844727,
                      "learning_rate": 0.001,
                      "train_acc": 0.7956521739130434,
                      "train_loss": 2.372437805965029,
                      "val_acc": 0.7855603448275862,
                      "val_ce_original": 0.6137392401695252,
                      "val_ce_sample_weighted": 0.5941666282456497
                    },
                    "selected_epoch": 87,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-G-BNCI2014001-seed14-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 23.641129302978516,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5657608695652173,
                        "train_loss": 4.190199458188024,
                        "val_acc": 0.5995689655172414,
                        "val_ce_original": 1.002143237988154,
                        "val_ce_sample_weighted": 0.9988395362064756
                      },
                      "11-20": {
                        "gradient_l2": 23.786071014404296,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.688913043478261,
                        "train_loss": 3.2757904710440804,
                        "val_acc": 0.7100215517241378,
                        "val_ce_original": 0.7850098429123562,
                        "val_ce_sample_weighted": 0.77378453386241
                      },
                      "21-30": {
                        "gradient_l2": 25.248324394226074,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7230706521739131,
                        "train_loss": 2.947487487464116,
                        "val_acc": 0.742780172413793,
                        "val_ce_original": 0.7117786035935084,
                        "val_ce_sample_weighted": 0.6979868253757214
                      },
                      "81-90": {
                        "gradient_l2": 23.49888668060303,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.791820652173913,
                        "train_loss": 2.328801384876514,
                        "val_acc": 0.7794181034482758,
                        "val_ce_original": 0.61972946703434,
                        "val_ce_sample_weighted": 0.6040062160327517
                      },
                      "91-100": {
                        "gradient_l2": 22.62833023071289,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7973641304347827,
                        "train_loss": 2.266592055353625,
                        "val_acc": 0.7928879310344829,
                        "val_ce_original": 0.5972495511174202,
                        "val_ce_sample_weighted": 0.5820706506227624
                      }
                    },
                    "selected": {
                      "gradient_l2": 21.774066925048828,
                      "learning_rate": 0.001,
                      "train_acc": 0.7967391304347826,
                      "train_loss": 2.2409311944040757,
                      "val_acc": 0.8049568965517241,
                      "val_ce_original": 0.5943871061007182,
                      "val_ce_sample_weighted": 0.5772829754599209
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-G-BNCI2014001-seed14-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 27.613874435424805,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5532336956521738,
                        "train_loss": 4.287826318165352,
                        "val_acc": 0.5940732758620688,
                        "val_ce_original": 1.0028491107622783,
                        "val_ce_sample_weighted": 1.003674700547909
                      },
                      "11-20": {
                        "gradient_l2": 25.129347038269042,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6742934782608696,
                        "train_loss": 3.4185273441775097,
                        "val_acc": 0.6976293103448277,
                        "val_ce_original": 0.7969804638624192,
                        "val_ce_sample_weighted": 0.7883853879468194
                      },
                      "21-30": {
                        "gradient_l2": 23.82611083984375,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7061956521739131,
                        "train_loss": 3.1171164956586113,
                        "val_acc": 0.7201508620689655,
                        "val_ce_original": 0.7285655270020167,
                        "val_ce_sample_weighted": 0.717395902707659
                      },
                      "81-90": {
                        "gradient_l2": 24.381619453430176,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7705978260869565,
                        "train_loss": 2.523270144955865,
                        "val_acc": 0.7545258620689654,
                        "val_ce_original": 0.6422908071676889,
                        "val_ce_sample_weighted": 0.6255214966576675
                      },
                      "91-100": {
                        "gradient_l2": 21.01564493179321,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7755434782608697,
                        "train_loss": 2.468256292055393,
                        "val_acc": 0.7587284482758622,
                        "val_ce_original": 0.6344974525769552,
                        "val_ce_sample_weighted": 0.6184059167730397
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.15215492248535,
                      "learning_rate": 0.001,
                      "train_acc": 0.7801630434782608,
                      "train_loss": 2.4864626794025817,
                      "val_acc": 0.7693965517241379,
                      "val_ce_original": 0.6168461183706919,
                      "val_ce_sample_weighted": 0.6013762724810633
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-G-BNCI2014001-seed14-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 25.302280616760253,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5595108695652173,
                        "train_loss": 4.251231862758768,
                        "val_acc": 0.5929956896551726,
                        "val_ce_original": 1.012633675734202,
                        "val_ce_sample_weighted": 1.0089940893238987
                      },
                      "11-20": {
                        "gradient_l2": 26.144322776794432,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6701358695652174,
                        "train_loss": 3.4508956884515696,
                        "val_acc": 0.679633620689655,
                        "val_ce_original": 0.8362646647294362,
                        "val_ce_sample_weighted": 0.8220196374531449
                      },
                      "21-30": {
                        "gradient_l2": 24.224391174316406,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7057608695652174,
                        "train_loss": 3.1514496811505017,
                        "val_acc": 0.70625,
                        "val_ce_original": 0.7700063647826513,
                        "val_ce_sample_weighted": 0.7531772619691388
                      },
                      "81-90": {
                        "gradient_l2": 24.584467124938964,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7679891304347825,
                        "train_loss": 2.577171530600252,
                        "val_acc": 0.7446120689655172,
                        "val_ce_original": 0.6784256474177043,
                        "val_ce_sample_weighted": 0.6580909963311821
                      },
                      "91-100": {
                        "gradient_l2": 21.99823703765869,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7698913043478262,
                        "train_loss": 2.5323675784571416,
                        "val_acc": 0.7470905172413793,
                        "val_ce_original": 0.6757007171710333,
                        "val_ce_sample_weighted": 0.6577638463727358
                      }
                    },
                    "selected": {
                      "gradient_l2": 23.821006774902344,
                      "learning_rate": 0.001,
                      "train_acc": 0.7728260869565218,
                      "train_loss": 2.5010069567581703,
                      "val_acc": 0.7629310344827587,
                      "val_ce_original": 0.6491535484790802,
                      "val_ce_sample_weighted": 0.6316507006513661
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-G-BNCI2014001-seed14-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 28.392809295654295,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5633695652173912,
                        "train_loss": 4.217978158490411,
                        "val_acc": 0.6171336206896553,
                        "val_ce_original": 0.9769223996003469,
                        "val_ce_sample_weighted": 0.974318078674119
                      },
                      "11-20": {
                        "gradient_l2": 25.13209648132324,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6760869565217391,
                        "train_loss": 3.380493372062157,
                        "val_acc": 0.7080818965517242,
                        "val_ce_original": 0.765696214636167,
                        "val_ce_sample_weighted": 0.7634389157952933
                      },
                      "21-30": {
                        "gradient_l2": 23.9478458404541,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7054891304347827,
                        "train_loss": 3.08761105126348,
                        "val_acc": 0.7292025862068966,
                        "val_ce_original": 0.6964666905005773,
                        "val_ce_sample_weighted": 0.6963662237956605
                      },
                      "81-90": {
                        "gradient_l2": 22.75023422241211,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.773913043478261,
                        "train_loss": 2.4993327334009368,
                        "val_acc": 0.7674568965517241,
                        "val_ce_original": 0.6071947894493739,
                        "val_ce_sample_weighted": 0.6056579076010605
                      },
                      "91-100": {
                        "gradient_l2": 23.741712856292725,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7770652173913044,
                        "train_loss": 2.4567852733464077,
                        "val_acc": 0.7632543103448277,
                        "val_ce_original": 0.6099979454278947,
                        "val_ce_sample_weighted": 0.6115091710255063
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.624104499816895,
                      "learning_rate": 0.001,
                      "train_acc": 0.7720108695652174,
                      "train_loss": 2.4930968284606934,
                      "val_acc": 0.7790948275862069,
                      "val_ce_original": 0.5814803461233775,
                      "val_ce_sample_weighted": 0.5884370639406401
                    },
                    "selected_epoch": 93,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-G-BNCI2014001-seed15-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 25.09106683731079,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5779347826086957,
                        "train_loss": 4.144997892297548,
                        "val_acc": 0.5933189655172415,
                        "val_ce_original": 1.0062524958451589,
                        "val_ce_sample_weighted": 1.0152218000642184
                      },
                      "11-20": {
                        "gradient_l2": 25.49306011199951,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.688233695652174,
                        "train_loss": 3.2761345197414533,
                        "val_acc": 0.6772629310344827,
                        "val_ce_original": 0.8478067781527837,
                        "val_ce_sample_weighted": 0.8583904152286463
                      },
                      "21-30": {
                        "gradient_l2": 25.92398624420166,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7191847826086957,
                        "train_loss": 3.008819621595843,
                        "val_acc": 0.6969827586206897,
                        "val_ce_original": 0.789210143884023,
                        "val_ce_sample_weighted": 0.8019119601825186
                      },
                      "81-90": {
                        "gradient_l2": 21.561074447631835,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7789673913043479,
                        "train_loss": 2.440869451596819,
                        "val_acc": 0.7360991379310344,
                        "val_ce_original": 0.6967959836125375,
                        "val_ce_sample_weighted": 0.7143981081144564
                      },
                      "91-100": {
                        "gradient_l2": 21.73134069442749,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7850815217391306,
                        "train_loss": 2.3960342618925816,
                        "val_acc": 0.7384698275862068,
                        "val_ce_original": 0.6969915401438872,
                        "val_ce_sample_weighted": 0.7154108375053981
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.182069778442383,
                      "learning_rate": 0.001,
                      "train_acc": 0.7809782608695652,
                      "train_loss": 2.4173393126191765,
                      "val_acc": 0.7510775862068966,
                      "val_ce_original": 0.6986173152923584,
                      "val_ce_sample_weighted": 0.7161882201145435
                    },
                    "selected_epoch": 87,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-G-BNCI2014001-seed15-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 26.576061630249022,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5826630434782609,
                        "train_loss": 4.107140818135491,
                        "val_acc": 0.6171336206896552,
                        "val_ce_original": 0.9803276473283768,
                        "val_ce_sample_weighted": 0.987891013560624
                      },
                      "11-20": {
                        "gradient_l2": 26.290151405334473,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7082065217391305,
                        "train_loss": 3.1349182786612673,
                        "val_acc": 0.7104525862068967,
                        "val_ce_original": 0.7856829233964284,
                        "val_ce_sample_weighted": 0.7960276821563984
                      },
                      "21-30": {
                        "gradient_l2": 26.172475242614745,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7394021739130434,
                        "train_loss": 2.8342593378034135,
                        "val_acc": 0.7381465517241379,
                        "val_ce_original": 0.7075696243842443,
                        "val_ce_sample_weighted": 0.7202575352685205
                      },
                      "81-90": {
                        "gradient_l2": 23.03704776763916,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7993750000000001,
                        "train_loss": 2.266896608574637,
                        "val_acc": 0.762823275862069,
                        "val_ce_original": 0.6428867326180141,
                        "val_ce_sample_weighted": 0.6557249801939933
                      },
                      "91-100": {
                        "gradient_l2": 22.543635749816893,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8054347826086957,
                        "train_loss": 2.2094494519562557,
                        "val_acc": 0.7648706896551725,
                        "val_ce_original": 0.6413868198792139,
                        "val_ce_sample_weighted": 0.6553908770454341
                      }
                    },
                    "selected": {
                      "gradient_l2": 24.533523559570312,
                      "learning_rate": 0.001,
                      "train_acc": 0.7972826086956522,
                      "train_loss": 2.3886179019664895,
                      "val_acc": 0.7780172413793104,
                      "val_ce_original": 0.6299095372358958,
                      "val_ce_sample_weighted": 0.644878082234284
                    },
                    "selected_epoch": 56,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-G-BNCI2014001-seed15-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 24.1949405670166,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5602173913043478,
                        "train_loss": 4.230281445075726,
                        "val_acc": 0.5873922413793105,
                        "val_ce_original": 1.0252569647630057,
                        "val_ce_sample_weighted": 1.03235776301088
                      },
                      "11-20": {
                        "gradient_l2": 29.59922218322754,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6782880434782609,
                        "train_loss": 3.3754929608312145,
                        "val_acc": 0.6716594827586206,
                        "val_ce_original": 0.8613845884799959,
                        "val_ce_sample_weighted": 0.8728238383243824
                      },
                      "21-30": {
                        "gradient_l2": 26.553098297119142,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7058967391304348,
                        "train_loss": 3.104948404739643,
                        "val_acc": 0.6870689655172414,
                        "val_ce_original": 0.7974615412950516,
                        "val_ce_sample_weighted": 0.811786959294615
                      },
                      "81-90": {
                        "gradient_l2": 22.954700660705566,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7714402173913044,
                        "train_loss": 2.5316850559464816,
                        "val_acc": 0.728448275862069,
                        "val_ce_original": 0.715815199414889,
                        "val_ce_sample_weighted": 0.7332834585987288
                      },
                      "91-100": {
                        "gradient_l2": 23.378150939941406,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7738858695652174,
                        "train_loss": 2.4860290202601205,
                        "val_acc": 0.7297413793103449,
                        "val_ce_original": 0.7110426042973994,
                        "val_ce_sample_weighted": 0.7296257116928183
                      }
                    },
                    "selected": {
                      "gradient_l2": 22.785863876342773,
                      "learning_rate": 0.001,
                      "train_acc": 0.772554347826087,
                      "train_loss": 2.4707240154003274,
                      "val_acc": 0.7413793103448276,
                      "val_ce_original": 0.6942896525065104,
                      "val_ce_sample_weighted": 0.7134982994918165
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-G-BNCI2014001-seed15-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 25.883530044555663,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5877989130434782,
                        "train_loss": 4.052875173914021,
                        "val_acc": 0.6080818965517241,
                        "val_ce_original": 0.9808052460352583,
                        "val_ce_sample_weighted": 0.9889227741751176
                      },
                      "11-20": {
                        "gradient_l2": 28.914684295654297,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7032880434782609,
                        "train_loss": 3.16806947486154,
                        "val_acc": 0.693426724137931,
                        "val_ce_original": 0.79731360634168,
                        "val_ce_sample_weighted": 0.810324910180322
                      },
                      "21-30": {
                        "gradient_l2": 29.293075180053712,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7302173913043478,
                        "train_loss": 2.905586556730599,
                        "val_acc": 0.7114224137931034,
                        "val_ce_original": 0.7377120706439019,
                        "val_ce_sample_weighted": 0.7528868485627503
                      },
                      "81-90": {
                        "gradient_l2": 24.667207336425783,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.789483695652174,
                        "train_loss": 2.3640811609810797,
                        "val_acc": 0.7548491379310345,
                        "val_ce_original": 0.6586419647932054,
                        "val_ce_sample_weighted": 0.6750793712920155
                      },
                      "91-100": {
                        "gradient_l2": 23.861378288269044,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.791195652173913,
                        "train_loss": 2.3255627364947875,
                        "val_acc": 0.7505387931034483,
                        "val_ce_original": 0.666504853864511,
                        "val_ce_sample_weighted": 0.6836898301695955
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.405132293701172,
                      "learning_rate": 0.001,
                      "train_acc": 0.7845108695652174,
                      "train_loss": 2.371016430443731,
                      "val_acc": 0.7683189655172413,
                      "val_ce_original": 0.6484284202257792,
                      "val_ce_sample_weighted": 0.6642558718549794
                    },
                    "selected_epoch": 86,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-G-BNCI2014001-seed15-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 25.473179054260253,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5735054347826087,
                        "train_loss": 4.12898376522393,
                        "val_acc": 0.5869612068965517,
                        "val_ce_original": 1.017019781668981,
                        "val_ce_sample_weighted": 1.0242715403951448
                      },
                      "11-20": {
                        "gradient_l2": 29.15328006744385,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6991304347826087,
                        "train_loss": 3.183328180477537,
                        "val_acc": 0.6801724137931036,
                        "val_ce_original": 0.8364504039287567,
                        "val_ce_sample_weighted": 0.8462728372935592
                      },
                      "21-30": {
                        "gradient_l2": 27.774952125549316,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7339673913043477,
                        "train_loss": 2.883029369033616,
                        "val_acc": 0.706896551724138,
                        "val_ce_original": 0.7713107081254323,
                        "val_ce_sample_weighted": 0.7836972089677021
                      },
                      "81-90": {
                        "gradient_l2": 23.812145805358888,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7952173913043479,
                        "train_loss": 2.2900480430701684,
                        "val_acc": 0.7441810344827585,
                        "val_ce_original": 0.6884833348790804,
                        "val_ce_sample_weighted": 0.7051494961668705
                      },
                      "91-100": {
                        "gradient_l2": 24.79813709259033,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7985597826086956,
                        "train_loss": 2.2222712076943494,
                        "val_acc": 0.7462284482758621,
                        "val_ce_original": 0.6924926906824111,
                        "val_ce_sample_weighted": 0.7092548985933436
                      }
                    },
                    "selected": {
                      "gradient_l2": 21.719425201416016,
                      "learning_rate": 0.001,
                      "train_acc": 0.8002717391304348,
                      "train_loss": 2.2055440524528764,
                      "val_acc": 0.7629310344827587,
                      "val_ce_original": 0.6767662654320399,
                      "val_ce_sample_weighted": 0.6953124840711725
                    },
                    "selected_epoch": 100,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-G-BNCI2014001-seed15-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 24.788772773742675,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.579429347826087,
                        "train_loss": 4.1151041565270265,
                        "val_acc": 0.6048491379310345,
                        "val_ce_original": 0.9646915300687153,
                        "val_ce_sample_weighted": 0.9705091776518987
                      },
                      "11-20": {
                        "gradient_l2": 27.227533721923827,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6995380434782609,
                        "train_loss": 3.1827556589554096,
                        "val_acc": 0.7008620689655173,
                        "val_ce_original": 0.7648493305842082,
                        "val_ce_sample_weighted": 0.7722984496889442
                      },
                      "21-30": {
                        "gradient_l2": 25.656986808776857,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7348641304347826,
                        "train_loss": 2.878645785923662,
                        "val_acc": 0.7227370689655171,
                        "val_ce_original": 0.6964294290542602,
                        "val_ce_sample_weighted": 0.7072437353175263
                      },
                      "81-90": {
                        "gradient_l2": 25.252551078796387,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7947010869565216,
                        "train_loss": 2.27991368873366,
                        "val_acc": 0.7678879310344826,
                        "val_ce_original": 0.5907045130928357,
                        "val_ce_sample_weighted": 0.6026215586682846
                      },
                      "91-100": {
                        "gradient_l2": 22.442461013793945,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.8007336956521739,
                        "train_loss": 2.219528486605349,
                        "val_acc": 0.7632543103448276,
                        "val_ce_original": 0.58812073747317,
                        "val_ce_sample_weighted": 0.6002622457413838
                      }
                    },
                    "selected": {
                      "gradient_l2": 27.853742599487305,
                      "learning_rate": 0.001,
                      "train_acc": 0.7983695652173913,
                      "train_loss": 2.2408987242600014,
                      "val_acc": 0.7877155172413793,
                      "val_ce_original": 0.5787421286106109,
                      "val_ce_sample_weighted": 0.5904646978296083
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-G-BNCI2014001-seed15-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 24.593715858459472,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5607880434782608,
                        "train_loss": 4.231048109613615,
                        "val_acc": 0.5908405172413793,
                        "val_ce_original": 1.0145758934815725,
                        "val_ce_sample_weighted": 1.023682770852385
                      },
                      "11-20": {
                        "gradient_l2": 25.031591987609865,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6846467391304348,
                        "train_loss": 3.317101441169607,
                        "val_acc": 0.6788793103448276,
                        "val_ce_original": 0.8423050600290297,
                        "val_ce_sample_weighted": 0.8529827764322017
                      },
                      "21-30": {
                        "gradient_l2": 25.157691764831544,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7141847826086958,
                        "train_loss": 3.041075581928779,
                        "val_acc": 0.7060344827586207,
                        "val_ce_original": 0.7755015780528386,
                        "val_ce_sample_weighted": 0.7875434091378903
                      },
                      "81-90": {
                        "gradient_l2": 23.20873432159424,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7703532608695651,
                        "train_loss": 2.4899719314328554,
                        "val_acc": 0.7370689655172413,
                        "val_ce_original": 0.6984181366364159,
                        "val_ce_sample_weighted": 0.7121324105509396
                      },
                      "91-100": {
                        "gradient_l2": 22.51878967285156,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7755978260869565,
                        "train_loss": 2.4636258729572953,
                        "val_acc": 0.744073275862069,
                        "val_ce_original": 0.6969210753838222,
                        "val_ce_sample_weighted": 0.7111727723787571
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.863204956054688,
                      "learning_rate": 0.001,
                      "train_acc": 0.7809782608695652,
                      "train_loss": 2.4756476324180077,
                      "val_acc": 0.7575431034482759,
                      "val_ce_original": 0.6881539324919382,
                      "val_ce_sample_weighted": 0.7027925263191092
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-G-BNCI2014001-seed15-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 27.603936004638673,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5649184782608695,
                        "train_loss": 4.218227282885847,
                        "val_acc": 0.5914870689655172,
                        "val_ce_original": 1.0114529180526735,
                        "val_ce_sample_weighted": 1.0203473526855995
                      },
                      "11-20": {
                        "gradient_l2": 26.276976013183592,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6833967391304347,
                        "train_loss": 3.349233191999896,
                        "val_acc": 0.674030172413793,
                        "val_ce_original": 0.8559656314055124,
                        "val_ce_sample_weighted": 0.8650524159957623
                      },
                      "21-30": {
                        "gradient_l2": 24.5664644241333,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7149184782608695,
                        "train_loss": 3.0674412468384054,
                        "val_acc": 0.6970905172413794,
                        "val_ce_original": 0.7909681761264802,
                        "val_ce_sample_weighted": 0.802726879613153
                      },
                      "81-90": {
                        "gradient_l2": 23.21142864227295,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7746467391304348,
                        "train_loss": 2.4872827225718006,
                        "val_acc": 0.7227370689655173,
                        "val_ce_original": 0.7154207342863084,
                        "val_ce_sample_weighted": 0.7285483732305724
                      },
                      "91-100": {
                        "gradient_l2": 24.76584949493408,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7768750000000001,
                        "train_loss": 2.465949720966405,
                        "val_acc": 0.7301724137931035,
                        "val_ce_original": 0.7183747639258703,
                        "val_ce_sample_weighted": 0.7314650229338943
                      }
                    },
                    "selected": {
                      "gradient_l2": 22.527402877807617,
                      "learning_rate": 0.001,
                      "train_acc": 0.7709239130434783,
                      "train_loss": 2.498999805286013,
                      "val_acc": 0.7381465517241379,
                      "val_ce_original": 0.7112342715263367,
                      "val_ce_sample_weighted": 0.7240870810788254
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-G-BNCI2014001-seed15-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 27.800674819946288,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.566766304347826,
                        "train_loss": 4.196897758286575,
                        "val_acc": 0.5836206896551724,
                        "val_ce_original": 1.0345235065619152,
                        "val_ce_sample_weighted": 1.034071830017813
                      },
                      "11-20": {
                        "gradient_l2": 24.58440055847168,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6825543478260869,
                        "train_loss": 3.290782128942424,
                        "val_acc": 0.6733836206896552,
                        "val_ce_original": 0.8511659614245097,
                        "val_ce_sample_weighted": 0.8506159145256568
                      },
                      "21-30": {
                        "gradient_l2": 23.73540344238281,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7135326086956522,
                        "train_loss": 3.038312079166544,
                        "val_acc": 0.6898706896551725,
                        "val_ce_original": 0.7933611818154653,
                        "val_ce_sample_weighted": 0.7933028482157609
                      },
                      "81-90": {
                        "gradient_l2": 24.444960498809813,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7754347826086956,
                        "train_loss": 2.478145213990376,
                        "val_acc": 0.7292025862068965,
                        "val_ce_original": 0.7053029819329579,
                        "val_ce_sample_weighted": 0.704406169159659
                      },
                      "91-100": {
                        "gradient_l2": 22.943037033081055,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7817391304347826,
                        "train_loss": 2.420355721177726,
                        "val_acc": 0.728125,
                        "val_ce_original": 0.7112750597794851,
                        "val_ce_sample_weighted": 0.7104446688602711
                      }
                    },
                    "selected": {
                      "gradient_l2": 33.06147384643555,
                      "learning_rate": 0.001,
                      "train_acc": 0.7741847826086956,
                      "train_loss": 2.4609938777726272,
                      "val_acc": 0.740301724137931,
                      "val_ce_original": 0.6900178591410319,
                      "val_ce_sample_weighted": 0.6921305122046635
                    },
                    "selected_epoch": 86,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed14-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 18.346900463104248,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5282336956521738,
                        "train_loss": 4.413595322493849,
                        "val_acc": 0.5747844827586207,
                        "val_ce_original": 1.0410556745529176,
                        "val_ce_sample_weighted": 1.046444361374296
                      },
                      "11-20": {
                        "gradient_l2": 18.362437057495118,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6365489130434783,
                        "train_loss": 3.6552880727011585,
                        "val_acc": 0.6713362068965518,
                        "val_ce_original": 0.8546380720535914,
                        "val_ce_sample_weighted": 0.8588728545040919
                      },
                      "21-30": {
                        "gradient_l2": 22.414845085144044,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6689945652173913,
                        "train_loss": 3.417578006201777,
                        "val_acc": 0.694396551724138,
                        "val_ce_original": 0.7955973899364471,
                        "val_ce_sample_weighted": 0.7982168442216413
                      },
                      "81-90": {
                        "gradient_l2": 20.215170669555665,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7259239130434783,
                        "train_loss": 2.889614721207783,
                        "val_acc": 0.7497844827586206,
                        "val_ce_original": 0.7068723943829537,
                        "val_ce_sample_weighted": 0.7065106569693007
                      },
                      "91-100": {
                        "gradient_l2": 19.295731258392333,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7308967391304348,
                        "train_loss": 2.8200459270641725,
                        "val_acc": 0.7445043103448277,
                        "val_ce_original": 0.7060837084054946,
                        "val_ce_sample_weighted": 0.7040049783114729
                      }
                    },
                    "selected": {
                      "gradient_l2": 22.125198364257812,
                      "learning_rate": 0.001,
                      "train_acc": 0.7241847826086957,
                      "train_loss": 2.898080932682958,
                      "val_acc": 0.759698275862069,
                      "val_ce_original": 0.7074191331863403,
                      "val_ce_sample_weighted": 0.7066736180206825
                    },
                    "selected_epoch": 84,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed14-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 18.067017555236816,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5423913043478261,
                        "train_loss": 4.351639641975535,
                        "val_acc": 0.5752155172413793,
                        "val_ce_original": 1.0371610550085704,
                        "val_ce_sample_weighted": 1.0401092636174167
                      },
                      "11-20": {
                        "gradient_l2": 19.10666971206665,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6587228260869564,
                        "train_loss": 3.506118078478452,
                        "val_acc": 0.6867456896551724,
                        "val_ce_original": 0.8378138573964437,
                        "val_ce_sample_weighted": 0.8373292109061932
                      },
                      "21-30": {
                        "gradient_l2": 21.681301879882813,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6878532608695653,
                        "train_loss": 3.2661018055060813,
                        "val_acc": 0.7178879310344828,
                        "val_ce_original": 0.7679162691036859,
                        "val_ce_sample_weighted": 0.7662919001332644
                      },
                      "81-90": {
                        "gradient_l2": 19.931117916107176,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7497826086956522,
                        "train_loss": 2.6994259528045,
                        "val_acc": 0.7588362068965517,
                        "val_ce_original": 0.6753119353453318,
                        "val_ce_sample_weighted": 0.6680290211891305
                      },
                      "91-100": {
                        "gradient_l2": 18.330687236785888,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7545108695652175,
                        "train_loss": 2.6489773869514464,
                        "val_acc": 0.7614224137931036,
                        "val_ce_original": 0.6687898069620133,
                        "val_ce_sample_weighted": 0.6614885784428696
                      }
                    },
                    "selected": {
                      "gradient_l2": 16.992956161499023,
                      "learning_rate": 0.001,
                      "train_acc": 0.751358695652174,
                      "train_loss": 2.652872661064411,
                      "val_acc": 0.7823275862068966,
                      "val_ce_original": 0.6589787840843201,
                      "val_ce_sample_weighted": 0.6481418034126019
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed14-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.92687397003174,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5109782608695652,
                        "train_loss": 4.509342569729378,
                        "val_acc": 0.5609913793103448,
                        "val_ce_original": 1.06908384958903,
                        "val_ce_sample_weighted": 1.073130187906068
                      },
                      "11-20": {
                        "gradient_l2": 17.154895973205566,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6178804347826086,
                        "train_loss": 3.7810670758115834,
                        "val_acc": 0.6589439655172413,
                        "val_ce_original": 0.8894824290275574,
                        "val_ce_sample_weighted": 0.8912643058546659
                      },
                      "21-30": {
                        "gradient_l2": 19.555434131622313,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6491847826086957,
                        "train_loss": 3.5515862510122096,
                        "val_acc": 0.6873922413793103,
                        "val_ce_original": 0.828977703054746,
                        "val_ce_sample_weighted": 0.829321136762356
                      },
                      "81-90": {
                        "gradient_l2": 19.72342939376831,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7160054347826087,
                        "train_loss": 2.9793667139678166,
                        "val_acc": 0.7326508620689655,
                        "val_ce_original": 0.7364319950342179,
                        "val_ce_sample_weighted": 0.7340374118295209
                      },
                      "91-100": {
                        "gradient_l2": 17.650396251678465,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7186413043478261,
                        "train_loss": 2.9278941840961066,
                        "val_acc": 0.7389008620689654,
                        "val_ce_original": 0.725759229461352,
                        "val_ce_sample_weighted": 0.7231265191374153
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.211763381958008,
                      "learning_rate": 0.001,
                      "train_acc": 0.7269021739130435,
                      "train_loss": 2.908613710567869,
                      "val_acc": 0.7564655172413793,
                      "val_ce_original": 0.7164560119311015,
                      "val_ce_sample_weighted": 0.7095924471986705
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed14-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 18.099075698852538,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.540679347826087,
                        "train_loss": 4.348352293310494,
                        "val_acc": 0.5844827586206895,
                        "val_ce_original": 1.0284320787588757,
                        "val_ce_sample_weighted": 1.0326370664711657
                      },
                      "11-20": {
                        "gradient_l2": 18.507985019683836,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6537771739130434,
                        "train_loss": 3.565096409156405,
                        "val_acc": 0.6821120689655172,
                        "val_ce_original": 0.838550829688708,
                        "val_ce_sample_weighted": 0.8388927393946155
                      },
                      "21-30": {
                        "gradient_l2": 19.90309896469116,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6813858695652174,
                        "train_loss": 3.3159725592054174,
                        "val_acc": 0.7125,
                        "val_ce_original": 0.7772248462835948,
                        "val_ce_sample_weighted": 0.777078251386511
                      },
                      "81-90": {
                        "gradient_l2": 20.41983528137207,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7376358695652174,
                        "train_loss": 2.7823748750933293,
                        "val_acc": 0.756573275862069,
                        "val_ce_original": 0.6925743369261423,
                        "val_ce_sample_weighted": 0.6882337290665199
                      },
                      "91-100": {
                        "gradient_l2": 17.366390419006347,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7454619565217392,
                        "train_loss": 2.726159170578266,
                        "val_acc": 0.7589439655172414,
                        "val_ce_original": 0.6856787981589635,
                        "val_ce_sample_weighted": 0.6810061582203568
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.404123306274414,
                      "learning_rate": 0.001,
                      "train_acc": 0.7377717391304348,
                      "train_loss": 2.777938883880089,
                      "val_acc": 0.771551724137931,
                      "val_ce_original": 0.67317809065183,
                      "val_ce_sample_weighted": 0.6691053201412333
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed14-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.34164161682129,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5307065217391305,
                        "train_loss": 4.408455918986222,
                        "val_acc": 0.5815732758620691,
                        "val_ce_original": 1.0398730715115865,
                        "val_ce_sample_weighted": 1.043140903834639
                      },
                      "11-20": {
                        "gradient_l2": 16.71097526550293,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.640108695652174,
                        "train_loss": 3.6190573009951366,
                        "val_acc": 0.697198275862069,
                        "val_ce_original": 0.8426475719610851,
                        "val_ce_sample_weighted": 0.8422884871219767
                      },
                      "21-30": {
                        "gradient_l2": 19.27144937515259,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.67375,
                        "train_loss": 3.350051946886655,
                        "val_acc": 0.7181034482758621,
                        "val_ce_original": 0.7792987418174744,
                        "val_ce_sample_weighted": 0.7776074452646847
                      },
                      "81-90": {
                        "gradient_l2": 19.835335731506348,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7393750000000001,
                        "train_loss": 2.763674647232582,
                        "val_acc": 0.7581896551724139,
                        "val_ce_original": 0.6777637791633605,
                        "val_ce_sample_weighted": 0.6737432183890507
                      },
                      "91-100": {
                        "gradient_l2": 17.470446968078612,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7437771739130435,
                        "train_loss": 2.695363084817755,
                        "val_acc": 0.7641163793103448,
                        "val_ce_original": 0.6722574124733607,
                        "val_ce_sample_weighted": 0.6674363925539215
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.888648986816406,
                      "learning_rate": 0.001,
                      "train_acc": 0.7423913043478261,
                      "train_loss": 2.700747385107238,
                      "val_acc": 0.7758620689655172,
                      "val_ce_original": 0.6633574585119884,
                      "val_ce_sample_weighted": 0.6590735624576437
                    },
                    "selected_epoch": 91,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed14-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.277812480926514,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5408695652173914,
                        "train_loss": 4.336726001213337,
                        "val_acc": 0.5755387931034482,
                        "val_ce_original": 1.0409777629375456,
                        "val_ce_sample_weighted": 1.044783153821682
                      },
                      "11-20": {
                        "gradient_l2": 16.497472953796386,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6548097826086956,
                        "train_loss": 3.4866776486922952,
                        "val_acc": 0.6881465517241379,
                        "val_ce_original": 0.8313215776284537,
                        "val_ce_sample_weighted": 0.8317025040758066
                      },
                      "21-30": {
                        "gradient_l2": 19.25188617706299,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6903804347826087,
                        "train_loss": 3.176716388094014,
                        "val_acc": 0.715301724137931,
                        "val_ce_original": 0.7619623160362244,
                        "val_ce_sample_weighted": 0.7614411935724061
                      },
                      "81-90": {
                        "gradient_l2": 20.68999137878418,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.753070652173913,
                        "train_loss": 2.603709627431014,
                        "val_acc": 0.7622844827586206,
                        "val_ce_original": 0.6759963087240854,
                        "val_ce_sample_weighted": 0.6713298873654727
                      },
                      "91-100": {
                        "gradient_l2": 21.74473581314087,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7576086956521739,
                        "train_loss": 2.5657285497106357,
                        "val_acc": 0.7735991379310345,
                        "val_ce_original": 0.6574189993739128,
                        "val_ce_sample_weighted": 0.6534885732264353
                      }
                    },
                    "selected": {
                      "gradient_l2": 31.151103973388672,
                      "learning_rate": 0.001,
                      "train_acc": 0.7627717391304348,
                      "train_loss": 2.5785610100318648,
                      "val_acc": 0.7801724137931034,
                      "val_ce_original": 0.6607449402411779,
                      "val_ce_sample_weighted": 0.6586829865800923
                    },
                    "selected_epoch": 99,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed14-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.313440990447997,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5236141304347826,
                        "train_loss": 4.45389781943683,
                        "val_acc": 0.56875,
                        "val_ce_original": 1.0599948517481486,
                        "val_ce_sample_weighted": 1.063681045071832
                      },
                      "11-20": {
                        "gradient_l2": 15.659292316436767,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6334782608695653,
                        "train_loss": 3.677641115517452,
                        "val_acc": 0.6735991379310345,
                        "val_ce_original": 0.8660077879826227,
                        "val_ce_sample_weighted": 0.8679156671310293
                      },
                      "21-30": {
                        "gradient_l2": 19.467396068573,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6664945652173913,
                        "train_loss": 3.425659487165254,
                        "val_acc": 0.6985991379310345,
                        "val_ce_original": 0.8013943656285605,
                        "val_ce_sample_weighted": 0.803567881625274
                      },
                      "81-90": {
                        "gradient_l2": 19.770888900756837,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7275815217391305,
                        "train_loss": 2.8773266597040768,
                        "val_acc": 0.7434267241379311,
                        "val_ce_original": 0.7078088562687237,
                        "val_ce_sample_weighted": 0.7074265466681842
                      },
                      "91-100": {
                        "gradient_l2": 20.368803119659425,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7344021739130435,
                        "train_loss": 2.836128541313369,
                        "val_acc": 0.7456896551724138,
                        "val_ce_original": 0.7008786937594413,
                        "val_ce_sample_weighted": 0.7008562553545525
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.799869537353516,
                      "learning_rate": 0.001,
                      "train_acc": 0.7410326086956521,
                      "train_loss": 2.786467095901226,
                      "val_acc": 0.7564655172413793,
                      "val_ce_original": 0.699052502711614,
                      "val_ce_sample_weighted": 0.6988004815989527
                    },
                    "selected_epoch": 96,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed14-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.630665874481203,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5264945652173912,
                        "train_loss": 4.458198154383693,
                        "val_acc": 0.5599137931034484,
                        "val_ce_original": 1.0674825048446657,
                        "val_ce_sample_weighted": 1.0710902121560326
                      },
                      "11-20": {
                        "gradient_l2": 17.10602436065674,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6272010869565218,
                        "train_loss": 3.7519226094772073,
                        "val_acc": 0.6575431034482758,
                        "val_ce_original": 0.895874920686086,
                        "val_ce_sample_weighted": 0.896591263392876
                      },
                      "21-30": {
                        "gradient_l2": 19.03008117675781,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6592663043478261,
                        "train_loss": 3.501432013100591,
                        "val_acc": 0.6804956896551724,
                        "val_ce_original": 0.8341728033622106,
                        "val_ce_sample_weighted": 0.8345377463718939
                      },
                      "81-90": {
                        "gradient_l2": 20.054668807983397,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.723125,
                        "train_loss": 2.9375864542763805,
                        "val_acc": 0.7310344827586206,
                        "val_ce_original": 0.7343752501408258,
                        "val_ce_sample_weighted": 0.7316309994664685
                      },
                      "91-100": {
                        "gradient_l2": 20.330488777160646,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7229076086956521,
                        "train_loss": 2.8987657925178265,
                        "val_acc": 0.7338362068965518,
                        "val_ce_original": 0.7338202903668086,
                        "val_ce_sample_weighted": 0.7320096932608506
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.722227096557617,
                      "learning_rate": 0.001,
                      "train_acc": 0.7293478260869565,
                      "train_loss": 2.9331698171023666,
                      "val_acc": 0.7413793103448276,
                      "val_ce_original": 0.7215771476427714,
                      "val_ce_sample_weighted": 0.7191316094891779
                    },
                    "selected_epoch": 89,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed14-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 19.104741477966307,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5281521739130435,
                        "train_loss": 4.442881342460369,
                        "val_acc": 0.5799568965517241,
                        "val_ce_original": 1.039141301314036,
                        "val_ce_sample_weighted": 1.0426160985025865
                      },
                      "11-20": {
                        "gradient_l2": 18.953233432769775,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.631820652173913,
                        "train_loss": 3.690251702275769,
                        "val_acc": 0.6707974137931034,
                        "val_ce_original": 0.855336283047994,
                        "val_ce_sample_weighted": 0.8599544305225898
                      },
                      "21-30": {
                        "gradient_l2": 19.077648067474364,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.661195652173913,
                        "train_loss": 3.4701840881643626,
                        "val_acc": 0.6957974137931033,
                        "val_ce_original": 0.7971903363863627,
                        "val_ce_sample_weighted": 0.8039227750794641
                      },
                      "81-90": {
                        "gradient_l2": 18.117795276641846,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7239673913043478,
                        "train_loss": 2.917231859420908,
                        "val_acc": 0.7331896551724137,
                        "val_ce_original": 0.7093237340450287,
                        "val_ce_sample_weighted": 0.7145492593789922
                      },
                      "91-100": {
                        "gradient_l2": 20.206000423431398,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7283423913043479,
                        "train_loss": 2.86523781521567,
                        "val_acc": 0.7373922413793104,
                        "val_ce_original": 0.7004274485508601,
                        "val_ce_sample_weighted": 0.7058364033699036
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.412734985351562,
                      "learning_rate": 0.001,
                      "train_acc": 0.7233695652173913,
                      "train_loss": 2.8546993156959273,
                      "val_acc": 0.7489224137931034,
                      "val_ce_original": 0.6955646951993306,
                      "val_ce_sample_weighted": 0.7043402379956739
                    },
                    "selected_epoch": 96,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed15-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.986750221252443,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5305978260869565,
                        "train_loss": 4.390554439610448,
                        "val_acc": 0.56875,
                        "val_ce_original": 1.0722573324044544,
                        "val_ce_sample_weighted": 1.0813357291550472
                      },
                      "11-20": {
                        "gradient_l2": 20.582061958312988,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.63875,
                        "train_loss": 3.6144815259966356,
                        "val_acc": 0.6433189655172413,
                        "val_ce_original": 0.9207102727890014,
                        "val_ce_sample_weighted": 0.9343510831224509
                      },
                      "21-30": {
                        "gradient_l2": 18.08415937423706,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6709510869565216,
                        "train_loss": 3.389618056395958,
                        "val_acc": 0.6655172413793103,
                        "val_ce_original": 0.8635556968053182,
                        "val_ce_sample_weighted": 0.8799838353847635
                      },
                      "81-90": {
                        "gradient_l2": 19.132219219207762,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7330978260869566,
                        "train_loss": 2.824092165560558,
                        "val_acc": 0.7148706896551725,
                        "val_ce_original": 0.7772076974312464,
                        "val_ce_sample_weighted": 0.796519112895275
                      },
                      "91-100": {
                        "gradient_l2": 17.547367572784424,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7406249999999999,
                        "train_loss": 2.761859832960984,
                        "val_acc": 0.7174568965517241,
                        "val_ce_original": 0.774168247183164,
                        "val_ce_sample_weighted": 0.793853614350845
                      }
                    },
                    "selected": {
                      "gradient_l2": 15.437673568725586,
                      "learning_rate": 0.001,
                      "train_acc": 0.7434782608695653,
                      "train_loss": 2.723033942025283,
                      "val_acc": 0.7241379310344828,
                      "val_ce_original": 0.7576190392176311,
                      "val_ce_sample_weighted": 0.7771385445677
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed15-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.310520362854003,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5532880434782609,
                        "train_loss": 4.254962914565513,
                        "val_acc": 0.5863146551724138,
                        "val_ce_original": 1.0331235333283741,
                        "val_ce_sample_weighted": 1.041979246303953
                      },
                      "11-20": {
                        "gradient_l2": 20.834693431854248,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6672010869565218,
                        "train_loss": 3.4156509111667503,
                        "val_acc": 0.6724137931034484,
                        "val_ce_original": 0.8590832765897115,
                        "val_ce_sample_weighted": 0.8711170017719269
                      },
                      "21-30": {
                        "gradient_l2": 18.25273962020874,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7004347826086956,
                        "train_loss": 3.166290363772162,
                        "val_acc": 0.6908405172413793,
                        "val_ce_original": 0.8052087475856144,
                        "val_ce_sample_weighted": 0.8200458106295816
                      },
                      "81-90": {
                        "gradient_l2": 17.664362621307372,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7589945652173913,
                        "train_loss": 2.621265130618523,
                        "val_acc": 0.7449353448275862,
                        "val_ce_original": 0.7173930670817693,
                        "val_ce_sample_weighted": 0.7349869600657759
                      },
                      "91-100": {
                        "gradient_l2": 17.847506618499757,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.766304347826087,
                        "train_loss": 2.5733828857027254,
                        "val_acc": 0.7479525862068966,
                        "val_ce_original": 0.715482265651226,
                        "val_ce_sample_weighted": 0.7338424182657537
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.838956832885742,
                      "learning_rate": 0.001,
                      "train_acc": 0.7711956521739131,
                      "train_loss": 2.621833081903129,
                      "val_acc": 0.7586206896551724,
                      "val_ce_original": 0.7207135925690333,
                      "val_ce_sample_weighted": 0.7376660617261097
                    },
                    "selected_epoch": 92,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed15-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.550772285461427,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5206250000000001,
                        "train_loss": 4.454717472092859,
                        "val_acc": 0.5451508620689655,
                        "val_ce_original": 1.0974743998050691,
                        "val_ce_sample_weighted": 1.1063813994670735
                      },
                      "11-20": {
                        "gradient_l2": 21.36512565612793,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6283695652173914,
                        "train_loss": 3.703980312676265,
                        "val_acc": 0.6229525862068966,
                        "val_ce_original": 0.9508301144838331,
                        "val_ce_sample_weighted": 0.9646183968617998
                      },
                      "21-30": {
                        "gradient_l2": 17.8457781791687,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6622554347826087,
                        "train_loss": 3.4405449398632713,
                        "val_acc": 0.647521551724138,
                        "val_ce_original": 0.8902143780390419,
                        "val_ce_sample_weighted": 0.9076546299046484
                      },
                      "81-90": {
                        "gradient_l2": 19.063573265075682,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7235869565217391,
                        "train_loss": 2.892540803859974,
                        "val_acc": 0.6948275862068966,
                        "val_ce_original": 0.810318792363008,
                        "val_ce_sample_weighted": 0.830603884366052
                      },
                      "91-100": {
                        "gradient_l2": 18.38766860961914,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7319293478260869,
                        "train_loss": 2.8520212050141955,
                        "val_acc": 0.6987068965517241,
                        "val_ce_original": 0.8015351326266925,
                        "val_ce_sample_weighted": 0.8223734596166118
                      }
                    },
                    "selected": {
                      "gradient_l2": 22.688072204589844,
                      "learning_rate": 0.001,
                      "train_acc": 0.7372282608695652,
                      "train_loss": 2.819791612953975,
                      "val_acc": 0.7101293103448276,
                      "val_ce_original": 0.7818771868944168,
                      "val_ce_sample_weighted": 0.8021689504384995
                    },
                    "selected_epoch": 99,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed15-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.740423679351807,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.55,
                        "train_loss": 4.287562921129423,
                        "val_acc": 0.5717672413793103,
                        "val_ce_original": 1.053066881497701,
                        "val_ce_sample_weighted": 1.060774074546222
                      },
                      "11-20": {
                        "gradient_l2": 20.038110160827635,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6652445652173913,
                        "train_loss": 3.4572547324772542,
                        "val_acc": 0.6630387931034483,
                        "val_ce_original": 0.8802191223700842,
                        "val_ce_sample_weighted": 0.8912638601557962
                      },
                      "21-30": {
                        "gradient_l2": 17.446461963653565,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6939402173913043,
                        "train_loss": 3.2080787662802073,
                        "val_acc": 0.6756465517241379,
                        "val_ce_original": 0.8298836088180543,
                        "val_ce_sample_weighted": 0.8444695302124681
                      },
                      "81-90": {
                        "gradient_l2": 17.881135654449462,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7474184782608695,
                        "train_loss": 2.7052339161264487,
                        "val_acc": 0.7186422413793103,
                        "val_ce_original": 0.7581184588869412,
                        "val_ce_sample_weighted": 0.7767004764799414
                      },
                      "91-100": {
                        "gradient_l2": 18.75055694580078,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7516847826086955,
                        "train_loss": 2.665782721905873,
                        "val_acc": 0.7184267241379311,
                        "val_ce_original": 0.7522895169258117,
                        "val_ce_sample_weighted": 0.77138310660576
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.81620979309082,
                      "learning_rate": 0.001,
                      "train_acc": 0.7554347826086957,
                      "train_loss": 2.6700357322035164,
                      "val_acc": 0.7370689655172413,
                      "val_ce_original": 0.7300843516985576,
                      "val_ce_sample_weighted": 0.7485626802362245
                    },
                    "selected_epoch": 99,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed15-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 17.326829528808595,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5457336956521739,
                        "train_loss": 4.286521520285771,
                        "val_acc": 0.5762931034482759,
                        "val_ce_original": 1.0508209784825644,
                        "val_ce_sample_weighted": 1.0605712119875284
                      },
                      "11-20": {
                        "gradient_l2": 18.995321559906007,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.657445652173913,
                        "train_loss": 3.5027075163249313,
                        "val_acc": 0.6554956896551725,
                        "val_ce_original": 0.8975206255912781,
                        "val_ce_sample_weighted": 0.9106962286192795
                      },
                      "21-30": {
                        "gradient_l2": 17.677664852142335,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.682608695652174,
                        "train_loss": 3.2591959834098816,
                        "val_acc": 0.6743534482758621,
                        "val_ce_original": 0.8475409072637559,
                        "val_ce_sample_weighted": 0.8632456110469227
                      },
                      "81-90": {
                        "gradient_l2": 20.306909847259522,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7478260869565218,
                        "train_loss": 2.6835880933136775,
                        "val_acc": 0.7101293103448276,
                        "val_ce_original": 0.7709714291493098,
                        "val_ce_sample_weighted": 0.7886586090614056
                      },
                      "91-100": {
                        "gradient_l2": 20.10494041442871,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7517663043478261,
                        "train_loss": 2.64145766537765,
                        "val_acc": 0.7104525862068966,
                        "val_ce_original": 0.7718142358462017,
                        "val_ce_sample_weighted": 0.7900879339925175
                      }
                    },
                    "selected": {
                      "gradient_l2": 23.355833053588867,
                      "learning_rate": 0.001,
                      "train_acc": 0.7510869565217392,
                      "train_loss": 2.7034203821215135,
                      "val_acc": 0.7273706896551724,
                      "val_ce_original": 0.7684225936730703,
                      "val_ce_sample_weighted": 0.7857548152578289
                    },
                    "selected_epoch": 92,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed15-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 16.054793071746825,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5428532608695653,
                        "train_loss": 4.297676814013514,
                        "val_acc": 0.5785560344827586,
                        "val_ce_original": 1.0389567097028096,
                        "val_ce_sample_weighted": 1.0467942278960654
                      },
                      "11-20": {
                        "gradient_l2": 19.091347408294677,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6620108695652174,
                        "train_loss": 3.4323976800359532,
                        "val_acc": 0.6691810344827587,
                        "val_ce_original": 0.847837369243304,
                        "val_ce_sample_weighted": 0.8598942811119146
                      },
                      "21-30": {
                        "gradient_l2": 19.784106063842774,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6942391304347827,
                        "train_loss": 3.141138735721851,
                        "val_acc": 0.6928879310344828,
                        "val_ce_original": 0.7792466509342194,
                        "val_ce_sample_weighted": 0.7926671159678491
                      },
                      "81-90": {
                        "gradient_l2": 23.749603080749512,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7589130434782609,
                        "train_loss": 2.5833090636236915,
                        "val_acc": 0.7433189655172414,
                        "val_ce_original": 0.6610303909579913,
                        "val_ce_sample_weighted": 0.6764041195141857
                      },
                      "91-100": {
                        "gradient_l2": 21.436763286590576,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7629076086956521,
                        "train_loss": 2.527569232521386,
                        "val_acc": 0.742780172413793,
                        "val_ce_original": 0.6525101175904273,
                        "val_ce_sample_weighted": 0.6682726284039431
                      }
                    },
                    "selected": {
                      "gradient_l2": 18.242286682128906,
                      "learning_rate": 0.001,
                      "train_acc": 0.7690217391304348,
                      "train_loss": 2.4967812690241584,
                      "val_acc": 0.7618534482758621,
                      "val_ce_original": 0.6325813869635264,
                      "val_ce_sample_weighted": 0.6475906927010109
                    },
                    "selected_epoch": 100,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed15-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 15.579060268402099,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.529891304347826,
                        "train_loss": 4.403326783920157,
                        "val_acc": 0.5622844827586208,
                        "val_ce_original": 1.073012707630793,
                        "val_ce_sample_weighted": 1.0818982798477699
                      },
                      "11-20": {
                        "gradient_l2": 18.371178150177002,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6394021739130434,
                        "train_loss": 3.6222683400943354,
                        "val_acc": 0.6412715517241379,
                        "val_ce_original": 0.9156378147999445,
                        "val_ce_sample_weighted": 0.9284310101435101
                      },
                      "21-30": {
                        "gradient_l2": 18.16908378601074,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6688586956521739,
                        "train_loss": 3.3656276526122255,
                        "val_acc": 0.6668103448275863,
                        "val_ce_original": 0.8575571596622467,
                        "val_ce_sample_weighted": 0.8728396490730088
                      },
                      "81-90": {
                        "gradient_l2": 18.480718517303465,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7311684782608696,
                        "train_loss": 2.8215936253810754,
                        "val_acc": 0.7047413793103449,
                        "val_ce_original": 0.7712035184105236,
                        "val_ce_sample_weighted": 0.7897830717008689
                      },
                      "91-100": {
                        "gradient_l2": 18.138117122650147,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7364402173913044,
                        "train_loss": 2.772984095688524,
                        "val_acc": 0.7086206896551724,
                        "val_ce_original": 0.7672020910183589,
                        "val_ce_sample_weighted": 0.7857681686508243
                      }
                    },
                    "selected": {
                      "gradient_l2": 21.136096954345703,
                      "learning_rate": 0.001,
                      "train_acc": 0.7358695652173913,
                      "train_loss": 2.7988069715171027,
                      "val_acc": 0.71875,
                      "val_ce_original": 0.7564930478731792,
                      "val_ce_sample_weighted": 0.7758042493770863
                    },
                    "selected_epoch": 92,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed15-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 19.214042091369627,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.519320652173913,
                        "train_loss": 4.454887871906675,
                        "val_acc": 0.5512931034482759,
                        "val_ce_original": 1.093581212759018,
                        "val_ce_sample_weighted": 1.0995299799688931
                      },
                      "11-20": {
                        "gradient_l2": 20.373999214172365,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6315760869565218,
                        "train_loss": 3.69190848079221,
                        "val_acc": 0.6327586206896552,
                        "val_ce_original": 0.9396052316824596,
                        "val_ce_sample_weighted": 0.9497555048301303
                      },
                      "21-30": {
                        "gradient_l2": 20.197053909301758,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6634782608695652,
                        "train_loss": 3.4351311568556158,
                        "val_acc": 0.6574353448275861,
                        "val_ce_original": 0.881874033411344,
                        "val_ce_sample_weighted": 0.8959708348430437
                      },
                      "81-90": {
                        "gradient_l2": 18.84365882873535,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7284239130434782,
                        "train_loss": 2.869720355601147,
                        "val_acc": 0.694073275862069,
                        "val_ce_original": 0.796863225400448,
                        "val_ce_sample_weighted": 0.8142908156431956
                      },
                      "91-100": {
                        "gradient_l2": 19.31864528656006,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.732663043478261,
                        "train_loss": 2.8227087962216344,
                        "val_acc": 0.6919181034482759,
                        "val_ce_original": 0.7998755306005477,
                        "val_ce_sample_weighted": 0.8181594969897434
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.66200065612793,
                      "learning_rate": 0.001,
                      "train_acc": 0.7290760869565217,
                      "train_loss": 2.7913292112021613,
                      "val_acc": 0.7079741379310345,
                      "val_ce_original": 0.777722974618276,
                      "val_ce_sample_weighted": 0.795800297424711
                    },
                    "selected_epoch": 99,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-M4-BNCI2014001-seed15-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 18.892607402801513,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5351086956521739,
                        "train_loss": 4.374732647270992,
                        "val_acc": 0.5617456896551725,
                        "val_ce_original": 1.0761478666464488,
                        "val_ce_sample_weighted": 1.0771735277669183
                      },
                      "11-20": {
                        "gradient_l2": 19.386550426483154,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6423641304347826,
                        "train_loss": 3.5994074262421707,
                        "val_acc": 0.6412715517241379,
                        "val_ce_original": 0.9297662580013275,
                        "val_ce_sample_weighted": 0.9320547519059017
                      },
                      "21-30": {
                        "gradient_l2": 17.929995346069337,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6696467391304349,
                        "train_loss": 3.392744514859956,
                        "val_acc": 0.649353448275862,
                        "val_ce_original": 0.8931439920266468,
                        "val_ce_sample_weighted": 0.8951885632399856
                      },
                      "81-90": {
                        "gradient_l2": 17.758964920043944,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7299728260869565,
                        "train_loss": 2.835312866753545,
                        "val_acc": 0.6910560344827585,
                        "val_ce_original": 0.8088149658838907,
                        "val_ce_sample_weighted": 0.8107917284143383
                      },
                      "91-100": {
                        "gradient_l2": 17.714273929595947,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7391576086956522,
                        "train_loss": 2.7777707930268916,
                        "val_acc": 0.6935344827586206,
                        "val_ce_original": 0.8055711648861568,
                        "val_ce_sample_weighted": 0.8077626809991638
                      }
                    },
                    "selected": {
                      "gradient_l2": 17.156368255615234,
                      "learning_rate": 0.001,
                      "train_acc": 0.7334239130434783,
                      "train_loss": 2.7647984438929063,
                      "val_acc": 0.7047413793103449,
                      "val_ce_original": 0.8099035501480103,
                      "val_ce_sample_weighted": 0.8111518621444702
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed14-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 30.398910522460938,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5654619565217393,
                        "train_loss": 4.140898695485346,
                        "val_acc": 0.5994612068965518,
                        "val_ce_original": 0.9975851559638977,
                        "val_ce_sample_weighted": 0.9951160079446332
                      },
                      "11-20": {
                        "gradient_l2": 32.99165687561035,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6728532608695652,
                        "train_loss": 3.32519299901765,
                        "val_acc": 0.6959051724137931,
                        "val_ce_original": 0.7964933351675668,
                        "val_ce_sample_weighted": 0.7909919286596365
                      },
                      "21-30": {
                        "gradient_l2": 29.13824329376221,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7033423913043478,
                        "train_loss": 3.0221002508854045,
                        "val_acc": 0.7304956896551724,
                        "val_ce_original": 0.7276853233575821,
                        "val_ce_sample_weighted": 0.7200384522306509
                      },
                      "81-90": {
                        "gradient_l2": 28.772374534606932,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7732880434782609,
                        "train_loss": 2.3737688681174967,
                        "val_acc": 0.7661637931034483,
                        "val_ce_original": 0.6313064301013946,
                        "val_ce_sample_weighted": 0.6204283915717026
                      },
                      "91-100": {
                        "gradient_l2": 25.593765258789062,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7789130434782608,
                        "train_loss": 2.324950050485545,
                        "val_acc": 0.7695043103448275,
                        "val_ce_original": 0.6251225990056991,
                        "val_ce_sample_weighted": 0.6152577764001387
                      }
                    },
                    "selected": {
                      "gradient_l2": 29.341598510742188,
                      "learning_rate": 0.001,
                      "train_acc": 0.783695652173913,
                      "train_loss": 2.3198758466490386,
                      "val_acc": 0.7823275862068966,
                      "val_ce_original": 0.6172850072383881,
                      "val_ce_sample_weighted": 0.6088149259830343
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed14-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 30.73234443664551,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.578125,
                        "train_loss": 4.062785918548189,
                        "val_acc": 0.6216594827586206,
                        "val_ce_original": 0.9704116626580557,
                        "val_ce_sample_weighted": 0.9677945385719167
                      },
                      "11-20": {
                        "gradient_l2": 30.243259239196778,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6926902173913044,
                        "train_loss": 3.1432506721595237,
                        "val_acc": 0.7198275862068966,
                        "val_ce_original": 0.7832254048188527,
                        "val_ce_sample_weighted": 0.7723222814757249
                      },
                      "21-30": {
                        "gradient_l2": 29.357686042785645,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7288315217391305,
                        "train_loss": 2.834480575035358,
                        "val_acc": 0.7459051724137931,
                        "val_ce_original": 0.7160568958520889,
                        "val_ce_sample_weighted": 0.7025536767367658
                      },
                      "81-90": {
                        "gradient_l2": 28.525702476501465,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7964945652173914,
                        "train_loss": 2.172768365103623,
                        "val_acc": 0.7782327586206896,
                        "val_ce_original": 0.6235382521152496,
                        "val_ce_sample_weighted": 0.6081613487210766
                      },
                      "91-100": {
                        "gradient_l2": 23.661346626281738,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7998641304347827,
                        "train_loss": 2.1256713295805048,
                        "val_acc": 0.7816810344827586,
                        "val_ce_original": 0.6171861835320791,
                        "val_ce_sample_weighted": 0.6007688362022926
                      }
                    },
                    "selected": {
                      "gradient_l2": 32.445186614990234,
                      "learning_rate": 0.001,
                      "train_acc": 0.7815217391304348,
                      "train_loss": 2.2565348806052374,
                      "val_acc": 0.7963362068965517,
                      "val_ce_original": 0.6121187229951223,
                      "val_ce_sample_weighted": 0.5960785787681053
                    },
                    "selected_epoch": 72,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed14-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 30.849195098876955,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5503532608695652,
                        "train_loss": 4.239081080206509,
                        "val_acc": 0.5832974137931035,
                        "val_ce_original": 1.016050854921341,
                        "val_ce_sample_weighted": 1.013543817503699
                      },
                      "11-20": {
                        "gradient_l2": 32.05344066619873,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6682608695652175,
                        "train_loss": 3.354577639596216,
                        "val_acc": 0.6891163793103449,
                        "val_ce_original": 0.8198301223913829,
                        "val_ce_sample_weighted": 0.8082697971113797
                      },
                      "21-30": {
                        "gradient_l2": 29.22843647003174,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6984510869565217,
                        "train_loss": 3.0642084261466715,
                        "val_acc": 0.7186422413793103,
                        "val_ce_original": 0.7634812863667806,
                        "val_ce_sample_weighted": 0.7483586792288156
                      },
                      "81-90": {
                        "gradient_l2": 29.03314094543457,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7658152173913044,
                        "train_loss": 2.4769887157555286,
                        "val_acc": 0.7524784482758621,
                        "val_ce_original": 0.6638961537679036,
                        "val_ce_sample_weighted": 0.6478045936288505
                      },
                      "91-100": {
                        "gradient_l2": 25.150168895721436,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7701630434782608,
                        "train_loss": 2.4172464413889525,
                        "val_acc": 0.7514008620689655,
                        "val_ce_original": 0.6612243350346884,
                        "val_ce_sample_weighted": 0.6443896384074771
                      }
                    },
                    "selected": {
                      "gradient_l2": 28.83585548400879,
                      "learning_rate": 0.001,
                      "train_acc": 0.7641304347826087,
                      "train_loss": 2.5154008906463097,
                      "val_acc": 0.7672413793103449,
                      "val_ce_original": 0.6396470765272776,
                      "val_ce_sample_weighted": 0.6256608901352718
                    },
                    "selected_epoch": 85,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed14-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 31.409616470336914,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5739673913043478,
                        "train_loss": 4.06974308984033,
                        "val_acc": 0.6104525862068966,
                        "val_ce_original": 0.976167061328888,
                        "val_ce_sample_weighted": 0.9722271555456621
                      },
                      "11-20": {
                        "gradient_l2": 29.48794593811035,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6932336956521739,
                        "train_loss": 3.166883631821336,
                        "val_acc": 0.7113146551724138,
                        "val_ce_original": 0.7801342310508093,
                        "val_ce_sample_weighted": 0.7674652335972622
                      },
                      "21-30": {
                        "gradient_l2": 28.604452514648436,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7234782608695653,
                        "train_loss": 2.8906877799280757,
                        "val_acc": 0.7313577586206896,
                        "val_ce_original": 0.7259105588992437,
                        "val_ce_sample_weighted": 0.7100168448069999
                      },
                      "81-90": {
                        "gradient_l2": 26.218811988830566,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7813858695652175,
                        "train_loss": 2.3376587066157115,
                        "val_acc": 0.7612068965517242,
                        "val_ce_original": 0.6412234391768774,
                        "val_ce_sample_weighted": 0.6224595289805839
                      },
                      "91-100": {
                        "gradient_l2": 24.38052635192871,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7866032608695652,
                        "train_loss": 2.269828150601223,
                        "val_acc": 0.7616379310344827,
                        "val_ce_original": 0.6330663639307021,
                        "val_ce_sample_weighted": 0.615171695372154
                      }
                    },
                    "selected": {
                      "gradient_l2": 23.895545959472656,
                      "learning_rate": 0.001,
                      "train_acc": 0.7785326086956522,
                      "train_loss": 2.3914395591308333,
                      "val_acc": 0.7769396551724138,
                      "val_ce_original": 0.6249483942985534,
                      "val_ce_sample_weighted": 0.6065490533565653
                    },
                    "selected_epoch": 72,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed14-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 26.93200340270996,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5577717391304348,
                        "train_loss": 4.158464105375881,
                        "val_acc": 0.5932112068965518,
                        "val_ce_original": 0.9937725599606833,
                        "val_ce_sample_weighted": 0.9915279464475042
                      },
                      "11-20": {
                        "gradient_l2": 29.980130004882813,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6852445652173913,
                        "train_loss": 3.19465402118091,
                        "val_acc": 0.7021551724137931,
                        "val_ce_original": 0.7856906139850616,
                        "val_ce_sample_weighted": 0.774192107956985
                      },
                      "21-30": {
                        "gradient_l2": 29.848770332336425,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7184239130434782,
                        "train_loss": 2.8987866927837507,
                        "val_acc": 0.728448275862069,
                        "val_ce_original": 0.7242888538042704,
                        "val_ce_sample_weighted": 0.7088507208330878
                      },
                      "81-90": {
                        "gradient_l2": 26.367820930480956,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7874728260869566,
                        "train_loss": 2.2535578049462415,
                        "val_acc": 0.7726293103448276,
                        "val_ce_original": 0.6104414000113805,
                        "val_ce_sample_weighted": 0.5914342282147242
                      },
                      "91-100": {
                        "gradient_l2": 23.353504180908203,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7947826086956522,
                        "train_loss": 2.198370774449973,
                        "val_acc": 0.7719827586206897,
                        "val_ce_original": 0.6120315592487654,
                        "val_ce_sample_weighted": 0.594145357917095
                      }
                    },
                    "selected": {
                      "gradient_l2": 32.79766082763672,
                      "learning_rate": 0.001,
                      "train_acc": 0.7923913043478261,
                      "train_loss": 2.1812792338173965,
                      "val_acc": 0.7866379310344828,
                      "val_ce_original": 0.5865982085466385,
                      "val_ce_sample_weighted": 0.5680414058011154
                    },
                    "selected_epoch": 94,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed14-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 27.719076919555665,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5672554347826086,
                        "train_loss": 4.09390469789505,
                        "val_acc": 0.602478448275862,
                        "val_ce_original": 0.9925153092543285,
                        "val_ce_sample_weighted": 0.991388324416917
                      },
                      "11-20": {
                        "gradient_l2": 27.417177963256837,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.693016304347826,
                        "train_loss": 3.1480552924090417,
                        "val_acc": 0.7040948275862069,
                        "val_ce_original": 0.7856626399358113,
                        "val_ce_sample_weighted": 0.774002376096002
                      },
                      "21-30": {
                        "gradient_l2": 28.583285522460937,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7231521739130435,
                        "train_loss": 2.8438098687550117,
                        "val_acc": 0.7357758620689655,
                        "val_ce_original": 0.7299224080642064,
                        "val_ce_sample_weighted": 0.7127758443355561
                      },
                      "81-90": {
                        "gradient_l2": 27.98216133117676,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7930978260869564,
                        "train_loss": 2.210423372120693,
                        "val_acc": 0.7771551724137931,
                        "val_ce_original": 0.6285921682914098,
                        "val_ce_sample_weighted": 0.6095558472748461
                      },
                      "91-100": {
                        "gradient_l2": 27.034969902038576,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7974184782608696,
                        "train_loss": 2.151251637524572,
                        "val_acc": 0.7876077586206897,
                        "val_ce_original": 0.6159359123309454,
                        "val_ce_sample_weighted": 0.5970938647615498
                      }
                    },
                    "selected": {
                      "gradient_l2": 26.30917739868164,
                      "learning_rate": 0.001,
                      "train_acc": 0.7986413043478261,
                      "train_loss": 2.13575142621994,
                      "val_acc": 0.7974137931034483,
                      "val_ce_original": 0.6224413394927979,
                      "val_ce_sample_weighted": 0.6026235120049839
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed14-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 30.768196296691894,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5497826086956521,
                        "train_loss": 4.25076419526133,
                        "val_acc": 0.5728448275862068,
                        "val_ce_original": 1.0332928800582883,
                        "val_ce_sample_weighted": 1.0325441880472774
                      },
                      "11-20": {
                        "gradient_l2": 29.77123107910156,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6698641304347827,
                        "train_loss": 3.3532227236649086,
                        "val_acc": 0.6830818965517242,
                        "val_ce_original": 0.8264397438367208,
                        "val_ce_sample_weighted": 0.8170940886283743
                      },
                      "21-30": {
                        "gradient_l2": 25.992377090454102,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7069836956521739,
                        "train_loss": 3.044022624657072,
                        "val_acc": 0.707219827586207,
                        "val_ce_original": 0.756686721642812,
                        "val_ce_sample_weighted": 0.7451231200119545
                      },
                      "81-90": {
                        "gradient_l2": 27.413824844360352,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7683423913043478,
                        "train_loss": 2.4323829054832458,
                        "val_acc": 0.7434267241379311,
                        "val_ce_original": 0.6499610579013824,
                        "val_ce_sample_weighted": 0.6362170622266572
                      },
                      "91-100": {
                        "gradient_l2": 25.837419509887695,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7740489130434783,
                        "train_loss": 2.383753899253648,
                        "val_acc": 0.745581896551724,
                        "val_ce_original": 0.6485518068075181,
                        "val_ce_sample_weighted": 0.6346215903759003
                      }
                    },
                    "selected": {
                      "gradient_l2": 31.210832595825195,
                      "learning_rate": 0.001,
                      "train_acc": 0.7644021739130434,
                      "train_loss": 2.466762793475184,
                      "val_acc": 0.7575431034482759,
                      "val_ce_original": 0.6297452886899312,
                      "val_ce_sample_weighted": 0.6182096785512464
                    },
                    "selected_epoch": 85,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed14-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 31.479727363586427,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5639130434782609,
                        "train_loss": 4.144763277727982,
                        "val_acc": 0.6012931034482758,
                        "val_ce_original": 1.0076321915785473,
                        "val_ce_sample_weighted": 1.0033288501459976
                      },
                      "11-20": {
                        "gradient_l2": 32.56654739379883,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.674836956521739,
                        "train_loss": 3.2830475466004736,
                        "val_acc": 0.6852370689655173,
                        "val_ce_original": 0.8322616279125213,
                        "val_ce_sample_weighted": 0.815601662109638
                      },
                      "21-30": {
                        "gradient_l2": 27.48938045501709,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7076086956521739,
                        "train_loss": 2.999313562080778,
                        "val_acc": 0.7086206896551724,
                        "val_ce_original": 0.779025305112203,
                        "val_ce_sample_weighted": 0.7588066442259427
                      },
                      "81-90": {
                        "gradient_l2": 27.509462738037108,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7669293478260869,
                        "train_loss": 2.4319569328735615,
                        "val_acc": 0.7425646551724138,
                        "val_ce_original": 0.6932804471254349,
                        "val_ce_sample_weighted": 0.6686469499407143
                      },
                      "91-100": {
                        "gradient_l2": 26.646662521362305,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7714402173913044,
                        "train_loss": 2.3907760320038625,
                        "val_acc": 0.7454741379310346,
                        "val_ce_original": 0.6890932257970175,
                        "val_ce_sample_weighted": 0.6646629748673275
                      }
                    },
                    "selected": {
                      "gradient_l2": 24.10266876220703,
                      "learning_rate": 0.001,
                      "train_acc": 0.7736413043478261,
                      "train_loss": 2.3753228249221015,
                      "val_acc": 0.7564655172413793,
                      "val_ce_original": 0.6732712050278982,
                      "val_ce_sample_weighted": 0.648807182394225
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed14-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 28.720446968078612,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5591304347826087,
                        "train_loss": 4.191685680685372,
                        "val_acc": 0.5995689655172415,
                        "val_ce_original": 1.0010712381203968,
                        "val_ce_sample_weighted": 0.9977580724091364
                      },
                      "11-20": {
                        "gradient_l2": 27.98112049102783,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6767391304347826,
                        "train_loss": 3.281049032457944,
                        "val_acc": 0.6964439655172414,
                        "val_ce_original": 0.7863686764240265,
                        "val_ce_sample_weighted": 0.7828572556890292
                      },
                      "21-30": {
                        "gradient_l2": 28.003990936279298,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7089402173913044,
                        "train_loss": 2.9756613702609624,
                        "val_acc": 0.7275862068965517,
                        "val_ce_original": 0.7043049216270446,
                        "val_ce_sample_weighted": 0.7042382947329818
                      },
                      "81-90": {
                        "gradient_l2": 23.96512966156006,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7770652173913044,
                        "train_loss": 2.343694994778469,
                        "val_acc": 0.7674568965517242,
                        "val_ce_original": 0.605884156425794,
                        "val_ce_sample_weighted": 0.6098555667647001
                      },
                      "91-100": {
                        "gradient_l2": 26.27644634246826,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7765217391304348,
                        "train_loss": 2.295187094499325,
                        "val_acc": 0.762823275862069,
                        "val_ce_original": 0.6092785052458445,
                        "val_ce_sample_weighted": 0.6128884508691985
                      }
                    },
                    "selected": {
                      "gradient_l2": 24.715099334716797,
                      "learning_rate": 0.001,
                      "train_acc": 0.7758152173913043,
                      "train_loss": 2.3477097112556984,
                      "val_acc": 0.7790948275862069,
                      "val_ce_original": 0.61412539879481,
                      "val_ce_sample_weighted": 0.6184964981572382
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed15-outer0": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 29.10064640045166,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5721467391304348,
                        "train_loss": 4.07381289786306,
                        "val_acc": 0.5879310344827586,
                        "val_ce_original": 1.017214123805364,
                        "val_ce_sample_weighted": 1.02493662299781
                      },
                      "11-20": {
                        "gradient_l2": 34.056695747375485,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6884510869565219,
                        "train_loss": 3.163123184648053,
                        "val_acc": 0.6747844827586207,
                        "val_ce_original": 0.8455154579877853,
                        "val_ce_sample_weighted": 0.8565963945512115
                      },
                      "21-30": {
                        "gradient_l2": 32.9297592163086,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7195923913043479,
                        "train_loss": 2.8918426799363104,
                        "val_acc": 0.700969827586207,
                        "val_ce_original": 0.7867191449801128,
                        "val_ce_sample_weighted": 0.7991843159856468
                      },
                      "81-90": {
                        "gradient_l2": 25.588340759277344,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7782065217391304,
                        "train_loss": 2.3078793422929174,
                        "val_acc": 0.7392241379310345,
                        "val_ce_original": 0.6956430376569431,
                        "val_ce_sample_weighted": 0.7110286129445865
                      },
                      "91-100": {
                        "gradient_l2": 25.290993309020998,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7858152173913044,
                        "train_loss": 2.2510964611480975,
                        "val_acc": 0.7392241379310345,
                        "val_ce_original": 0.6972310948371887,
                        "val_ce_sample_weighted": 0.7138237097140017
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.847063064575195,
                      "learning_rate": 0.001,
                      "train_acc": 0.7763586956521739,
                      "train_loss": 2.3681742363962632,
                      "val_acc": 0.7478448275862069,
                      "val_ce_original": 0.700692884127299,
                      "val_ce_sample_weighted": 0.7154323756694794
                    },
                    "selected_epoch": 71,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed15-outer1": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 26.859259033203124,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5856250000000001,
                        "train_loss": 3.978063069540879,
                        "val_acc": 0.6102370689655172,
                        "val_ce_original": 0.9875236650307972,
                        "val_ce_sample_weighted": 0.9945674528335703
                      },
                      "11-20": {
                        "gradient_l2": 29.367427253723143,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7078260869565217,
                        "train_loss": 3.003342750154693,
                        "val_acc": 0.7085129310344829,
                        "val_ce_original": 0.7904328616460164,
                        "val_ce_sample_weighted": 0.8015198721967896
                      },
                      "21-30": {
                        "gradient_l2": 30.55959758758545,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7370380434782609,
                        "train_loss": 2.7275549750903556,
                        "val_acc": 0.7331896551724137,
                        "val_ce_original": 0.7267499411106111,
                        "val_ce_sample_weighted": 0.7396300339493258
                      },
                      "81-90": {
                        "gradient_l2": 25.505179023742677,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7967391304347826,
                        "train_loss": 2.1432830150785116,
                        "val_acc": 0.7752155172413793,
                        "val_ce_original": 0.6375405980149903,
                        "val_ce_sample_weighted": 0.6523460012571565
                      },
                      "91-100": {
                        "gradient_l2": 25.800845909118653,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.803125,
                        "train_loss": 2.0925409275909947,
                        "val_acc": 0.774353448275862,
                        "val_ce_original": 0.6333369303743044,
                        "val_ce_sample_weighted": 0.6482144833124917
                      }
                    },
                    "selected": {
                      "gradient_l2": 22.67995262145996,
                      "learning_rate": 0.001,
                      "train_acc": 0.8157608695652174,
                      "train_loss": 2.045101465850041,
                      "val_acc": 0.7855603448275862,
                      "val_ce_original": 0.6203799625237783,
                      "val_ce_sample_weighted": 0.6343534033873985
                    },
                    "selected_epoch": 98,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed15-outer2": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 27.083984756469725,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5546739130434782,
                        "train_loss": 4.192901322348365,
                        "val_acc": 0.5728448275862069,
                        "val_ce_original": 1.0485350255171457,
                        "val_ce_sample_weighted": 1.0562781471630622
                      },
                      "11-20": {
                        "gradient_l2": 32.70003871917724,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6741576086956522,
                        "train_loss": 3.282363715665094,
                        "val_acc": 0.6648706896551724,
                        "val_ce_original": 0.8721496323744455,
                        "val_ce_sample_weighted": 0.8825564236476502
                      },
                      "21-30": {
                        "gradient_l2": 30.761998176574707,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7049456521739131,
                        "train_loss": 2.9939191746300664,
                        "val_acc": 0.69375,
                        "val_ce_original": 0.8042211097478867,
                        "val_ce_sample_weighted": 0.8181733451012907
                      },
                      "81-90": {
                        "gradient_l2": 27.949472999572755,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.770733695652174,
                        "train_loss": 2.3993703626353162,
                        "val_acc": 0.7254310344827586,
                        "val_ce_original": 0.7157423390944799,
                        "val_ce_sample_weighted": 0.734918389032627
                      },
                      "91-100": {
                        "gradient_l2": 26.665439987182616,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7716576086956523,
                        "train_loss": 2.3465544638962585,
                        "val_acc": 0.7289870689655172,
                        "val_ce_original": 0.7153410145640373,
                        "val_ce_sample_weighted": 0.7340063920822637
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.166526794433594,
                      "learning_rate": 0.001,
                      "train_acc": 0.7635869565217391,
                      "train_loss": 2.419287120473796,
                      "val_acc": 0.7435344827586207,
                      "val_ce_original": 0.6918643295764924,
                      "val_ce_sample_weighted": 0.7106212860551374
                    },
                    "selected_epoch": 81,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed15-outer3": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 28.437339210510252,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5837228260869566,
                        "train_loss": 4.013098694127182,
                        "val_acc": 0.6023706896551724,
                        "val_ce_original": 0.9998828514417012,
                        "val_ce_sample_weighted": 1.0070108317095658
                      },
                      "11-20": {
                        "gradient_l2": 32.017545509338376,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7033152173913043,
                        "train_loss": 3.068390533430823,
                        "val_acc": 0.6890086206896552,
                        "val_ce_original": 0.8117826199531555,
                        "val_ce_sample_weighted": 0.8225392302562451
                      },
                      "21-30": {
                        "gradient_l2": 29.487512397766114,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7339945652173913,
                        "train_loss": 2.778005368339604,
                        "val_acc": 0.713146551724138,
                        "val_ce_original": 0.7513016925255457,
                        "val_ce_sample_weighted": 0.7639539030091516
                      },
                      "81-90": {
                        "gradient_l2": 27.206073379516603,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7885054347826086,
                        "train_loss": 2.234597947474184,
                        "val_acc": 0.7456896551724139,
                        "val_ce_original": 0.6778118043144543,
                        "val_ce_sample_weighted": 0.6927638584683682
                      },
                      "91-100": {
                        "gradient_l2": 26.43812370300293,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7947282608695652,
                        "train_loss": 2.1727859386082353,
                        "val_acc": 0.75,
                        "val_ce_original": 0.6665155183275541,
                        "val_ce_sample_weighted": 0.6816454319604512
                      }
                    },
                    "selected": {
                      "gradient_l2": 28.621355056762695,
                      "learning_rate": 0.001,
                      "train_acc": 0.8,
                      "train_loss": 2.161542436172222,
                      "val_acc": 0.759698275862069,
                      "val_ce_original": 0.6540253261725107,
                      "val_ce_sample_weighted": 0.6703761846854769
                    },
                    "selected_epoch": 100,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed15-outer4": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 30.328822326660156,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5716032608695653,
                        "train_loss": 4.058657208393359,
                        "val_acc": 0.5822198275862069,
                        "val_ce_original": 1.0254952204227448,
                        "val_ce_sample_weighted": 1.0343100545735195
                      },
                      "11-20": {
                        "gradient_l2": 31.85742950439453,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.694945652173913,
                        "train_loss": 3.0970133629338497,
                        "val_acc": 0.674676724137931,
                        "val_ce_original": 0.8467106127738953,
                        "val_ce_sample_weighted": 0.856547663746209
                      },
                      "21-30": {
                        "gradient_l2": 31.54378604888916,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7300271739130436,
                        "train_loss": 2.813803884900849,
                        "val_acc": 0.7033405172413792,
                        "val_ce_original": 0.7737178812424341,
                        "val_ce_sample_weighted": 0.7852931597109499
                      },
                      "81-90": {
                        "gradient_l2": 28.31967697143555,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7901630434782609,
                        "train_loss": 2.2052028236718018,
                        "val_acc": 0.7420258620689655,
                        "val_ce_original": 0.6859190836548805,
                        "val_ce_sample_weighted": 0.7018623913670409
                      },
                      "91-100": {
                        "gradient_l2": 24.92906799316406,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7948641304347825,
                        "train_loss": 2.144908209710286,
                        "val_acc": 0.7482758620689655,
                        "val_ce_original": 0.6822425017754237,
                        "val_ce_sample_weighted": 0.6989511818721377
                      }
                    },
                    "selected": {
                      "gradient_l2": 21.958534240722656,
                      "learning_rate": 0.001,
                      "train_acc": 0.7967391304347826,
                      "train_loss": 2.1348859380031455,
                      "val_acc": 0.7650862068965517,
                      "val_ce_original": 0.6607958575089773,
                      "val_ce_sample_weighted": 0.6787587465911076
                    },
                    "selected_epoch": 100,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed15-outer5": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 28.20921459197998,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5742934782608695,
                        "train_loss": 4.060823948218905,
                        "val_acc": 0.5939655172413794,
                        "val_ce_original": 0.9885207970937093,
                        "val_ce_sample_weighted": 0.9933589088505712
                      },
                      "11-20": {
                        "gradient_l2": 31.711448097229002,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6961141304347827,
                        "train_loss": 3.1056893340472516,
                        "val_acc": 0.6964439655172414,
                        "val_ce_original": 0.7804093905289967,
                        "val_ce_sample_weighted": 0.7861414749046853
                      },
                      "21-30": {
                        "gradient_l2": 32.37976970672607,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7314673913043478,
                        "train_loss": 2.780616793961361,
                        "val_acc": 0.7238146551724138,
                        "val_ce_original": 0.6992818816502888,
                        "val_ce_sample_weighted": 0.7082854659392916
                      },
                      "81-90": {
                        "gradient_l2": 29.49269618988037,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7969021739130435,
                        "train_loss": 2.165719187054141,
                        "val_acc": 0.7620689655172413,
                        "val_ce_original": 0.5881610545516013,
                        "val_ce_sample_weighted": 0.599563840699607
                      },
                      "91-100": {
                        "gradient_l2": 24.635370826721193,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7974184782608695,
                        "train_loss": 2.1222923934459685,
                        "val_acc": 0.7676724137931035,
                        "val_ce_original": 0.5812423568964006,
                        "val_ce_sample_weighted": 0.5916896946471313
                      }
                    },
                    "selected": {
                      "gradient_l2": 29.004716873168945,
                      "learning_rate": 0.001,
                      "train_acc": 0.7934782608695652,
                      "train_loss": 2.1578993057382516,
                      "val_acc": 0.7769396551724138,
                      "val_ce_original": 0.5659489691257477,
                      "val_ce_sample_weighted": 0.5743820245923668
                    },
                    "selected_epoch": 90,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed15-outer6": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 26.318962860107423,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.559320652173913,
                        "train_loss": 4.153425929053077,
                        "val_acc": 0.5845905172413793,
                        "val_ce_original": 1.0222084403038025,
                        "val_ce_sample_weighted": 1.030442696398702
                      },
                      "11-20": {
                        "gradient_l2": 29.013633155822752,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6841304347826087,
                        "train_loss": 3.2255880680577507,
                        "val_acc": 0.6768318965517242,
                        "val_ce_original": 0.8507767826318741,
                        "val_ce_sample_weighted": 0.8620270958234524
                      },
                      "21-30": {
                        "gradient_l2": 29.507416343688966,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7144021739130435,
                        "train_loss": 2.9356310088059,
                        "val_acc": 0.7012931034482758,
                        "val_ce_original": 0.7919735403855641,
                        "val_ce_sample_weighted": 0.8023992862167029
                      },
                      "81-90": {
                        "gradient_l2": 24.956011390686037,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7779076086956522,
                        "train_loss": 2.3471446454524996,
                        "val_acc": 0.7393318965517242,
                        "val_ce_original": 0.7019763265053431,
                        "val_ce_sample_weighted": 0.7153246622661065
                      },
                      "91-100": {
                        "gradient_l2": 25.809910392761232,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7792119565217391,
                        "train_loss": 2.313798250001052,
                        "val_acc": 0.7399784482758621,
                        "val_ce_original": 0.6955455804864566,
                        "val_ce_sample_weighted": 0.7090975107303981
                      }
                    },
                    "selected": {
                      "gradient_l2": 19.48018455505371,
                      "learning_rate": 0.001,
                      "train_acc": 0.783695652173913,
                      "train_loss": 2.328774080194276,
                      "val_acc": 0.7532327586206896,
                      "val_ce_original": 0.678796645005544,
                      "val_ce_sample_weighted": 0.6938909836884203
                    },
                    "selected_epoch": 86,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed15-outer7": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 27.614602470397948,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5658967391304348,
                        "train_loss": 4.12432319583564,
                        "val_acc": 0.5898706896551724,
                        "val_ce_original": 1.014231040875117,
                        "val_ce_sample_weighted": 1.02195511193111
                      },
                      "11-20": {
                        "gradient_l2": 28.43128032684326,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6789130434782609,
                        "train_loss": 3.2404748275362207,
                        "val_acc": 0.674676724137931,
                        "val_ce_original": 0.8620305295785269,
                        "val_ce_sample_weighted": 0.8708257654617573
                      },
                      "21-30": {
                        "gradient_l2": 27.839594078063964,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7153804347826088,
                        "train_loss": 2.9447489648029714,
                        "val_acc": 0.6959051724137931,
                        "val_ce_original": 0.8067912040154139,
                        "val_ce_sample_weighted": 0.8164644917537427
                      },
                      "81-90": {
                        "gradient_l2": 25.661999130249022,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7773369565217391,
                        "train_loss": 2.347841170327417,
                        "val_acc": 0.725,
                        "val_ce_original": 0.7130087552467982,
                        "val_ce_sample_weighted": 0.7280883410881305
                      },
                      "91-100": {
                        "gradient_l2": 25.518026924133302,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7778804347826087,
                        "train_loss": 2.3376959500641656,
                        "val_acc": 0.727478448275862,
                        "val_ce_original": 0.7097216815749804,
                        "val_ce_sample_weighted": 0.7245825445343709
                      }
                    },
                    "selected": {
                      "gradient_l2": 20.14906120300293,
                      "learning_rate": 0.001,
                      "train_acc": 0.7752717391304348,
                      "train_loss": 2.3476893429098458,
                      "val_acc": 0.7359913793103449,
                      "val_ce_original": 0.6956745505332946,
                      "val_ce_sample_weighted": 0.7112581966252163
                    },
                    "selected_epoch": 95,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  },
                  "fit-S-BNCI2014001-seed15-outer8": {
                    "by_window": {
                      "1-10": {
                        "gradient_l2": 30.42601490020752,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.5637500000000001,
                        "train_loss": 4.115069040758856,
                        "val_acc": 0.5883620689655171,
                        "val_ce_original": 1.0259502232074735,
                        "val_ce_sample_weighted": 1.02662683910337
                      },
                      "11-20": {
                        "gradient_l2": 29.274130630493165,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.6856521739130435,
                        "train_loss": 3.1782432839788237,
                        "val_acc": 0.6734913793103448,
                        "val_ce_original": 0.85314595023791,
                        "val_ce_sample_weighted": 0.8539984503696705
                      },
                      "21-30": {
                        "gradient_l2": 28.949472618103027,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7167934782608695,
                        "train_loss": 2.902656537499921,
                        "val_acc": 0.6880387931034482,
                        "val_ce_original": 0.8051091130574545,
                        "val_ce_sample_weighted": 0.805198905591307
                      },
                      "81-90": {
                        "gradient_l2": 26.93155632019043,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7783423913043478,
                        "train_loss": 2.3090291413767585,
                        "val_acc": 0.7211206896551723,
                        "val_ce_original": 0.7203563447793324,
                        "val_ce_sample_weighted": 0.7195191841700981
                      },
                      "91-100": {
                        "gradient_l2": 23.361883449554444,
                        "learning_rate": 0.0010000000000000002,
                        "train_acc": 0.7820108695652175,
                        "train_loss": 2.265734832040195,
                        "val_acc": 0.7290948275862069,
                        "val_ce_original": 0.7201760733127595,
                        "val_ce_sample_weighted": 0.7199693747635545
                      }
                    },
                    "selected": {
                      "gradient_l2": 23.690330505371094,
                      "learning_rate": 0.001,
                      "train_acc": 0.7785326086956522,
                      "train_loss": 2.3317379006024064,
                      "val_acc": 0.740301724137931,
                      "val_ce_original": 0.7279866596062978,
                      "val_ce_sample_weighted": 0.730826340872666
                    },
                    "selected_epoch": 91,
                    "spikes": {
                      "train_loss": [],
                      "val_ce_original": []
                    }
                  }
                }
              },
              "disposition": "STOP_CROSS_GROUP_COST",
              "fold_metrics": {
                "seed14-outer0": {
                  "A": {
                    "brier": 0.49358355275792803,
                    "confusion": [
                      [
                        75,
                        19,
                        38,
                        12
                      ],
                      [
                        29,
                        95,
                        16,
                        4
                      ],
                      [
                        1,
                        7,
                        113,
                        23
                      ],
                      [
                        6,
                        3,
                        46,
                        89
                      ]
                    ],
                    "correct": 372,
                    "counts": [
                      111,
                      124,
                      213,
                      128
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 9.20138888888889,
                      "cross_errors_saved": -87,
                      "feet_tongue_direct": 74.65277777777777,
                      "foot_tongue_auc": 84.51485339506173,
                      "group_accuracy": 84.89583333333333,
                      "group_errors": 87,
                      "hand_auc": 83.3815586419753,
                      "hand_pred_pct": 40.798611111111114,
                      "hand_to_other": 70,
                      "left_hits": 75,
                      "nll_group": 0.3799839220457627,
                      "nll_within": 0.5666200251419168,
                      "other_to_hand": 17,
                      "right_hits": 95,
                      "true_hand_direct": 73.95833333333333,
                      "within_auc": 83.94820601851852,
                      "within_blocked": 56,
                      "within_correct": 428,
                      "within_errors_saved": -117
                    },
                    "macro_f1_pct": 64.61638759981605,
                    "minimum_count_errors": 69,
                    "nll": 0.9466039471876795,
                    "pairwise_auc": {
                      "0-1": 0.8338155864197531,
                      "0-2": 0.9353780864197531,
                      "0-3": 0.9349440586419753,
                      "1-2": 0.9494116512345679,
                      "1-3": 0.9660493827160493,
                      "2-3": 0.8451485339506173
                    },
                    "recall_pct": {
                      "0": 52.083333333333336,
                      "1": 65.97222222222223,
                      "2": 78.47222222222223,
                      "3": 61.80555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.5224988075046212,
                    "confusion": [
                      [
                        76,
                        17,
                        40,
                        11
                      ],
                      [
                        29,
                        95,
                        13,
                        7
                      ],
                      [
                        4,
                        8,
                        110,
                        22
                      ],
                      [
                        7,
                        4,
                        54,
                        79
                      ]
                    ],
                    "correct": 360,
                    "counts": [
                      116,
                      124,
                      217,
                      119
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 8.333333333333334,
                      "cross_errors_saved": -94,
                      "feet_tongue_direct": 71.52777777777777,
                      "foot_tongue_auc": 81.37538580246914,
                      "group_accuracy": 83.68055555555556,
                      "group_errors": 94,
                      "hand_auc": 83.10185185185185,
                      "hand_pred_pct": 41.666666666666664,
                      "hand_to_other": 71,
                      "left_hits": 76,
                      "nll_group": 0.3759641117156879,
                      "nll_within": 0.6426460262210757,
                      "other_to_hand": 23,
                      "right_hits": 95,
                      "true_hand_direct": 74.30555555555556,
                      "within_auc": 82.2386188271605,
                      "within_blocked": 60,
                      "within_correct": 420,
                      "within_errors_saved": -122
                    },
                    "macro_f1_pct": 62.59373368295555,
                    "minimum_count_errors": 73,
                    "nll": 1.0186101379367638,
                    "pairwise_auc": {
                      "0-1": 0.8310185185185185,
                      "0-2": 0.9262152777777778,
                      "0-3": 0.9239969135802469,
                      "1-2": 0.9481095679012346,
                      "1-3": 0.9488811728395061,
                      "2-3": 0.8137538580246914
                    },
                    "recall_pct": {
                      "0": 52.77777777777778,
                      "1": 65.97222222222223,
                      "2": 76.38888888888889,
                      "3": 54.861111111111114
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "G": {
                    "brier": 0.5202005468835202,
                    "confusion": [
                      [
                        71,
                        24,
                        38,
                        11
                      ],
                      [
                        22,
                        106,
                        7,
                        9
                      ],
                      [
                        8,
                        17,
                        103,
                        16
                      ],
                      [
                        8,
                        7,
                        55,
                        74
                      ]
                    ],
                    "correct": 354,
                    "counts": [
                      109,
                      154,
                      203,
                      110
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.340277777777778,
                      "cross_errors_saved": -105,
                      "feet_tongue_direct": 71.52777777777777,
                      "foot_tongue_auc": 82.14699074074075,
                      "group_accuracy": 81.77083333333333,
                      "group_errors": 105,
                      "hand_auc": 83.29957561728395,
                      "hand_pred_pct": 45.65972222222222,
                      "hand_to_other": 65,
                      "left_hits": 71,
                      "nll_group": 0.3570476412092417,
                      "nll_within": 0.6443924733560511,
                      "other_to_hand": 40,
                      "right_hits": 106,
                      "true_hand_direct": 73.95833333333333,
                      "within_auc": 82.72328317901234,
                      "within_blocked": 65,
                      "within_correct": 419,
                      "within_errors_saved": -117
                    },
                    "macro_f1_pct": 61.22528314562462,
                    "minimum_count_errors": 69,
                    "nll": 1.0014401145652927,
                    "pairwise_auc": {
                      "0-1": 0.8329957561728395,
                      "0-2": 0.9216820987654321,
                      "0-3": 0.9291087962962963,
                      "1-2": 0.9498456790123457,
                      "1-3": 0.9385609567901234,
                      "2-3": 0.8214699074074074
                    },
                    "recall_pct": {
                      "0": 49.30555555555556,
                      "1": 73.61111111111111,
                      "2": 71.52777777777777,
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
                    "brier": 0.5149445817899017,
                    "confusion": [
                      [
                        91,
                        11,
                        31,
                        11
                      ],
                      [
                        39,
                        81,
                        15,
                        9
                      ],
                      [
                        9,
                        7,
                        102,
                        26
                      ],
                      [
                        8,
                        1,
                        48,
                        87
                      ]
                    ],
                    "correct": 361,
                    "counts": [
                      147,
                      100,
                      196,
                      133
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 7.118055555555555,
                      "cross_errors_saved": -91,
                      "feet_tongue_direct": 72.22222222222223,
                      "foot_tongue_auc": 77.36786265432099,
                      "group_accuracy": 84.20138888888889,
                      "group_errors": 91,
                      "hand_auc": 83.984375,
                      "hand_pred_pct": 42.88194444444444,
                      "hand_to_other": 66,
                      "left_hits": 91,
                      "nll_group": 0.34662654501511775,
                      "nll_within": 0.5883959436607625,
                      "other_to_hand": 25,
                      "right_hits": 81,
                      "true_hand_direct": 74.30555555555556,
                      "within_auc": 80.6761188271605,
                      "within_blocked": 61,
                      "within_correct": 422,
                      "within_errors_saved": -124
                    },
                    "macro_f1_pct": 62.9380706064864,
                    "minimum_count_errors": 55,
                    "nll": 0.9350224886758802,
                    "pairwise_auc": {
                      "0-1": 0.83984375,
                      "0-2": 0.9358121141975309,
                      "0-3": 0.9272762345679012,
                      "1-2": 0.9485435956790124,
                      "1-3": 0.9682195216049383,
                      "2-3": 0.7736786265432098
                    },
                    "recall_pct": {
                      "0": 63.19444444444444,
                      "1": 56.25,
                      "2": 70.83333333333333,
                      "3": 60.416666666666664
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.5294846242569929,
                    "confusion": [
                      [
                        75,
                        15,
                        42,
                        12
                      ],
                      [
                        29,
                        92,
                        15,
                        8
                      ],
                      [
                        4,
                        8,
                        110,
                        22
                      ],
                      [
                        6,
                        4,
                        54,
                        80
                      ]
                    ],
                    "correct": 357,
                    "counts": [
                      114,
                      119,
                      221,
                      122
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 9.54861111111111,
                      "cross_errors_saved": -99,
                      "feet_tongue_direct": 71.52777777777777,
                      "foot_tongue_auc": 81.37538580246914,
                      "group_accuracy": 82.8125,
                      "group_errors": 99,
                      "hand_auc": 83.10185185185185,
                      "hand_pred_pct": 40.451388888888886,
                      "hand_to_other": 77,
                      "left_hits": 75,
                      "nll_group": 0.38841784478702684,
                      "nll_within": 0.6426460262210756,
                      "other_to_hand": 22,
                      "right_hits": 92,
                      "true_hand_direct": 74.30555555555556,
                      "within_auc": 82.2386188271605,
                      "within_blocked": 63,
                      "within_correct": 420,
                      "within_errors_saved": -120
                    },
                    "macro_f1_pct": 62.13146515315551,
                    "minimum_count_errors": 77,
                    "nll": 1.0310638710081028,
                    "pairwise_auc": {
                      "0-1": 0.8310185185185185,
                      "0-2": 0.9262152777777778,
                      "0-3": 0.9239969135802469,
                      "1-2": 0.9481095679012346,
                      "1-3": 0.9488811728395061,
                      "2-3": 0.8137538580246914
                    },
                    "recall_pct": {
                      "0": 52.083333333333336,
                      "1": 63.888888888888886,
                      "2": 76.38888888888889,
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
                "seed14-outer1": {
                  "A": {
                    "brier": 0.6126707109978162,
                    "confusion": [
                      [
                        52,
                        8,
                        50,
                        34
                      ],
                      [
                        12,
                        60,
                        41,
                        31
                      ],
                      [
                        9,
                        8,
                        101,
                        26
                      ],
                      [
                        8,
                        20,
                        25,
                        91
                      ]
                    ],
                    "correct": 304,
                    "counts": [
                      81,
                      96,
                      217,
                      182
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 19.270833333333332,
                      "cross_errors_saved": -201,
                      "feet_tongue_direct": 77.08333333333333,
                      "foot_tongue_auc": 86.37635030864197,
                      "group_accuracy": 65.10416666666667,
                      "group_errors": 201,
                      "hand_auc": 84.28337191358025,
                      "hand_pred_pct": 30.729166666666668,
                      "hand_to_other": 156,
                      "left_hits": 52,
                      "nll_group": 0.6591405035490416,
                      "nll_within": 0.48148653443099004,
                      "other_to_hand": 45,
                      "right_hits": 60,
                      "true_hand_direct": 78.81944444444444,
                      "within_auc": 85.32986111111111,
                      "within_blocked": 145,
                      "within_correct": 449,
                      "within_errors_saved": -71
                    },
                    "macro_f1_pct": 52.001530437869505,
                    "minimum_count_errors": 111,
                    "nll": 1.1406270379800316,
                    "pairwise_auc": {
                      "0-1": 0.8428337191358025,
                      "0-2": 0.7848186728395061,
                      "0-3": 0.8505015432098766,
                      "1-2": 0.841772762345679,
                      "1-3": 0.7827449845679012,
                      "2-3": 0.8637635030864198
                    },
                    "recall_pct": {
                      "0": 36.111111111111114,
                      "1": 41.666666666666664,
                      "2": 70.13888888888889,
                      "3": 63.19444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.6256475262241038,
                    "confusion": [
                      [
                        54,
                        24,
                        56,
                        10
                      ],
                      [
                        8,
                        83,
                        43,
                        10
                      ],
                      [
                        13,
                        13,
                        109,
                        9
                      ],
                      [
                        13,
                        56,
                        25,
                        50
                      ]
                    ],
                    "correct": 296,
                    "counts": [
                      88,
                      176,
                      233,
                      79
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.166666666666667,
                      "cross_errors_saved": -214,
                      "feet_tongue_direct": 77.08333333333333,
                      "foot_tongue_auc": 88.0835262345679,
                      "group_accuracy": 62.84722222222222,
                      "group_errors": 214,
                      "hand_auc": 85.94714506172839,
                      "hand_pred_pct": 45.833333333333336,
                      "hand_to_other": 119,
                      "left_hits": 54,
                      "nll_group": 0.6706197988796875,
                      "nll_within": 0.4877520256561377,
                      "other_to_hand": 95,
                      "right_hits": 83,
                      "true_hand_direct": 78.125,
                      "within_auc": 87.01533564814815,
                      "within_blocked": 151,
                      "within_correct": 447,
                      "within_errors_saved": -66
                    },
                    "macro_f1_pct": 50.27367678807199,
                    "minimum_count_errors": 121,
                    "nll": 1.158371824535825,
                    "pairwise_auc": {
                      "0-1": 0.8594714506172839,
                      "0-2": 0.7599826388888888,
                      "0-3": 0.8428819444444444,
                      "1-2": 0.8644386574074074,
                      "1-3": 0.7782118055555556,
                      "2-3": 0.880835262345679
                    },
                    "recall_pct": {
                      "0": 37.5,
                      "1": 57.638888888888886,
                      "2": 75.69444444444444,
                      "3": 34.72222222222222
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "G": {
                    "brier": 0.6398009076175499,
                    "confusion": [
                      [
                        35,
                        15,
                        68,
                        26
                      ],
                      [
                        6,
                        65,
                        50,
                        23
                      ],
                      [
                        6,
                        8,
                        117,
                        13
                      ],
                      [
                        8,
                        29,
                        35,
                        72
                      ]
                    ],
                    "correct": 289,
                    "counts": [
                      55,
                      117,
                      270,
                      134
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 20.13888888888889,
                      "cross_errors_saved": -218,
                      "feet_tongue_direct": 76.73611111111111,
                      "foot_tongue_auc": 88.59953703703704,
                      "group_accuracy": 62.15277777777778,
                      "group_errors": 218,
                      "hand_auc": 86.42457561728395,
                      "hand_pred_pct": 29.86111111111111,
                      "hand_to_other": 167,
                      "left_hits": 35,
                      "nll_group": 0.7064209045327298,
                      "nll_within": 0.48245049598971246,
                      "other_to_hand": 51,
                      "right_hits": 65,
                      "true_hand_direct": 78.47222222222223,
                      "within_auc": 87.5120563271605,
                      "within_blocked": 158,
                      "within_correct": 447,
                      "within_errors_saved": -69
                    },
                    "macro_f1_pct": 48.326152199318194,
                    "minimum_count_errors": 126,
                    "nll": 1.188871400522442,
                    "pairwise_auc": {
                      "0-1": 0.8642457561728395,
                      "0-2": 0.7813946759259259,
                      "0-3": 0.8618827160493827,
                      "1-2": 0.8455343364197531,
                      "1-3": 0.7869888117283951,
                      "2-3": 0.8859953703703703
                    },
                    "recall_pct": {
                      "0": 24.305555555555557,
                      "1": 45.138888888888886,
                      "2": 81.25,
                      "3": 50.0
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.6439842486836088,
                    "confusion": [
                      [
                        41,
                        33,
                        43,
                        27
                      ],
                      [
                        9,
                        79,
                        35,
                        21
                      ],
                      [
                        7,
                        19,
                        93,
                        25
                      ],
                      [
                        9,
                        45,
                        20,
                        70
                      ]
                    ],
                    "correct": 283,
                    "counts": [
                      66,
                      176,
                      191,
                      143
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 7.986111111111111,
                      "cross_errors_saved": -206,
                      "feet_tongue_direct": 75.0,
                      "foot_tongue_auc": 83.92650462962963,
                      "group_accuracy": 64.23611111111111,
                      "group_errors": 206,
                      "hand_auc": 76.40817901234568,
                      "hand_pred_pct": 42.013888888888886,
                      "hand_to_other": 126,
                      "left_hits": 41,
                      "nll_group": 0.6492155521753061,
                      "nll_within": 0.5581243890986008,
                      "other_to_hand": 80,
                      "right_hits": 79,
                      "true_hand_direct": 70.13888888888889,
                      "within_auc": 80.16734182098766,
                      "within_blocked": 135,
                      "within_correct": 418,
                      "within_errors_saved": -87
                    },
                    "macro_f1_pct": 48.18137372804965,
                    "minimum_count_errors": 79,
                    "nll": 1.2073399412739068,
                    "pairwise_auc": {
                      "0-1": 0.7640817901234568,
                      "0-2": 0.7689043209876543,
                      "0-3": 0.7826967592592593,
                      "1-2": 0.8005401234567902,
                      "1-3": 0.7390528549382716,
                      "2-3": 0.8392650462962963
                    },
                    "recall_pct": {
                      "0": 28.47222222222222,
                      "1": 54.861111111111114,
                      "2": 64.58333333333333,
                      "3": 48.611111111111114
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.6459873107803102,
                    "confusion": [
                      [
                        38,
                        16,
                        71,
                        19
                      ],
                      [
                        5,
                        66,
                        55,
                        18
                      ],
                      [
                        6,
                        5,
                        120,
                        13
                      ],
                      [
                        7,
                        31,
                        36,
                        70
                      ]
                    ],
                    "correct": 294,
                    "counts": [
                      56,
                      118,
                      282,
                      120
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 19.791666666666668,
                      "cross_errors_saved": -212,
                      "feet_tongue_direct": 77.08333333333333,
                      "foot_tongue_auc": 88.0835262345679,
                      "group_accuracy": 63.19444444444444,
                      "group_errors": 212,
                      "hand_auc": 85.94714506172839,
                      "hand_pred_pct": 30.208333333333332,
                      "hand_to_other": 163,
                      "left_hits": 38,
                      "nll_group": 0.7083984921807466,
                      "nll_within": 0.48775202565613757,
                      "other_to_hand": 49,
                      "right_hits": 66,
                      "true_hand_direct": 78.125,
                      "within_auc": 87.01533564814815,
                      "within_blocked": 153,
                      "within_correct": 447,
                      "within_errors_saved": -70
                    },
                    "macro_f1_pct": 49.43750264715752,
                    "minimum_count_errors": 138,
                    "nll": 1.1961505178368843,
                    "pairwise_auc": {
                      "0-1": 0.8594714506172839,
                      "0-2": 0.7599826388888888,
                      "0-3": 0.8428819444444444,
                      "1-2": 0.8644386574074074,
                      "1-3": 0.7782118055555556,
                      "2-3": 0.880835262345679
                    },
                    "recall_pct": {
                      "0": 26.38888888888889,
                      "1": 45.833333333333336,
                      "2": 83.33333333333333,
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
                "seed14-outer2": {
                  "A": {
                    "brier": 0.31335201384932393,
                    "confusion": [
                      [
                        111,
                        7,
                        19,
                        7
                      ],
                      [
                        15,
                        86,
                        34,
                        9
                      ],
                      [
                        5,
                        4,
                        129,
                        6
                      ],
                      [
                        8,
                        9,
                        11,
                        116
                      ]
                    ],
                    "correct": 442,
                    "counts": [
                      139,
                      106,
                      193,
                      138
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 7.465277777777778,
                      "cross_errors_saved": -95,
                      "feet_tongue_direct": 92.36111111111111,
                      "foot_tongue_auc": 97.96971450617283,
                      "group_accuracy": 83.50694444444444,
                      "group_errors": 95,
                      "hand_auc": 95.07619598765432,
                      "hand_pred_pct": 42.53472222222222,
                      "hand_to_other": 69,
                      "left_hits": 111,
                      "nll_group": 0.35287659163281365,
                      "nll_within": 0.24182558493907147,
                      "other_to_hand": 26,
                      "right_hits": 86,
                      "true_hand_direct": 87.15277777777777,
                      "within_auc": 96.52295524691358,
                      "within_blocked": 75,
                      "within_correct": 517,
                      "within_errors_saved": -39
                    },
                    "macro_f1_pct": 76.51814918239043,
                    "minimum_count_errors": 49,
                    "nll": 0.5947021765718851,
                    "pairwise_auc": {
                      "0-1": 0.9507619598765432,
                      "0-2": 0.9758391203703703,
                      "0-3": 0.9758391203703703,
                      "1-2": 0.9607445987654321,
                      "1-3": 0.9686535493827161,
                      "2-3": 0.9796971450617284
                    },
                    "recall_pct": {
                      "0": 77.08333333333333,
                      "1": 59.72222222222222,
                      "2": 89.58333333333333,
                      "3": 80.55555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.31391305043268,
                    "confusion": [
                      [
                        95,
                        21,
                        22,
                        6
                      ],
                      [
                        9,
                        107,
                        24,
                        4
                      ],
                      [
                        3,
                        12,
                        124,
                        5
                      ],
                      [
                        6,
                        14,
                        10,
                        114
                      ]
                    ],
                    "correct": 440,
                    "counts": [
                      113,
                      154,
                      180,
                      129
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.6458333333333335,
                      "cross_errors_saved": -91,
                      "feet_tongue_direct": 92.70833333333333,
                      "foot_tongue_auc": 98.09510030864197,
                      "group_accuracy": 84.20138888888889,
                      "group_errors": 91,
                      "hand_auc": 94.66628086419753,
                      "hand_pred_pct": 46.354166666666664,
                      "hand_to_other": 56,
                      "left_hits": 95,
                      "nll_group": 0.3530831286712479,
                      "nll_within": 0.2428893703409203,
                      "other_to_hand": 35,
                      "right_hits": 107,
                      "true_hand_direct": 86.45833333333333,
                      "within_auc": 96.38069058641975,
                      "within_blocked": 76,
                      "within_correct": 516,
                      "within_errors_saved": -45
                    },
                    "macro_f1_pct": 76.45043375485841,
                    "minimum_count_errors": 46,
                    "nll": 0.5959724990121683,
                    "pairwise_auc": {
                      "0-1": 0.9466628086419753,
                      "0-2": 0.9714023919753086,
                      "0-3": 0.9736207561728395,
                      "1-2": 0.9540895061728395,
                      "1-3": 0.9712577160493827,
                      "2-3": 0.9809510030864198
                    },
                    "recall_pct": {
                      "0": 65.97222222222223,
                      "1": 74.30555555555556,
                      "2": 86.11111111111111,
                      "3": 79.16666666666667
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "G": {
                    "brier": 0.34620182125076243,
                    "confusion": [
                      [
                        105,
                        4,
                        29,
                        6
                      ],
                      [
                        16,
                        77,
                        42,
                        9
                      ],
                      [
                        4,
                        5,
                        130,
                        5
                      ],
                      [
                        7,
                        9,
                        13,
                        115
                      ]
                    ],
                    "correct": 427,
                    "counts": [
                      132,
                      95,
                      214,
                      135
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 10.590277777777779,
                      "cross_errors_saved": -111,
                      "feet_tongue_direct": 92.70833333333333,
                      "foot_tongue_auc": 98.03722993827161,
                      "group_accuracy": 80.72916666666667,
                      "group_errors": 111,
                      "hand_auc": 94.55054012345678,
                      "hand_pred_pct": 39.40972222222222,
                      "hand_to_other": 86,
                      "left_hits": 105,
                      "nll_group": 0.3869037249023399,
                      "nll_within": 0.2512285628114255,
                      "other_to_hand": 25,
                      "right_hits": 77,
                      "true_hand_direct": 85.76388888888889,
                      "within_auc": 96.2938850308642,
                      "within_blocked": 87,
                      "within_correct": 514,
                      "within_errors_saved": -38
                    },
                    "macro_f1_pct": 73.8962693187348,
                    "minimum_count_errors": 70,
                    "nll": 0.6381322877137653,
                    "pairwise_auc": {
                      "0-1": 0.9455054012345679,
                      "0-2": 0.9691840277777778,
                      "0-3": 0.9787326388888888,
                      "1-2": 0.9427083333333334,
                      "1-3": 0.9628182870370371,
                      "2-3": 0.9803722993827161
                    },
                    "recall_pct": {
                      "0": 72.91666666666667,
                      "1": 53.47222222222222,
                      "2": 90.27777777777777,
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
                    "brier": 0.32845079092999585,
                    "confusion": [
                      [
                        124,
                        7,
                        4,
                        9
                      ],
                      [
                        39,
                        90,
                        12,
                        3
                      ],
                      [
                        19,
                        3,
                        113,
                        9
                      ],
                      [
                        6,
                        5,
                        9,
                        124
                      ]
                    ],
                    "correct": 451,
                    "counts": [
                      188,
                      105,
                      138,
                      145
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.8680555555555556,
                      "cross_errors_saved": -61,
                      "feet_tongue_direct": 91.66666666666667,
                      "foot_tongue_auc": 96.73032407407408,
                      "group_accuracy": 89.40972222222223,
                      "group_errors": 61,
                      "hand_auc": 94.10204475308642,
                      "hand_pred_pct": 50.86805555555556,
                      "hand_to_other": 28,
                      "left_hits": 124,
                      "nll_group": 0.3255917313852781,
                      "nll_within": 0.30479413877872535,
                      "other_to_hand": 33,
                      "right_hits": 90,
                      "true_hand_direct": 81.94444444444444,
                      "within_auc": 95.41618441358025,
                      "within_blocked": 49,
                      "within_correct": 500,
                      "within_errors_saved": -64
                    },
                    "macro_f1_pct": 78.23573614194687,
                    "minimum_count_errors": 45,
                    "nll": 0.6303858701640035,
                    "pairwise_auc": {
                      "0-1": 0.9410204475308642,
                      "0-2": 0.9754050925925926,
                      "0-3": 0.9691840277777778,
                      "1-2": 0.9765625,
                      "1-3": 0.9738136574074074,
                      "2-3": 0.9673032407407407
                    },
                    "recall_pct": {
                      "0": 86.11111111111111,
                      "1": 62.5,
                      "2": 78.47222222222223,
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
                    "brier": 0.3285171523251489,
                    "confusion": [
                      [
                        87,
                        17,
                        31,
                        9
                      ],
                      [
                        8,
                        98,
                        32,
                        6
                      ],
                      [
                        2,
                        8,
                        128,
                        6
                      ],
                      [
                        4,
                        10,
                        10,
                        120
                      ]
                    ],
                    "correct": 433,
                    "counts": [
                      101,
                      133,
                      201,
                      141
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 9.375,
                      "cross_errors_saved": -102,
                      "feet_tongue_direct": 92.70833333333333,
                      "foot_tongue_auc": 98.09510030864197,
                      "group_accuracy": 82.29166666666667,
                      "group_errors": 102,
                      "hand_auc": 94.66628086419753,
                      "hand_pred_pct": 40.625,
                      "hand_to_other": 78,
                      "left_hits": 87,
                      "nll_group": 0.3756948220215557,
                      "nll_within": 0.24288937034092026,
                      "other_to_hand": 24,
                      "right_hits": 98,
                      "true_hand_direct": 86.45833333333333,
                      "within_auc": 96.38069058641975,
                      "within_blocked": 83,
                      "within_correct": 516,
                      "within_errors_saved": -41
                    },
                    "macro_f1_pct": 75.04798894336543,
                    "minimum_count_errors": 57,
                    "nll": 0.618584192362476,
                    "pairwise_auc": {
                      "0-1": 0.9466628086419753,
                      "0-2": 0.9714023919753086,
                      "0-3": 0.9736207561728395,
                      "1-2": 0.9540895061728395,
                      "1-3": 0.9712577160493827,
                      "2-3": 0.9809510030864198
                    },
                    "recall_pct": {
                      "0": 60.416666666666664,
                      "1": 68.05555555555556,
                      "2": 88.88888888888889,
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
                "seed14-outer3": {
                  "A": {
                    "brier": 0.588831439317806,
                    "confusion": [
                      [
                        73,
                        20,
                        51,
                        0
                      ],
                      [
                        23,
                        71,
                        45,
                        5
                      ],
                      [
                        15,
                        22,
                        104,
                        3
                      ],
                      [
                        13,
                        36,
                        37,
                        58
                      ]
                    ],
                    "correct": 306,
                    "counts": [
                      124,
                      149,
                      237,
                      66
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.6041666666666665,
                      "cross_errors_saved": -187,
                      "feet_tongue_direct": 78.47222222222223,
                      "foot_tongue_auc": 90.56712962962963,
                      "group_accuracy": 67.53472222222223,
                      "group_errors": 187,
                      "hand_auc": 85.38290895061728,
                      "hand_pred_pct": 47.395833333333336,
                      "hand_to_other": 101,
                      "left_hits": 73,
                      "nll_group": 0.564492268823192,
                      "nll_within": 0.4909854102259733,
                      "other_to_hand": 86,
                      "right_hits": 71,
                      "true_hand_direct": 79.16666666666667,
                      "within_auc": 87.97501929012346,
                      "within_blocked": 148,
                      "within_correct": 454,
                      "within_errors_saved": -83
                    },
                    "macro_f1_pct": 53.19326171348443,
                    "minimum_count_errors": 98,
                    "nll": 1.0554776790491653,
                    "pairwise_auc": {
                      "0-1": 0.8538290895061729,
                      "0-2": 0.8523341049382716,
                      "0-3": 0.9392843364197531,
                      "1-2": 0.8247492283950617,
                      "1-3": 0.8815586419753086,
                      "2-3": 0.9056712962962963
                    },
                    "recall_pct": {
                      "0": 50.69444444444444,
                      "1": 49.30555555555556,
                      "2": 72.22222222222223,
                      "3": 40.27777777777778
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.6276646794434113,
                    "confusion": [
                      [
                        107,
                        13,
                        24,
                        0
                      ],
                      [
                        49,
                        55,
                        38,
                        2
                      ],
                      [
                        35,
                        16,
                        90,
                        3
                      ],
                      [
                        50,
                        29,
                        32,
                        33
                      ]
                    ],
                    "correct": 285,
                    "counts": [
                      241,
                      113,
                      184,
                      38
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 11.458333333333334,
                      "cross_errors_saved": -194,
                      "feet_tongue_direct": 73.61111111111111,
                      "foot_tongue_auc": 90.65875771604938,
                      "group_accuracy": 66.31944444444444,
                      "group_errors": 194,
                      "hand_auc": 84.82831790123457,
                      "hand_pred_pct": 61.458333333333336,
                      "hand_to_other": 64,
                      "left_hits": 107,
                      "nll_group": 0.6036049814858614,
                      "nll_within": 0.5555759672222932,
                      "other_to_hand": 130,
                      "right_hits": 55,
                      "true_hand_direct": 72.56944444444444,
                      "within_auc": 87.74353780864197,
                      "within_blocked": 136,
                      "within_correct": 421,
                      "within_errors_saved": -97
                    },
                    "macro_f1_pct": 47.38193926221828,
                    "minimum_count_errors": 137,
                    "nll": 1.1591809487081546,
                    "pairwise_auc": {
                      "0-1": 0.8482831790123457,
                      "0-2": 0.8444733796296297,
                      "0-3": 0.9331114969135802,
                      "1-2": 0.8084972993827161,
                      "1-3": 0.8686824845679012,
                      "2-3": 0.9065875771604939
                    },
                    "recall_pct": {
                      "0": 74.30555555555556,
                      "1": 38.19444444444444,
                      "2": 62.5,
                      "3": 22.916666666666668
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "G": {
                    "brier": 0.5943782425748293,
                    "confusion": [
                      [
                        92,
                        14,
                        38,
                        0
                      ],
                      [
                        37,
                        57,
                        46,
                        4
                      ],
                      [
                        21,
                        11,
                        109,
                        3
                      ],
                      [
                        26,
                        16,
                        48,
                        54
                      ]
                    ],
                    "correct": 312,
                    "counts": [
                      176,
                      98,
                      241,
                      61
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.4305555555555554,
                      "cross_errors_saved": -162,
                      "feet_tongue_direct": 74.65277777777777,
                      "foot_tongue_auc": 89.92091049382717,
                      "group_accuracy": 71.875,
                      "group_errors": 162,
                      "hand_auc": 85.51311728395062,
                      "hand_pred_pct": 47.56944444444444,
                      "hand_to_other": 88,
                      "left_hits": 92,
                      "nll_group": 0.5438083072662347,
                      "nll_within": 0.5481729403212303,
                      "other_to_hand": 74,
                      "right_hits": 57,
                      "true_hand_direct": 75.0,
                      "within_auc": 87.71701388888889,
                      "within_blocked": 119,
                      "within_correct": 431,
                      "within_errors_saved": -102
                    },
                    "macro_f1_pct": 53.478435367293464,
                    "minimum_count_errors": 129,
                    "nll": 1.091981247587465,
                    "pairwise_auc": {
                      "0-1": 0.8551311728395061,
                      "0-2": 0.8604841820987654,
                      "0-3": 0.9528356481481481,
                      "1-2": 0.8274016203703703,
                      "1-3": 0.894579475308642,
                      "2-3": 0.8992091049382716
                    },
                    "recall_pct": {
                      "0": 63.888888888888886,
                      "1": 39.583333333333336,
                      "2": 75.69444444444444,
                      "3": 37.5
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "M4": {
                    "brier": 0.6127610884234947,
                    "confusion": [
                      [
                        58,
                        34,
                        47,
                        5
                      ],
                      [
                        10,
                        90,
                        39,
                        5
                      ],
                      [
                        9,
                        36,
                        95,
                        4
                      ],
                      [
                        6,
                        50,
                        41,
                        47
                      ]
                    ],
                    "correct": 290,
                    "counts": [
                      83,
                      210,
                      222,
                      61
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.8680555555555556,
                      "cross_errors_saved": -197,
                      "feet_tongue_direct": 74.65277777777777,
                      "foot_tongue_auc": 87.81828703703704,
                      "group_accuracy": 65.79861111111111,
                      "group_errors": 197,
                      "hand_auc": 83.75771604938272,
                      "hand_pred_pct": 50.86805555555556,
                      "hand_to_other": 96,
                      "left_hits": 58,
                      "nll_group": 0.5815306286623586,
                      "nll_within": 0.5182812566094488,
                      "other_to_hand": 101,
                      "right_hits": 90,
                      "true_hand_direct": 73.61111111111111,
                      "within_auc": 85.78800154320987,
                      "within_blocked": 137,
                      "within_correct": 427,
                      "within_errors_saved": -89
                    },
                    "macro_f1_pct": 49.9287515139045,
                    "minimum_count_errors": 144,
                    "nll": 1.0998118852718073,
                    "pairwise_auc": {
                      "0-1": 0.8375771604938271,
                      "0-2": 0.8310667438271605,
                      "0-3": 0.9325810185185185,
                      "1-2": 0.7939814814814815,
                      "1-3": 0.8709490740740741,
                      "2-3": 0.8781828703703703
                    },
                    "recall_pct": {
                      "0": 40.27777777777778,
                      "1": 62.5,
                      "2": 65.97222222222223,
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
                    "brier": 0.6281715388241123,
                    "confusion": [
                      [
                        108,
                        13,
                        23,
                        0
                      ],
                      [
                        49,
                        55,
                        38,
                        2
                      ],
                      [
                        36,
                        16,
                        89,
                        3
                      ],
                      [
                        50,
                        29,
                        32,
                        33
                      ]
                    ],
                    "correct": 285,
                    "counts": [
                      243,
                      113,
                      182,
                      38
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 11.805555555555555,
                      "cross_errors_saved": -194,
                      "feet_tongue_direct": 73.61111111111111,
                      "foot_tongue_auc": 90.65875771604938,
                      "group_accuracy": 66.31944444444444,
                      "group_errors": 194,
                      "hand_auc": 84.82831790123457,
                      "hand_pred_pct": 61.80555555555556,
                      "hand_to_other": 63,
                      "left_hits": 108,
                      "nll_group": 0.6046784905052824,
                      "nll_within": 0.5555759672222931,
                      "other_to_hand": 131,
                      "right_hits": 55,
                      "true_hand_direct": 72.56944444444444,
                      "within_auc": 87.74353780864197,
                      "within_blocked": 136,
                      "within_correct": 421,
                      "within_errors_saved": -97
                    },
                    "macro_f1_pct": 47.37011829155171,
                    "minimum_count_errors": 137,
                    "nll": 1.1602544577275755,
                    "pairwise_auc": {
                      "0-1": 0.8482831790123457,
                      "0-2": 0.8444733796296297,
                      "0-3": 0.9331114969135802,
                      "1-2": 0.8084972993827161,
                      "1-3": 0.8686824845679012,
                      "2-3": 0.9065875771604939
                    },
                    "recall_pct": {
                      "0": 75.0,
                      "1": 38.19444444444444,
                      "2": 61.80555555555556,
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
                "seed14-outer4": {
                  "A": {
                    "brier": 0.5449386037375494,
                    "confusion": [
                      [
                        132,
                        8,
                        1,
                        3
                      ],
                      [
                        11,
                        124,
                        2,
                        7
                      ],
                      [
                        33,
                        64,
                        40,
                        7
                      ],
                      [
                        38,
                        67,
                        0,
                        39
                      ]
                    ],
                    "correct": 335,
                    "counts": [
                      214,
                      263,
                      43,
                      56
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 32.8125,
                      "cross_errors_saved": -215,
                      "feet_tongue_direct": 86.11111111111111,
                      "foot_tongue_auc": 93.1616512345679,
                      "group_accuracy": 62.673611111111114,
                      "group_errors": 215,
                      "hand_auc": 97.58391203703704,
                      "hand_pred_pct": 82.8125,
                      "hand_to_other": 13,
                      "left_hits": 132,
                      "nll_group": 0.7537091609050963,
                      "nll_within": 0.28601544931212775,
                      "other_to_hand": 202,
                      "right_hits": 124,
                      "true_hand_direct": 92.36111111111111,
                      "within_auc": 95.37278163580247,
                      "within_blocked": 179,
                      "within_correct": 514,
                      "within_errors_saved": -26
                    },
                    "macro_f1_pct": 54.11435658913477,
                    "minimum_count_errors": 189,
                    "nll": 1.039724610217224,
                    "pairwise_auc": {
                      "0-1": 0.9758391203703703,
                      "0-2": 0.9542341820987654,
                      "0-3": 0.8908179012345679,
                      "1-2": 0.9156057098765432,
                      "1-3": 0.8123070987654321,
                      "2-3": 0.931616512345679
                    },
                    "recall_pct": {
                      "0": 91.66666666666667,
                      "1": 86.11111111111111,
                      "2": 27.77777777777778,
                      "3": 27.083333333333332
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.6136711169266973,
                    "confusion": [
                      [
                        137,
                        6,
                        0,
                        1
                      ],
                      [
                        17,
                        125,
                        1,
                        1
                      ],
                      [
                        45,
                        65,
                        30,
                        4
                      ],
                      [
                        55,
                        72,
                        0,
                        17
                      ]
                    ],
                    "correct": 309,
                    "counts": [
                      254,
                      268,
                      31,
                      23
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 40.625,
                      "cross_errors_saved": -240,
                      "feet_tongue_direct": 80.20833333333333,
                      "foot_tongue_auc": 92.23090277777777,
                      "group_accuracy": 58.333333333333336,
                      "group_errors": 240,
                      "hand_auc": 97.50675154320987,
                      "hand_pred_pct": 90.625,
                      "hand_to_other": 3,
                      "left_hits": 137,
                      "nll_group": 0.8981792526643271,
                      "nll_within": 0.31533632645285675,
                      "other_to_hand": 237,
                      "right_hits": 125,
                      "true_hand_direct": 91.31944444444444,
                      "within_auc": 94.86882716049382,
                      "within_blocked": 185,
                      "within_correct": 494,
                      "within_errors_saved": -27
                    },
                    "macro_f1_pct": 46.042207119713275,
                    "minimum_count_errors": 234,
                    "nll": 1.2135155791171839,
                    "pairwise_auc": {
                      "0-1": 0.9750675154320988,
                      "0-2": 0.9632523148148148,
                      "0-3": 0.8708043981481481,
                      "1-2": 0.9187403549382716,
                      "1-3": 0.7729552469135802,
                      "2-3": 0.9223090277777778
                    },
                    "recall_pct": {
                      "0": 95.13888888888889,
                      "1": 86.80555555555556,
                      "2": 20.833333333333332,
                      "3": 11.805555555555555
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "G": {
                    "brier": 0.5900039741725455,
                    "confusion": [
                      [
                        135,
                        6,
                        2,
                        1
                      ],
                      [
                        18,
                        118,
                        1,
                        7
                      ],
                      [
                        53,
                        52,
                        32,
                        7
                      ],
                      [
                        59,
                        55,
                        0,
                        30
                      ]
                    ],
                    "correct": 315,
                    "counts": [
                      265,
                      231,
                      35,
                      45
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 36.111111111111114,
                      "cross_errors_saved": -230,
                      "feet_tongue_direct": 84.72222222222223,
                      "foot_tongue_auc": 91.8113425925926,
                      "group_accuracy": 60.06944444444444,
                      "group_errors": 230,
                      "hand_auc": 96.91358024691358,
                      "hand_pred_pct": 86.11111111111111,
                      "hand_to_other": 11,
                      "left_hits": 135,
                      "nll_group": 0.8059156587087379,
                      "nll_within": 0.32236403317383855,
                      "other_to_hand": 219,
                      "right_hits": 118,
                      "true_hand_direct": 89.93055555555556,
                      "within_auc": 94.36246141975309,
                      "within_blocked": 188,
                      "within_correct": 503,
                      "within_errors_saved": -31
                    },
                    "macro_f1_pct": 49.11205623753738,
                    "minimum_count_errors": 208,
                    "nll": 1.1282796918825764,
                    "pairwise_auc": {
                      "0-1": 0.9691358024691358,
                      "0-2": 0.9453125,
                      "0-3": 0.8865740740740741,
                      "1-2": 0.9123263888888888,
                      "1-3": 0.7875192901234568,
                      "2-3": 0.9181134259259259
                    },
                    "recall_pct": {
                      "0": 93.75,
                      "1": 81.94444444444444,
                      "2": 22.22222222222222,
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
                    "brier": 0.6601922064612019,
                    "confusion": [
                      [
                        127,
                        16,
                        0,
                        1
                      ],
                      [
                        18,
                        125,
                        0,
                        1
                      ],
                      [
                        59,
                        72,
                        12,
                        1
                      ],
                      [
                        55,
                        82,
                        0,
                        7
                      ]
                    ],
                    "correct": 271,
                    "counts": [
                      259,
                      295,
                      12,
                      10
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 46.18055555555556,
                      "cross_errors_saved": -270,
                      "feet_tongue_direct": 82.63888888888889,
                      "foot_tongue_auc": 91.46412037037037,
                      "group_accuracy": 53.125,
                      "group_errors": 270,
                      "hand_auc": 94.18402777777777,
                      "hand_pred_pct": 96.18055555555556,
                      "hand_to_other": 2,
                      "left_hits": 127,
                      "nll_group": 0.8874828252025854,
                      "nll_within": 0.38152738976130757,
                      "other_to_hand": 268,
                      "right_hits": 125,
                      "true_hand_direct": 87.84722222222223,
                      "within_auc": 92.82407407407408,
                      "within_blocked": 220,
                      "within_correct": 491,
                      "within_errors_saved": -35
                    },
                    "macro_f1_pct": 36.11260699033496,
                    "minimum_count_errors": 266,
                    "nll": 1.2690102149638929,
                    "pairwise_auc": {
                      "0-1": 0.9418402777777778,
                      "0-2": 0.9429494598765432,
                      "0-3": 0.8605324074074074,
                      "1-2": 0.9209104938271605,
                      "1-3": 0.8024691358024691,
                      "2-3": 0.9146412037037037
                    },
                    "recall_pct": {
                      "0": 88.19444444444444,
                      "1": 86.80555555555556,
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
                  "S": {
                    "brier": 0.619116945938474,
                    "confusion": [
                      [
                        137,
                        6,
                        0,
                        1
                      ],
                      [
                        17,
                        125,
                        1,
                        1
                      ],
                      [
                        45,
                        67,
                        28,
                        4
                      ],
                      [
                        55,
                        72,
                        0,
                        17
                      ]
                    ],
                    "correct": 307,
                    "counts": [
                      254,
                      270,
                      29,
                      23
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 40.97222222222222,
                      "cross_errors_saved": -242,
                      "feet_tongue_direct": 80.20833333333333,
                      "foot_tongue_auc": 92.23090277777777,
                      "group_accuracy": 57.986111111111114,
                      "group_errors": 242,
                      "hand_auc": 97.50675154320987,
                      "hand_pred_pct": 90.97222222222223,
                      "hand_to_other": 3,
                      "left_hits": 137,
                      "nll_group": 0.912767168416656,
                      "nll_within": 0.31533632645285675,
                      "other_to_hand": 239,
                      "right_hits": 125,
                      "true_hand_direct": 91.31944444444444,
                      "within_auc": 94.86882716049382,
                      "within_blocked": 187,
                      "within_correct": 494,
                      "within_errors_saved": -27
                    },
                    "macro_f1_pct": 45.48997954228422,
                    "minimum_count_errors": 236,
                    "nll": 1.2281034948695126,
                    "pairwise_auc": {
                      "0-1": 0.9750675154320988,
                      "0-2": 0.9632523148148148,
                      "0-3": 0.8708043981481481,
                      "1-2": 0.9187403549382716,
                      "1-3": 0.7729552469135802,
                      "2-3": 0.9223090277777778
                    },
                    "recall_pct": {
                      "0": 95.13888888888889,
                      "1": 86.80555555555556,
                      "2": 19.444444444444443,
                      "3": 11.805555555555555
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed14-outer5": {
                  "A": {
                    "brier": 0.7712058420750175,
                    "confusion": [
                      [
                        49,
                        5,
                        42,
                        48
                      ],
                      [
                        9,
                        23,
                        48,
                        64
                      ],
                      [
                        8,
                        1,
                        101,
                        34
                      ],
                      [
                        9,
                        2,
                        16,
                        117
                      ]
                    ],
                    "correct": 290,
                    "counts": [
                      75,
                      31,
                      207,
                      263
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 31.59722222222222,
                      "cross_errors_saved": -222,
                      "feet_tongue_direct": 79.86111111111111,
                      "foot_tongue_auc": 87.5,
                      "group_accuracy": 61.458333333333336,
                      "group_errors": 222,
                      "hand_auc": 91.32908950617283,
                      "hand_pred_pct": 18.40277777777778,
                      "hand_to_other": 202,
                      "left_hits": 49,
                      "nll_group": 1.575506160123352,
                      "nll_within": 0.5591063886748076,
                      "other_to_hand": 20,
                      "right_hits": 23,
                      "true_hand_direct": 82.98611111111111,
                      "within_auc": 89.41454475308642,
                      "within_blocked": 179,
                      "within_correct": 469,
                      "within_errors_saved": -64
                    },
                    "macro_f1_pct": 46.519571944229476,
                    "minimum_count_errors": 182,
                    "nll": 2.1346125487981595,
                    "pairwise_auc": {
                      "0-1": 0.9132908950617284,
                      "0-2": 0.8805941358024691,
                      "0-3": 0.8599537037037037,
                      "1-2": 0.8426890432098766,
                      "1-3": 0.8157310956790124,
                      "2-3": 0.875
                    },
                    "recall_pct": {
                      "0": 34.02777777777778,
                      "1": 15.972222222222221,
                      "2": 70.13888888888889,
                      "3": 81.25
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.7594167677896712,
                    "confusion": [
                      [
                        60,
                        5,
                        15,
                        64
                      ],
                      [
                        7,
                        30,
                        30,
                        77
                      ],
                      [
                        7,
                        4,
                        79,
                        54
                      ],
                      [
                        5,
                        4,
                        7,
                        128
                      ]
                    ],
                    "correct": 297,
                    "counts": [
                      79,
                      43,
                      131,
                      323
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 28.819444444444443,
                      "cross_errors_saved": -206,
                      "feet_tongue_direct": 76.38888888888889,
                      "foot_tongue_auc": 88.0979938271605,
                      "group_accuracy": 64.23611111111111,
                      "group_errors": 206,
                      "hand_auc": 92.99286265432099,
                      "hand_pred_pct": 21.180555555555557,
                      "hand_to_other": 186,
                      "left_hits": 60,
                      "nll_group": 1.3015502710798534,
                      "nll_within": 0.6050951872133412,
                      "other_to_hand": 20,
                      "right_hits": 30,
                      "true_hand_direct": 85.06944444444444,
                      "within_auc": 90.54542824074075,
                      "within_blocked": 168,
                      "within_correct": 465,
                      "within_errors_saved": -73
                    },
                    "macro_f1_pct": 49.54243832418276,
                    "minimum_count_errors": 179,
                    "nll": 1.9066454582931947,
                    "pairwise_auc": {
                      "0-1": 0.9299286265432098,
                      "0-2": 0.8885513117283951,
                      "0-3": 0.8722993827160493,
                      "1-2": 0.8391203703703703,
                      "1-3": 0.8413869598765432,
                      "2-3": 0.8809799382716049
                    },
                    "recall_pct": {
                      "0": 41.666666666666664,
                      "1": 20.833333333333332,
                      "2": 54.861111111111114,
                      "3": 88.88888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "G": {
                    "brier": 0.78237762177138,
                    "confusion": [
                      [
                        45,
                        7,
                        20,
                        72
                      ],
                      [
                        5,
                        29,
                        34,
                        76
                      ],
                      [
                        3,
                        6,
                        87,
                        48
                      ],
                      [
                        5,
                        3,
                        9,
                        127
                      ]
                    ],
                    "correct": 288,
                    "counts": [
                      58,
                      45,
                      150,
                      323
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 32.11805555555556,
                      "cross_errors_saved": -219,
                      "feet_tongue_direct": 78.125,
                      "foot_tongue_auc": 88.32465277777777,
                      "group_accuracy": 61.979166666666664,
                      "group_errors": 219,
                      "hand_auc": 92.33217592592592,
                      "hand_pred_pct": 17.881944444444443,
                      "hand_to_other": 202,
                      "left_hits": 45,
                      "nll_group": 1.5167611510138435,
                      "nll_within": 0.5824150825763682,
                      "other_to_hand": 17,
                      "right_hits": 29,
                      "true_hand_direct": 84.72222222222223,
                      "within_auc": 90.32841435185185,
                      "within_blocked": 181,
                      "within_correct": 469,
                      "within_errors_saved": -69
                    },
                    "macro_f1_pct": 47.203920307543,
                    "minimum_count_errors": 185,
                    "nll": 2.0991762335902115,
                    "pairwise_auc": {
                      "0-1": 0.9233217592592593,
                      "0-2": 0.8963638117283951,
                      "0-3": 0.8665123456790124,
                      "1-2": 0.8374807098765432,
                      "1-3": 0.8206983024691358,
                      "2-3": 0.8832465277777778
                    },
                    "recall_pct": {
                      "0": 31.25,
                      "1": 20.13888888888889,
                      "2": 60.416666666666664,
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
                    "brier": 0.8045217917054993,
                    "confusion": [
                      [
                        41,
                        14,
                        28,
                        61
                      ],
                      [
                        9,
                        28,
                        44,
                        63
                      ],
                      [
                        3,
                        5,
                        97,
                        39
                      ],
                      [
                        12,
                        6,
                        20,
                        106
                      ]
                    ],
                    "correct": 272,
                    "counts": [
                      65,
                      53,
                      189,
                      269
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 29.51388888888889,
                      "cross_errors_saved": -222,
                      "feet_tongue_direct": 77.08333333333333,
                      "foot_tongue_auc": 82.78356481481481,
                      "group_accuracy": 61.458333333333336,
                      "group_errors": 222,
                      "hand_auc": 86.37152777777777,
                      "hand_pred_pct": 20.48611111111111,
                      "hand_to_other": 196,
                      "left_hits": 41,
                      "nll_group": 1.3780092020548653,
                      "nll_within": 0.6548354373387814,
                      "other_to_hand": 26,
                      "right_hits": 28,
                      "true_hand_direct": 78.81944444444444,
                      "within_auc": 84.57754629629629,
                      "within_blocked": 177,
                      "within_correct": 449,
                      "within_errors_saved": -82
                    },
                    "macro_f1_pct": 44.31270577160985,
                    "minimum_count_errors": 170,
                    "nll": 2.032844639393647,
                    "pairwise_auc": {
                      "0-1": 0.8637152777777778,
                      "0-2": 0.875048225308642,
                      "0-3": 0.8194926697530864,
                      "1-2": 0.8304880401234568,
                      "1-3": 0.7933545524691358,
                      "2-3": 0.8278356481481481
                    },
                    "recall_pct": {
                      "0": 28.47222222222222,
                      "1": 19.444444444444443,
                      "2": 67.36111111111111,
                      "3": 73.61111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.7823760838769501,
                    "confusion": [
                      [
                        56,
                        5,
                        15,
                        68
                      ],
                      [
                        7,
                        28,
                        31,
                        78
                      ],
                      [
                        7,
                        4,
                        79,
                        54
                      ],
                      [
                        5,
                        2,
                        7,
                        130
                      ]
                    ],
                    "correct": 293,
                    "counts": [
                      75,
                      39,
                      132,
                      330
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 30.208333333333332,
                      "cross_errors_saved": -210,
                      "feet_tongue_direct": 76.38888888888889,
                      "foot_tongue_auc": 88.0979938271605,
                      "group_accuracy": 63.541666666666664,
                      "group_errors": 210,
                      "hand_auc": 92.99286265432099,
                      "hand_pred_pct": 19.791666666666668,
                      "hand_to_other": 192,
                      "left_hits": 56,
                      "nll_group": 1.3907457596982904,
                      "nll_within": 0.6050951872133412,
                      "other_to_hand": 18,
                      "right_hits": 28,
                      "true_hand_direct": 85.06944444444444,
                      "within_auc": 90.54542824074075,
                      "within_blocked": 172,
                      "within_correct": 465,
                      "within_errors_saved": -73
                    },
                    "macro_f1_pct": 48.46033572357252,
                    "minimum_count_errors": 186,
                    "nll": 1.9958409469116316,
                    "pairwise_auc": {
                      "0-1": 0.9299286265432098,
                      "0-2": 0.8885513117283951,
                      "0-3": 0.8722993827160493,
                      "1-2": 0.8391203703703703,
                      "1-3": 0.8413869598765432,
                      "2-3": 0.8809799382716049
                    },
                    "recall_pct": {
                      "0": 38.888888888888886,
                      "1": 19.444444444444443,
                      "2": 54.861111111111114,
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
                "seed14-outer6": {
                  "A": {
                    "brier": 0.3809799643160852,
                    "confusion": [
                      [
                        117,
                        7,
                        13,
                        7
                      ],
                      [
                        9,
                        120,
                        5,
                        10
                      ],
                      [
                        31,
                        13,
                        96,
                        4
                      ],
                      [
                        15,
                        34,
                        7,
                        88
                      ]
                    ],
                    "correct": 421,
                    "counts": [
                      172,
                      174,
                      121,
                      109
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 10.069444444444445,
                      "cross_errors_saved": -128,
                      "feet_tongue_direct": 90.97222222222223,
                      "foot_tongue_auc": 96.32523148148148,
                      "group_accuracy": 77.77777777777777,
                      "group_errors": 128,
                      "hand_auc": 97.75270061728395,
                      "hand_pred_pct": 60.06944444444444,
                      "hand_to_other": 35,
                      "left_hits": 117,
                      "nll_group": 0.4752315238316831,
                      "nll_within": 0.22919861071156541,
                      "other_to_hand": 93,
                      "right_hits": 120,
                      "true_hand_direct": 90.625,
                      "within_auc": 97.03896604938272,
                      "within_blocked": 102,
                      "within_correct": 523,
                      "within_errors_saved": -27
                    },
                    "macro_f1_pct": 72.88509465114589,
                    "minimum_count_errors": 58,
                    "nll": 0.7044301345432485,
                    "pairwise_auc": {
                      "0-1": 0.9775270061728395,
                      "0-2": 0.9268422067901234,
                      "0-3": 0.953173225308642,
                      "1-2": 0.9599247685185185,
                      "1-3": 0.9021508487654321,
                      "2-3": 0.9632523148148148
                    },
                    "recall_pct": {
                      "0": 81.25,
                      "1": 83.33333333333333,
                      "2": 66.66666666666667,
                      "3": 61.111111111111114
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.4096295295558483,
                    "confusion": [
                      [
                        126,
                        8,
                        6,
                        4
                      ],
                      [
                        13,
                        114,
                        6,
                        11
                      ],
                      [
                        45,
                        10,
                        86,
                        3
                      ],
                      [
                        32,
                        30,
                        5,
                        77
                      ]
                    ],
                    "correct": 403,
                    "counts": [
                      216,
                      162,
                      103,
                      95
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 15.625,
                      "cross_errors_saved": -144,
                      "feet_tongue_direct": 90.97222222222223,
                      "foot_tongue_auc": 97.06307870370371,
                      "group_accuracy": 75.0,
                      "group_errors": 144,
                      "hand_auc": 97.0679012345679,
                      "hand_pred_pct": 65.625,
                      "hand_to_other": 27,
                      "left_hits": 126,
                      "nll_group": 0.5228692037734797,
                      "nll_within": 0.2230496186005924,
                      "other_to_hand": 117,
                      "right_hits": 114,
                      "true_hand_direct": 91.31944444444444,
                      "within_auc": 97.0654899691358,
                      "within_blocked": 122,
                      "within_correct": 525,
                      "within_errors_saved": -29
                    },
                    "macro_f1_pct": 69.64514447386192,
                    "minimum_count_errors": 90,
                    "nll": 0.745918822374072,
                    "pairwise_auc": {
                      "0-1": 0.970679012345679,
                      "0-2": 0.9152681327160493,
                      "0-3": 0.947241512345679,
                      "1-2": 0.9518229166666666,
                      "1-3": 0.9031635802469136,
                      "2-3": 0.9706307870370371
                    },
                    "recall_pct": {
                      "0": 87.5,
                      "1": 79.16666666666667,
                      "2": 59.72222222222222,
                      "3": 53.47222222222222
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "G": {
                    "brier": 0.39486133269909446,
                    "confusion": [
                      [
                        118,
                        9,
                        14,
                        3
                      ],
                      [
                        7,
                        124,
                        6,
                        7
                      ],
                      [
                        35,
                        15,
                        90,
                        4
                      ],
                      [
                        23,
                        39,
                        4,
                        78
                      ]
                    ],
                    "correct": 410,
                    "counts": [
                      183,
                      187,
                      114,
                      92
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 14.23611111111111,
                      "cross_errors_saved": -142,
                      "feet_tongue_direct": 89.93055555555556,
                      "foot_tongue_auc": 97.19328703703704,
                      "group_accuracy": 75.34722222222223,
                      "group_errors": 142,
                      "hand_auc": 97.38136574074075,
                      "hand_pred_pct": 64.23611111111111,
                      "hand_to_other": 30,
                      "left_hits": 118,
                      "nll_group": 0.4884562776371002,
                      "nll_within": 0.22169157404007447,
                      "other_to_hand": 112,
                      "right_hits": 124,
                      "true_hand_direct": 92.36111111111111,
                      "within_auc": 97.28732638888889,
                      "within_blocked": 115,
                      "within_correct": 525,
                      "within_errors_saved": -24
                    },
                    "macro_f1_pct": 70.74121547436074,
                    "minimum_count_errors": 82,
                    "nll": 0.7101478516771746,
                    "pairwise_auc": {
                      "0-1": 0.9738136574074074,
                      "0-2": 0.9249614197530864,
                      "0-3": 0.9524016203703703,
                      "1-2": 0.9596354166666666,
                      "1-3": 0.9258777006172839,
                      "2-3": 0.9719328703703703
                    },
                    "recall_pct": {
                      "0": 81.94444444444444,
                      "1": 86.11111111111111,
                      "2": 62.5,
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
                    "brier": 0.4607475572157403,
                    "confusion": [
                      [
                        122,
                        10,
                        8,
                        4
                      ],
                      [
                        21,
                        107,
                        5,
                        11
                      ],
                      [
                        41,
                        21,
                        76,
                        6
                      ],
                      [
                        29,
                        32,
                        8,
                        75
                      ]
                    ],
                    "correct": 380,
                    "counts": [
                      213,
                      170,
                      97,
                      96
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 16.493055555555557,
                      "cross_errors_saved": -151,
                      "feet_tongue_direct": 85.76388888888889,
                      "foot_tongue_auc": 93.86574074074075,
                      "group_accuracy": 73.78472222222223,
                      "group_errors": 151,
                      "hand_auc": 94.69521604938272,
                      "hand_pred_pct": 66.49305555555556,
                      "hand_to_other": 28,
                      "left_hits": 122,
                      "nll_group": 0.527753170739594,
                      "nll_within": 0.325041963964682,
                      "other_to_hand": 123,
                      "right_hits": 107,
                      "true_hand_direct": 87.15277777777777,
                      "within_auc": 94.28047839506173,
                      "within_blocked": 118,
                      "within_correct": 498,
                      "within_errors_saved": -45
                    },
                    "macro_f1_pct": 65.51768614917489,
                    "minimum_count_errors": 95,
                    "nll": 0.852795134704276,
                    "pairwise_auc": {
                      "0-1": 0.9469521604938271,
                      "0-2": 0.8957368827160493,
                      "0-3": 0.9280478395061729,
                      "1-2": 0.9457465277777778,
                      "1-3": 0.8915412808641975,
                      "2-3": 0.9386574074074074
                    },
                    "recall_pct": {
                      "0": 84.72222222222223,
                      "1": 74.30555555555556,
                      "2": 52.77777777777778,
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
                    "brier": 0.3975311687849517,
                    "confusion": [
                      [
                        124,
                        8,
                        7,
                        5
                      ],
                      [
                        13,
                        108,
                        8,
                        15
                      ],
                      [
                        35,
                        9,
                        95,
                        5
                      ],
                      [
                        28,
                        25,
                        5,
                        86
                      ]
                    ],
                    "correct": 413,
                    "counts": [
                      200,
                      150,
                      115,
                      111
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 10.76388888888889,
                      "cross_errors_saved": -132,
                      "feet_tongue_direct": 90.97222222222223,
                      "foot_tongue_auc": 97.06307870370371,
                      "group_accuracy": 77.08333333333333,
                      "group_errors": 132,
                      "hand_auc": 97.0679012345679,
                      "hand_pred_pct": 60.763888888888886,
                      "hand_to_other": 35,
                      "left_hits": 124,
                      "nll_group": 0.5020717146036272,
                      "nll_within": 0.2230496186005924,
                      "other_to_hand": 97,
                      "right_hits": 108,
                      "true_hand_direct": 91.31944444444444,
                      "within_auc": 97.0654899691358,
                      "within_blocked": 112,
                      "within_correct": 525,
                      "within_errors_saved": -31
                    },
                    "macro_f1_pct": 71.59311619053655,
                    "minimum_count_errors": 62,
                    "nll": 0.7251213332042196,
                    "pairwise_auc": {
                      "0-1": 0.970679012345679,
                      "0-2": 0.9152681327160493,
                      "0-3": 0.947241512345679,
                      "1-2": 0.9518229166666666,
                      "1-3": 0.9031635802469136,
                      "2-3": 0.9706307870370371
                    },
                    "recall_pct": {
                      "0": 86.11111111111111,
                      "1": 75.0,
                      "2": 65.97222222222223,
                      "3": 59.72222222222222
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed14-outer7": {
                  "A": {
                    "brier": 0.4089401079434319,
                    "confusion": [
                      [
                        97,
                        7,
                        9,
                        31
                      ],
                      [
                        2,
                        109,
                        7,
                        26
                      ],
                      [
                        17,
                        29,
                        64,
                        34
                      ],
                      [
                        1,
                        6,
                        9,
                        128
                      ]
                    ],
                    "correct": 398,
                    "counts": [
                      117,
                      151,
                      89,
                      219
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.4722222222222223,
                      "cross_errors_saved": -126,
                      "feet_tongue_direct": 80.90277777777777,
                      "foot_tongue_auc": 92.96875,
                      "group_accuracy": 78.125,
                      "group_errors": 126,
                      "hand_auc": 97.96006944444444,
                      "hand_pred_pct": 46.52777777777778,
                      "hand_to_other": 73,
                      "left_hits": 97,
                      "nll_group": 0.4501428648362883,
                      "nll_within": 0.3309839212347369,
                      "other_to_hand": 53,
                      "right_hits": 109,
                      "true_hand_direct": 94.44444444444444,
                      "within_auc": 95.46440972222223,
                      "within_blocked": 107,
                      "within_correct": 505,
                      "within_errors_saved": -52
                    },
                    "macro_f1_pct": 68.42171132400314,
                    "minimum_count_errors": 82,
                    "nll": 0.7811267860710251,
                    "pairwise_auc": {
                      "0-1": 0.9796006944444444,
                      "0-2": 0.9210551697530864,
                      "0-3": 0.9698109567901234,
                      "1-2": 0.9329185956790124,
                      "1-3": 0.9565007716049383,
                      "2-3": 0.9296875
                    },
                    "recall_pct": {
                      "0": 67.36111111111111,
                      "1": 75.69444444444444,
                      "2": 44.44444444444444,
                      "3": 88.88888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.4025716962190448,
                    "confusion": [
                      [
                        98,
                        7,
                        9,
                        30
                      ],
                      [
                        2,
                        118,
                        5,
                        19
                      ],
                      [
                        17,
                        33,
                        67,
                        27
                      ],
                      [
                        2,
                        7,
                        7,
                        128
                      ]
                    ],
                    "correct": 411,
                    "counts": [
                      119,
                      165,
                      88,
                      204
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.6944444444444444,
                      "cross_errors_saved": -122,
                      "feet_tongue_direct": 82.98611111111111,
                      "foot_tongue_auc": 93.30150462962963,
                      "group_accuracy": 78.81944444444444,
                      "group_errors": 122,
                      "hand_auc": 97.96006944444444,
                      "hand_pred_pct": 49.30555555555556,
                      "hand_to_other": 63,
                      "left_hits": 98,
                      "nll_group": 0.453896507649839,
                      "nll_within": 0.3314080632158485,
                      "other_to_hand": 59,
                      "right_hits": 118,
                      "true_hand_direct": 92.70833333333333,
                      "within_auc": 95.63078703703704,
                      "within_blocked": 95,
                      "within_correct": 506,
                      "within_errors_saved": -43
                    },
                    "macro_f1_pct": 70.55548961002536,
                    "minimum_count_errors": 81,
                    "nll": 0.7853045708656874,
                    "pairwise_auc": {
                      "0-1": 0.9796006944444444,
                      "0-2": 0.916039737654321,
                      "0-3": 0.9721257716049383,
                      "1-2": 0.9341242283950617,
                      "1-3": 0.9631076388888888,
                      "2-3": 0.9330150462962963
                    },
                    "recall_pct": {
                      "0": 68.05555555555556,
                      "1": 81.94444444444444,
                      "2": 46.52777777777778,
                      "3": 88.88888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "G": {
                    "brier": 0.37415745563693864,
                    "confusion": [
                      [
                        103,
                        10,
                        14,
                        17
                      ],
                      [
                        1,
                        120,
                        8,
                        15
                      ],
                      [
                        17,
                        25,
                        81,
                        21
                      ],
                      [
                        1,
                        7,
                        13,
                        123
                      ]
                    ],
                    "correct": 427,
                    "counts": [
                      122,
                      162,
                      116,
                      176
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.6944444444444444,
                      "cross_errors_saved": -104,
                      "feet_tongue_direct": 85.06944444444444,
                      "foot_tongue_auc": 92.66493055555556,
                      "group_accuracy": 81.94444444444444,
                      "group_errors": 104,
                      "hand_auc": 98.26871141975309,
                      "hand_pred_pct": 49.30555555555556,
                      "hand_to_other": 54,
                      "left_hits": 103,
                      "nll_group": 0.42326549743145,
                      "nll_within": 0.2959290137764886,
                      "other_to_hand": 50,
                      "right_hits": 120,
                      "true_hand_direct": 94.09722222222223,
                      "within_auc": 95.46682098765432,
                      "within_blocked": 89,
                      "within_correct": 516,
                      "within_errors_saved": -45
                    },
                    "macro_f1_pct": 73.76441846981707,
                    "minimum_count_errors": 50,
                    "nll": 0.7191945112079386,
                    "pairwise_auc": {
                      "0-1": 0.9826871141975309,
                      "0-2": 0.9185474537037037,
                      "0-3": 0.9710648148148148,
                      "1-2": 0.9385127314814815,
                      "1-3": 0.9622395833333334,
                      "2-3": 0.9266493055555556
                    },
                    "recall_pct": {
                      "0": 71.52777777777777,
                      "1": 83.33333333333333,
                      "2": 56.25,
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
                    "brier": 0.41532869101794867,
                    "confusion": [
                      [
                        87,
                        6,
                        10,
                        41
                      ],
                      [
                        3,
                        107,
                        7,
                        27
                      ],
                      [
                        11,
                        26,
                        69,
                        38
                      ],
                      [
                        0,
                        5,
                        9,
                        130
                      ]
                    ],
                    "correct": 393,
                    "counts": [
                      101,
                      144,
                      95,
                      236
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 7.465277777777778,
                      "cross_errors_saved": -127,
                      "feet_tongue_direct": 79.51388888888889,
                      "foot_tongue_auc": 93.08931327160494,
                      "group_accuracy": 77.95138888888889,
                      "group_errors": 127,
                      "hand_auc": 97.75752314814815,
                      "hand_pred_pct": 42.53472222222222,
                      "hand_to_other": 85,
                      "left_hits": 87,
                      "nll_group": 0.43965881993056144,
                      "nll_within": 0.33327904242410633,
                      "other_to_hand": 42,
                      "right_hits": 107,
                      "true_hand_direct": 92.01388888888889,
                      "within_auc": 95.42341820987654,
                      "within_blocked": 101,
                      "within_correct": 494,
                      "within_errors_saved": -56
                    },
                    "macro_f1_pct": 67.87190053111459,
                    "minimum_count_errors": 92,
                    "nll": 0.7729378623546677,
                    "pairwise_auc": {
                      "0-1": 0.9775752314814815,
                      "0-2": 0.9375,
                      "0-3": 0.9710648148148148,
                      "1-2": 0.9357156635802469,
                      "1-3": 0.9580439814814815,
                      "2-3": 0.9308931327160493
                    },
                    "recall_pct": {
                      "0": 60.416666666666664,
                      "1": 74.30555555555556,
                      "2": 47.916666666666664,
                      "3": 90.27777777777777
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.40856815291668125,
                    "confusion": [
                      [
                        96,
                        7,
                        9,
                        32
                      ],
                      [
                        1,
                        113,
                        6,
                        24
                      ],
                      [
                        14,
                        29,
                        72,
                        29
                      ],
                      [
                        2,
                        7,
                        7,
                        128
                      ]
                    ],
                    "correct": 409,
                    "counts": [
                      113,
                      156,
                      94,
                      213
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.298611111111111,
                      "cross_errors_saved": -123,
                      "feet_tongue_direct": 82.98611111111111,
                      "foot_tongue_auc": 93.30150462962963,
                      "group_accuracy": 78.64583333333333,
                      "group_errors": 123,
                      "hand_auc": 97.96006944444444,
                      "hand_pred_pct": 46.701388888888886,
                      "hand_to_other": 71,
                      "left_hits": 96,
                      "nll_group": 0.46117575563115687,
                      "nll_within": 0.3314080632158485,
                      "other_to_hand": 52,
                      "right_hits": 113,
                      "true_hand_direct": 92.70833333333333,
                      "within_auc": 95.63078703703704,
                      "within_blocked": 97,
                      "within_correct": 506,
                      "within_errors_saved": -44
                    },
                    "macro_f1_pct": 70.56359742340517,
                    "minimum_count_errors": 81,
                    "nll": 0.7925838188470054,
                    "pairwise_auc": {
                      "0-1": 0.9796006944444444,
                      "0-2": 0.916039737654321,
                      "0-3": 0.9721257716049383,
                      "1-2": 0.9341242283950617,
                      "1-3": 0.9631076388888888,
                      "2-3": 0.9330150462962963
                    },
                    "recall_pct": {
                      "0": 66.66666666666667,
                      "1": 78.47222222222223,
                      "2": 50.0,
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
                "seed14-outer8": {
                  "A": {
                    "brier": 0.5467231770301016,
                    "confusion": [
                      [
                        74,
                        59,
                        10,
                        1
                      ],
                      [
                        2,
                        106,
                        29,
                        7
                      ],
                      [
                        12,
                        27,
                        88,
                        17
                      ],
                      [
                        6,
                        8,
                        22,
                        108
                      ]
                    ],
                    "correct": 376,
                    "counts": [
                      94,
                      200,
                      149,
                      133
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.0416666666666667,
                      "cross_errors_saved": -100,
                      "feet_tongue_direct": 82.63888888888889,
                      "foot_tongue_auc": 90.29224537037037,
                      "group_accuracy": 82.63888888888889,
                      "group_errors": 100,
                      "hand_auc": 90.0559413580247,
                      "hand_pred_pct": 51.041666666666664,
                      "hand_to_other": 47,
                      "left_hits": 74,
                      "nll_group": 0.6214105329076159,
                      "nll_within": 0.7176988729718925,
                      "other_to_hand": 53,
                      "right_hits": 106,
                      "true_hand_direct": 73.26388888888889,
                      "within_auc": 90.17409336419753,
                      "within_blocked": 73,
                      "within_correct": 449,
                      "within_errors_saved": -100
                    },
                    "macro_f1_pct": 65.46484491554251,
                    "minimum_count_errors": 61,
                    "nll": 1.3391094058795083,
                    "pairwise_auc": {
                      "0-1": 0.9005594135802469,
                      "0-2": 0.9461805555555556,
                      "0-3": 0.9919463734567902,
                      "1-2": 0.8192033179012346,
                      "1-3": 0.9389949845679012,
                      "2-3": 0.9029224537037037
                    },
                    "recall_pct": {
                      "0": 51.388888888888886,
                      "1": 73.61111111111111,
                      "2": 61.111111111111114,
                      "3": 75.0
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.5459845757081647,
                    "confusion": [
                      [
                        91,
                        43,
                        9,
                        1
                      ],
                      [
                        4,
                        101,
                        28,
                        11
                      ],
                      [
                        7,
                        28,
                        94,
                        15
                      ],
                      [
                        8,
                        11,
                        32,
                        93
                      ]
                    ],
                    "correct": 379,
                    "counts": [
                      110,
                      183,
                      163,
                      120
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.8680555555555556,
                      "cross_errors_saved": -103,
                      "feet_tongue_direct": 80.20833333333333,
                      "foot_tongue_auc": 88.90817901234568,
                      "group_accuracy": 82.11805555555556,
                      "group_errors": 103,
                      "hand_auc": 89.30844907407408,
                      "hand_pred_pct": 50.86805555555556,
                      "hand_to_other": 49,
                      "left_hits": 91,
                      "nll_group": 0.5952390989348884,
                      "nll_within": 0.7182501475810178,
                      "other_to_hand": 54,
                      "right_hits": 101,
                      "true_hand_direct": 78.81944444444444,
                      "within_auc": 89.10831404320987,
                      "within_blocked": 79,
                      "within_correct": 458,
                      "within_errors_saved": -94
                    },
                    "macro_f1_pct": 66.27989352093229,
                    "minimum_count_errors": 58,
                    "nll": 1.313489246515906,
                    "pairwise_auc": {
                      "0-1": 0.8930844907407407,
                      "0-2": 0.966772762345679,
                      "0-3": 0.9871720679012346,
                      "1-2": 0.8296199845679012,
                      "1-3": 0.9359567901234568,
                      "2-3": 0.8890817901234568
                    },
                    "recall_pct": {
                      "0": 63.19444444444444,
                      "1": 70.13888888888889,
                      "2": 65.27777777777777,
                      "3": 64.58333333333333
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "G": {
                    "brier": 0.5889430850890185,
                    "confusion": [
                      [
                        70,
                        64,
                        10,
                        0
                      ],
                      [
                        2,
                        98,
                        35,
                        9
                      ],
                      [
                        5,
                        26,
                        102,
                        11
                      ],
                      [
                        7,
                        6,
                        34,
                        97
                      ]
                    ],
                    "correct": 367,
                    "counts": [
                      84,
                      194,
                      181,
                      117
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.7361111111111112,
                      "cross_errors_saved": -98,
                      "feet_tongue_direct": 80.90277777777777,
                      "foot_tongue_auc": 89.85339506172839,
                      "group_accuracy": 82.98611111111111,
                      "group_errors": 98,
                      "hand_auc": 87.09008487654322,
                      "hand_pred_pct": 48.263888888888886,
                      "hand_to_other": 54,
                      "left_hits": 70,
                      "nll_group": 0.6590157955475511,
                      "nll_within": 0.8371431558287381,
                      "other_to_hand": 44,
                      "right_hits": 98,
                      "true_hand_direct": 71.18055555555556,
                      "within_auc": 88.4717399691358,
                      "within_blocked": 71,
                      "within_correct": 438,
                      "within_errors_saved": -111
                    },
                    "macro_f1_pct": 64.1226017843357,
                    "minimum_count_errors": 87,
                    "nll": 1.4961589513762894,
                    "pairwise_auc": {
                      "0-1": 0.8709008487654321,
                      "0-2": 0.9650366512345679,
                      "0-3": 0.990210262345679,
                      "1-2": 0.8195891203703703,
                      "1-3": 0.931664737654321,
                      "2-3": 0.8985339506172839
                    },
                    "recall_pct": {
                      "0": 48.611111111111114,
                      "1": 68.05555555555556,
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
                    "brier": 0.5572645942721407,
                    "confusion": [
                      [
                        83,
                        50,
                        10,
                        1
                      ],
                      [
                        2,
                        87,
                        39,
                        16
                      ],
                      [
                        8,
                        26,
                        87,
                        23
                      ],
                      [
                        3,
                        1,
                        27,
                        113
                      ]
                    ],
                    "correct": 370,
                    "counts": [
                      96,
                      164,
                      163,
                      153
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.861111111111111,
                      "cross_errors_saved": -104,
                      "feet_tongue_direct": 79.16666666666667,
                      "foot_tongue_auc": 87.9050925925926,
                      "group_accuracy": 81.94444444444444,
                      "group_errors": 104,
                      "hand_auc": 90.46585648148148,
                      "hand_pred_pct": 45.138888888888886,
                      "hand_to_other": 66,
                      "left_hits": 83,
                      "nll_group": 0.6299618059968886,
                      "nll_within": 0.6258831205990669,
                      "other_to_hand": 38,
                      "right_hits": 87,
                      "true_hand_direct": 75.34722222222223,
                      "within_auc": 89.18547453703704,
                      "within_blocked": 75,
                      "within_correct": 445,
                      "within_errors_saved": -102
                    },
                    "macro_f1_pct": 64.60799342110417,
                    "minimum_count_errors": 48,
                    "nll": 1.2558449265959553,
                    "pairwise_auc": {
                      "0-1": 0.9046585648148148,
                      "0-2": 0.9628182870370371,
                      "0-3": 0.994116512345679,
                      "1-2": 0.7936439043209876,
                      "1-3": 0.9501832561728395,
                      "2-3": 0.8790509259259259
                    },
                    "recall_pct": {
                      "0": 57.638888888888886,
                      "1": 60.416666666666664,
                      "2": 60.416666666666664,
                      "3": 78.47222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.5424809460863693,
                    "confusion": [
                      [
                        89,
                        43,
                        11,
                        1
                      ],
                      [
                        4,
                        99,
                        30,
                        11
                      ],
                      [
                        6,
                        25,
                        97,
                        16
                      ],
                      [
                        8,
                        8,
                        32,
                        96
                      ]
                    ],
                    "correct": 381,
                    "counts": [
                      107,
                      175,
                      170,
                      124
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.0416666666666667,
                      "cross_errors_saved": -100,
                      "feet_tongue_direct": 80.20833333333333,
                      "foot_tongue_auc": 88.90817901234568,
                      "group_accuracy": 82.63888888888889,
                      "group_errors": 100,
                      "hand_auc": 89.30844907407408,
                      "hand_pred_pct": 48.958333333333336,
                      "hand_to_other": 53,
                      "left_hits": 89,
                      "nll_group": 0.5945883136974799,
                      "nll_within": 0.7182501475810178,
                      "other_to_hand": 47,
                      "right_hits": 99,
                      "true_hand_direct": 78.81944444444444,
                      "within_auc": 89.10831404320987,
                      "within_blocked": 77,
                      "within_correct": 458,
                      "within_errors_saved": -95
                    },
                    "macro_f1_pct": 66.60263267845448,
                    "minimum_count_errors": 57,
                    "nll": 1.312838461278498,
                    "pairwise_auc": {
                      "0-1": 0.8930844907407407,
                      "0-2": 0.966772762345679,
                      "0-3": 0.9871720679012346,
                      "1-2": 0.8296199845679012,
                      "1-3": 0.9359567901234568,
                      "2-3": 0.8890817901234568
                    },
                    "recall_pct": {
                      "0": 61.80555555555556,
                      "1": 68.75,
                      "2": 67.36111111111111,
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
                "seed15-outer0": {
                  "A": {
                    "brier": 0.4861817387217142,
                    "confusion": [
                      [
                        83,
                        18,
                        28,
                        15
                      ],
                      [
                        37,
                        91,
                        8,
                        8
                      ],
                      [
                        4,
                        11,
                        101,
                        28
                      ],
                      [
                        6,
                        7,
                        39,
                        92
                      ]
                    ],
                    "correct": 367,
                    "counts": [
                      130,
                      127,
                      176,
                      143
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 5.381944444444445,
                      "cross_errors_saved": -87,
                      "feet_tongue_direct": 73.26388888888889,
                      "foot_tongue_auc": 81.4573688271605,
                      "group_accuracy": 84.89583333333333,
                      "group_errors": 87,
                      "hand_auc": 83.04398148148148,
                      "hand_pred_pct": 44.61805555555556,
                      "hand_to_other": 59,
                      "left_hits": 83,
                      "nll_group": 0.3138745397202567,
                      "nll_within": 0.6092294361627739,
                      "other_to_hand": 28,
                      "right_hits": 91,
                      "true_hand_direct": 75.69444444444444,
                      "within_auc": 82.25067515432099,
                      "within_blocked": 62,
                      "within_correct": 429,
                      "within_errors_saved": -122
                    },
                    "macro_f1_pct": 63.74477786259875,
                    "minimum_count_errors": 32,
                    "nll": 0.9231039758830306,
                    "pairwise_auc": {
                      "0-1": 0.8304398148148148,
                      "0-2": 0.9350887345679012,
                      "0-3": 0.9423225308641975,
                      "1-2": 0.9543306327160493,
                      "1-3": 0.9514853395061729,
                      "2-3": 0.8145736882716049
                    },
                    "recall_pct": {
                      "0": 57.638888888888886,
                      "1": 63.19444444444444,
                      "2": 70.13888888888889,
                      "3": 63.888888888888886
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.5159745690868305,
                    "confusion": [
                      [
                        78,
                        13,
                        40,
                        13
                      ],
                      [
                        30,
                        88,
                        18,
                        8
                      ],
                      [
                        6,
                        16,
                        106,
                        16
                      ],
                      [
                        6,
                        9,
                        47,
                        82
                      ]
                    ],
                    "correct": 354,
                    "counts": [
                      120,
                      126,
                      211,
                      119
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 7.291666666666667,
                      "cross_errors_saved": -116,
                      "feet_tongue_direct": 75.34722222222223,
                      "foot_tongue_auc": 82.30131172839506,
                      "group_accuracy": 79.86111111111111,
                      "group_errors": 116,
                      "hand_auc": 83.33333333333333,
                      "hand_pred_pct": 42.708333333333336,
                      "hand_to_other": 79,
                      "left_hits": 78,
                      "nll_group": 0.35839226876319125,
                      "nll_within": 0.619991835161898,
                      "other_to_hand": 37,
                      "right_hits": 88,
                      "true_hand_direct": 77.77777777777777,
                      "within_auc": 82.8173225308642,
                      "within_blocked": 87,
                      "within_correct": 441,
                      "within_errors_saved": -106
                    },
                    "macro_f1_pct": 61.5879546459796,
                    "minimum_count_errors": 67,
                    "nll": 0.9783841039250893,
                    "pairwise_auc": {
                      "0-1": 0.8333333333333334,
                      "0-2": 0.9216338734567902,
                      "0-3": 0.9435281635802469,
                      "1-2": 0.9305073302469136,
                      "1-3": 0.9539930555555556,
                      "2-3": 0.8230131172839507
                    },
                    "recall_pct": {
                      "0": 54.166666666666664,
                      "1": 61.111111111111114,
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
                  "G": {
                    "brier": 0.5272944304903274,
                    "confusion": [
                      [
                        69,
                        13,
                        48,
                        14
                      ],
                      [
                        22,
                        92,
                        23,
                        7
                      ],
                      [
                        5,
                        13,
                        111,
                        15
                      ],
                      [
                        9,
                        6,
                        53,
                        76
                      ]
                    ],
                    "correct": 348,
                    "counts": [
                      105,
                      124,
                      235,
                      112
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 10.243055555555555,
                      "cross_errors_saved": -125,
                      "feet_tongue_direct": 72.22222222222223,
                      "foot_tongue_auc": 82.09394290123457,
                      "group_accuracy": 78.29861111111111,
                      "group_errors": 125,
                      "hand_auc": 85.9230324074074,
                      "hand_pred_pct": 39.75694444444444,
                      "hand_to_other": 92,
                      "left_hits": 69,
                      "nll_group": 0.3739311551246591,
                      "nll_within": 0.6326163884129237,
                      "other_to_hand": 33,
                      "right_hits": 92,
                      "true_hand_direct": 77.43055555555556,
                      "within_auc": 84.00848765432099,
                      "within_blocked": 83,
                      "within_correct": 431,
                      "within_errors_saved": -103
                    },
                    "macro_f1_pct": 60.50715026352012,
                    "minimum_count_errors": 91,
                    "nll": 1.0065475435375828,
                    "pairwise_auc": {
                      "0-1": 0.8592303240740741,
                      "0-2": 0.935522762345679,
                      "0-3": 0.9339313271604939,
                      "1-2": 0.9432388117283951,
                      "1-3": 0.9509066358024691,
                      "2-3": 0.8209394290123457
                    },
                    "recall_pct": {
                      "0": 47.916666666666664,
                      "1": 63.888888888888886,
                      "2": 77.08333333333333,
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
                    "brier": 0.5352612508337466,
                    "confusion": [
                      [
                        94,
                        15,
                        29,
                        6
                      ],
                      [
                        37,
                        86,
                        17,
                        4
                      ],
                      [
                        9,
                        7,
                        106,
                        22
                      ],
                      [
                        10,
                        3,
                        59,
                        72
                      ]
                    ],
                    "correct": 358,
                    "counts": [
                      150,
                      111,
                      211,
                      104
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.6875,
                      "cross_errors_saved": -85,
                      "feet_tongue_direct": 68.05555555555556,
                      "foot_tongue_auc": 77.17496141975309,
                      "group_accuracy": 85.24305555555556,
                      "group_errors": 85,
                      "hand_auc": 82.93306327160494,
                      "hand_pred_pct": 45.3125,
                      "hand_to_other": 56,
                      "left_hits": 94,
                      "nll_group": 0.33598462363052406,
                      "nll_within": 0.6549408166358346,
                      "other_to_hand": 29,
                      "right_hits": 86,
                      "true_hand_direct": 76.38888888888889,
                      "within_auc": 80.05401234567901,
                      "within_blocked": 58,
                      "within_correct": 416,
                      "within_errors_saved": -133
                    },
                    "macro_f1_pct": 62.294846152909145,
                    "minimum_count_errors": 73,
                    "nll": 0.9909254402663588,
                    "pairwise_auc": {
                      "0-1": 0.8293306327160493,
                      "0-2": 0.9466628086419753,
                      "0-3": 0.9279513888888888,
                      "1-2": 0.955102237654321,
                      "1-3": 0.9584297839506173,
                      "2-3": 0.7717496141975309
                    },
                    "recall_pct": {
                      "0": 65.27777777777777,
                      "1": 59.72222222222222,
                      "2": 73.61111111111111,
                      "3": 50.0
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.5241314367716794,
                    "confusion": [
                      [
                        75,
                        12,
                        43,
                        14
                      ],
                      [
                        30,
                        85,
                        21,
                        8
                      ],
                      [
                        6,
                        14,
                        108,
                        16
                      ],
                      [
                        6,
                        8,
                        47,
                        83
                      ]
                    ],
                    "correct": 351,
                    "counts": [
                      117,
                      119,
                      219,
                      121
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 9.027777777777779,
                      "cross_errors_saved": -120,
                      "feet_tongue_direct": 75.34722222222223,
                      "foot_tongue_auc": 82.30131172839506,
                      "group_accuracy": 79.16666666666667,
                      "group_errors": 120,
                      "hand_auc": 83.33333333333333,
                      "hand_pred_pct": 40.97222222222222,
                      "hand_to_other": 86,
                      "left_hits": 75,
                      "nll_group": 0.3729306960063709,
                      "nll_within": 0.619991835161898,
                      "other_to_hand": 34,
                      "right_hits": 85,
                      "true_hand_direct": 77.77777777777777,
                      "within_auc": 82.8173225308642,
                      "within_blocked": 90,
                      "within_correct": 441,
                      "within_errors_saved": -105
                    },
                    "macro_f1_pct": 61.06392232578632,
                    "minimum_count_errors": 75,
                    "nll": 0.992922531168269,
                    "pairwise_auc": {
                      "0-1": 0.8333333333333334,
                      "0-2": 0.9216338734567902,
                      "0-3": 0.9435281635802469,
                      "1-2": 0.9305073302469136,
                      "1-3": 0.9539930555555556,
                      "2-3": 0.8230131172839507
                    },
                    "recall_pct": {
                      "0": 52.083333333333336,
                      "1": 59.02777777777778,
                      "2": 75.0,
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
                "seed15-outer1": {
                  "A": {
                    "brier": 0.6313697055488939,
                    "confusion": [
                      [
                        48,
                        17,
                        53,
                        26
                      ],
                      [
                        15,
                        62,
                        38,
                        29
                      ],
                      [
                        10,
                        14,
                        98,
                        22
                      ],
                      [
                        8,
                        37,
                        23,
                        76
                      ]
                    ],
                    "correct": 284,
                    "counts": [
                      81,
                      130,
                      212,
                      153
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 13.368055555555555,
                      "cross_errors_saved": -215,
                      "feet_tongue_direct": 76.04166666666667,
                      "foot_tongue_auc": 84.73186728395062,
                      "group_accuracy": 62.673611111111114,
                      "group_errors": 215,
                      "hand_auc": 82.70158179012346,
                      "hand_pred_pct": 36.63194444444444,
                      "hand_to_other": 146,
                      "left_hits": 48,
                      "nll_group": 0.6693479868869221,
                      "nll_within": 0.508854177535737,
                      "other_to_hand": 69,
                      "right_hits": 62,
                      "true_hand_direct": 76.04166666666667,
                      "within_auc": 83.71672453703704,
                      "within_blocked": 154,
                      "within_correct": 438,
                      "within_errors_saved": -77
                    },
                    "macro_f1_pct": 48.53919301823837,
                    "minimum_count_errors": 77,
                    "nll": 1.1782021644226592,
                    "pairwise_auc": {
                      "0-1": 0.8270158179012346,
                      "0-2": 0.7623939043209876,
                      "0-3": 0.8468846450617284,
                      "1-2": 0.8402295524691358,
                      "1-3": 0.7430555555555556,
                      "2-3": 0.8473186728395061
                    },
                    "recall_pct": {
                      "0": 33.333333333333336,
                      "1": 43.05555555555556,
                      "2": 68.05555555555556,
                      "3": 52.77777777777778
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.6284620751233787,
                    "confusion": [
                      [
                        45,
                        32,
                        42,
                        25
                      ],
                      [
                        6,
                        93,
                        27,
                        18
                      ],
                      [
                        12,
                        29,
                        83,
                        20
                      ],
                      [
                        7,
                        57,
                        12,
                        68
                      ]
                    ],
                    "correct": 289,
                    "counts": [
                      70,
                      211,
                      164,
                      131
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.2152777777777777,
                      "cross_errors_saved": -217,
                      "feet_tongue_direct": 77.43055555555556,
                      "foot_tongue_auc": 86.87789351851852,
                      "group_accuracy": 62.326388888888886,
                      "group_errors": 217,
                      "hand_auc": 86.60300925925925,
                      "hand_pred_pct": 48.78472222222222,
                      "hand_to_other": 112,
                      "left_hits": 45,
                      "nll_group": 0.6666317468558659,
                      "nll_within": 0.498715069936393,
                      "other_to_hand": 105,
                      "right_hits": 93,
                      "true_hand_direct": 72.22222222222223,
                      "within_auc": 86.74045138888889,
                      "within_blocked": 142,
                      "within_correct": 431,
                      "within_errors_saved": -70
                    },
                    "macro_f1_pct": 49.450272578546894,
                    "minimum_count_errors": 87,
                    "nll": 1.165346816792259,
                    "pairwise_auc": {
                      "0-1": 0.8660300925925926,
                      "0-2": 0.7631655092592593,
                      "0-3": 0.8372878086419753,
                      "1-2": 0.8388310185185185,
                      "1-3": 0.7713155864197531,
                      "2-3": 0.8687789351851852
                    },
                    "recall_pct": {
                      "0": 31.25,
                      "1": 64.58333333333333,
                      "2": 57.638888888888886,
                      "3": 47.22222222222222
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "G": {
                    "brier": 0.6236669690036217,
                    "confusion": [
                      [
                        45,
                        14,
                        48,
                        37
                      ],
                      [
                        9,
                        74,
                        32,
                        29
                      ],
                      [
                        12,
                        17,
                        87,
                        28
                      ],
                      [
                        6,
                        34,
                        20,
                        84
                      ]
                    ],
                    "correct": 290,
                    "counts": [
                      72,
                      139,
                      187,
                      178
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 13.368055555555555,
                      "cross_errors_saved": -215,
                      "feet_tongue_direct": 76.38888888888889,
                      "foot_tongue_auc": 86.1159336419753,
                      "group_accuracy": 62.673611111111114,
                      "group_errors": 215,
                      "hand_auc": 83.9891975308642,
                      "hand_pred_pct": 36.63194444444444,
                      "hand_to_other": 146,
                      "left_hits": 45,
                      "nll_group": 0.6644225834848341,
                      "nll_within": 0.4920484941183394,
                      "other_to_hand": 69,
                      "right_hits": 74,
                      "true_hand_direct": 77.43055555555556,
                      "within_auc": 85.05256558641975,
                      "within_blocked": 153,
                      "within_correct": 443,
                      "within_errors_saved": -71
                    },
                    "macro_f1_pct": 49.676343832236626,
                    "minimum_count_errors": 77,
                    "nll": 1.1564710776031735,
                    "pairwise_auc": {
                      "0-1": 0.839891975308642,
                      "0-2": 0.7605131172839507,
                      "0-3": 0.8563850308641975,
                      "1-2": 0.8537326388888888,
                      "1-3": 0.7464313271604939,
                      "2-3": 0.8611593364197531
                    },
                    "recall_pct": {
                      "0": 31.25,
                      "1": 51.388888888888886,
                      "2": 60.416666666666664,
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
                    "brier": 0.649557408655184,
                    "confusion": [
                      [
                        42,
                        13,
                        58,
                        31
                      ],
                      [
                        14,
                        43,
                        50,
                        37
                      ],
                      [
                        8,
                        5,
                        110,
                        21
                      ],
                      [
                        11,
                        22,
                        30,
                        81
                      ]
                    ],
                    "correct": 276,
                    "counts": [
                      75,
                      83,
                      248,
                      170
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 22.569444444444443,
                      "cross_errors_saved": -222,
                      "feet_tongue_direct": 75.69444444444444,
                      "foot_tongue_auc": 85.08873456790124,
                      "group_accuracy": 61.458333333333336,
                      "group_errors": 222,
                      "hand_auc": 77.89351851851852,
                      "hand_pred_pct": 27.430555555555557,
                      "hand_to_other": 176,
                      "left_hits": 42,
                      "nll_group": 0.6898677344281231,
                      "nll_within": 0.5265083267326615,
                      "other_to_hand": 46,
                      "right_hits": 43,
                      "true_hand_direct": 72.56944444444444,
                      "within_auc": 81.49112654320987,
                      "within_blocked": 151,
                      "within_correct": 427,
                      "within_errors_saved": -78
                    },
                    "macro_f1_pct": 45.989108151529415,
                    "minimum_count_errors": 130,
                    "nll": 1.2163760611607843,
                    "pairwise_auc": {
                      "0-1": 0.7789351851851852,
                      "0-2": 0.7850597993827161,
                      "0-3": 0.8094618055555556,
                      "1-2": 0.8019868827160493,
                      "1-3": 0.7337480709876543,
                      "2-3": 0.8508873456790124
                    },
                    "recall_pct": {
                      "0": 29.166666666666668,
                      "1": 29.86111111111111,
                      "2": 76.38888888888889,
                      "3": 56.25
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.63020090985331,
                    "confusion": [
                      [
                        37,
                        30,
                        47,
                        30
                      ],
                      [
                        3,
                        87,
                        30,
                        24
                      ],
                      [
                        9,
                        21,
                        90,
                        24
                      ],
                      [
                        7,
                        45,
                        14,
                        78
                      ]
                    ],
                    "correct": 292,
                    "counts": [
                      56,
                      183,
                      181,
                      156
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 8.506944444444445,
                      "cross_errors_saved": -213,
                      "feet_tongue_direct": 77.43055555555556,
                      "foot_tongue_auc": 86.87789351851852,
                      "group_accuracy": 63.020833333333336,
                      "group_errors": 213,
                      "hand_auc": 86.60300925925925,
                      "hand_pred_pct": 41.49305555555556,
                      "hand_to_other": 131,
                      "left_hits": 37,
                      "nll_group": 0.6745544972908827,
                      "nll_within": 0.498715069936393,
                      "other_to_hand": 82,
                      "right_hits": 87,
                      "true_hand_direct": 72.22222222222223,
                      "within_auc": 86.74045138888889,
                      "within_blocked": 139,
                      "within_correct": 431,
                      "within_errors_saved": -71
                    },
                    "macro_f1_pct": 49.39890613973183,
                    "minimum_count_errors": 88,
                    "nll": 1.1732695672272757,
                    "pairwise_auc": {
                      "0-1": 0.8660300925925926,
                      "0-2": 0.7631655092592593,
                      "0-3": 0.8372878086419753,
                      "1-2": 0.8388310185185185,
                      "1-3": 0.7713155864197531,
                      "2-3": 0.8687789351851852
                    },
                    "recall_pct": {
                      "0": 25.694444444444443,
                      "1": 60.416666666666664,
                      "2": 62.5,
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
                "seed15-outer2": {
                  "A": {
                    "brier": 0.3147006317213598,
                    "confusion": [
                      [
                        107,
                        5,
                        21,
                        11
                      ],
                      [
                        13,
                        96,
                        24,
                        11
                      ],
                      [
                        4,
                        4,
                        122,
                        14
                      ],
                      [
                        3,
                        10,
                        9,
                        122
                      ]
                    ],
                    "correct": 447,
                    "counts": [
                      127,
                      115,
                      176,
                      158
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 7.986111111111111,
                      "cross_errors_saved": -88,
                      "feet_tongue_direct": 90.97222222222223,
                      "foot_tongue_auc": 97.82021604938272,
                      "group_accuracy": 84.72222222222223,
                      "group_errors": 88,
                      "hand_auc": 95.60667438271605,
                      "hand_pred_pct": 42.013888888888886,
                      "hand_to_other": 67,
                      "left_hits": 107,
                      "nll_group": 0.3519829663478956,
                      "nll_within": 0.23746700364684387,
                      "other_to_hand": 21,
                      "right_hits": 96,
                      "true_hand_direct": 89.93055555555556,
                      "within_auc": 96.71344521604938,
                      "within_blocked": 74,
                      "within_correct": 521,
                      "within_errors_saved": -41
                    },
                    "macro_f1_pct": 77.53569144648145,
                    "minimum_count_errors": 46,
                    "nll": 0.5894499699947394,
                    "pairwise_auc": {
                      "0-1": 0.9560667438271605,
                      "0-2": 0.9710165895061729,
                      "0-3": 0.9764660493827161,
                      "1-2": 0.9586709104938271,
                      "1-3": 0.9663869598765432,
                      "2-3": 0.9782021604938271
                    },
                    "recall_pct": {
                      "0": 74.30555555555556,
                      "1": 66.66666666666667,
                      "2": 84.72222222222223,
                      "3": 84.72222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.3090865664691475,
                    "confusion": [
                      [
                        99,
                        15,
                        22,
                        8
                      ],
                      [
                        9,
                        95,
                        30,
                        10
                      ],
                      [
                        3,
                        8,
                        128,
                        5
                      ],
                      [
                        4,
                        11,
                        10,
                        119
                      ]
                    ],
                    "correct": 441,
                    "counts": [
                      115,
                      129,
                      190,
                      142
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 7.638888888888889,
                      "cross_errors_saved": -96,
                      "feet_tongue_direct": 93.05555555555556,
                      "foot_tongue_auc": 98.2301311728395,
                      "group_accuracy": 83.33333333333333,
                      "group_errors": 96,
                      "hand_auc": 94.75790895061728,
                      "hand_pred_pct": 42.361111111111114,
                      "hand_to_other": 70,
                      "left_hits": 99,
                      "nll_group": 0.3510121590165935,
                      "nll_within": 0.23405232719798205,
                      "other_to_hand": 26,
                      "right_hits": 95,
                      "true_hand_direct": 86.45833333333333,
                      "within_auc": 96.49402006172839,
                      "within_blocked": 76,
                      "within_correct": 517,
                      "within_errors_saved": -39
                    },
                    "macro_f1_pct": 76.4771089621389,
                    "minimum_count_errors": 46,
                    "nll": 0.5850644862145755,
                    "pairwise_auc": {
                      "0-1": 0.9475790895061729,
                      "0-2": 0.9735725308641975,
                      "0-3": 0.9769483024691358,
                      "1-2": 0.9527874228395061,
                      "1-3": 0.9713059413580247,
                      "2-3": 0.9823013117283951
                    },
                    "recall_pct": {
                      "0": 68.75,
                      "1": 65.97222222222223,
                      "2": 88.88888888888889,
                      "3": 82.63888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "G": {
                    "brier": 0.2992247650838113,
                    "confusion": [
                      [
                        110,
                        6,
                        19,
                        9
                      ],
                      [
                        16,
                        94,
                        30,
                        4
                      ],
                      [
                        2,
                        5,
                        134,
                        3
                      ],
                      [
                        4,
                        9,
                        10,
                        121
                      ]
                    ],
                    "correct": 459,
                    "counts": [
                      132,
                      114,
                      193,
                      137
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 7.291666666666667,
                      "cross_errors_saved": -82,
                      "feet_tongue_direct": 94.09722222222223,
                      "foot_tongue_auc": 98.30246913580247,
                      "group_accuracy": 85.76388888888889,
                      "group_errors": 82,
                      "hand_auc": 94.83989197530865,
                      "hand_pred_pct": 42.708333333333336,
                      "hand_to_other": 62,
                      "left_hits": 110,
                      "nll_group": 0.32218082091279626,
                      "nll_within": 0.23758434404558504,
                      "other_to_hand": 20,
                      "right_hits": 94,
                      "true_hand_direct": 87.15277777777777,
                      "within_auc": 96.57118055555556,
                      "within_blocked": 63,
                      "within_correct": 522,
                      "within_errors_saved": -35
                    },
                    "macro_f1_pct": 79.55614524375243,
                    "minimum_count_errors": 49,
                    "nll": 0.5597651649583812,
                    "pairwise_auc": {
                      "0-1": 0.9483989197530864,
                      "0-2": 0.9771894290123457,
                      "0-3": 0.9802758487654321,
                      "1-2": 0.9587191358024691,
                      "1-3": 0.9720775462962963,
                      "2-3": 0.9830246913580247
                    },
                    "recall_pct": {
                      "0": 76.38888888888889,
                      "1": 65.27777777777777,
                      "2": 93.05555555555556,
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
                    "brier": 0.33616733397197696,
                    "confusion": [
                      [
                        129,
                        3,
                        5,
                        7
                      ],
                      [
                        44,
                        81,
                        12,
                        7
                      ],
                      [
                        20,
                        3,
                        114,
                        7
                      ],
                      [
                        11,
                        5,
                        8,
                        120
                      ]
                    ],
                    "correct": 444,
                    "counts": [
                      204,
                      92,
                      139,
                      141
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.3888888888888888,
                      "cross_errors_saved": -70,
                      "feet_tongue_direct": 91.66666666666667,
                      "foot_tongue_auc": 97.13059413580247,
                      "group_accuracy": 87.84722222222223,
                      "group_errors": 70,
                      "hand_auc": 94.87364969135803,
                      "hand_pred_pct": 51.388888888888886,
                      "hand_to_other": 31,
                      "left_hits": 129,
                      "nll_group": 0.33496750482317367,
                      "nll_within": 0.3109324759853864,
                      "other_to_hand": 39,
                      "right_hits": 81,
                      "true_hand_direct": 81.94444444444444,
                      "within_auc": 96.00212191358025,
                      "within_blocked": 56,
                      "within_correct": 500,
                      "within_errors_saved": -62
                    },
                    "macro_f1_pct": 76.88947404290434,
                    "minimum_count_errors": 60,
                    "nll": 0.6458999808085601,
                    "pairwise_auc": {
                      "0-1": 0.9487364969135802,
                      "0-2": 0.9759837962962963,
                      "0-3": 0.9672550154320988,
                      "1-2": 0.9820601851851852,
                      "1-3": 0.9717881944444444,
                      "2-3": 0.9713059413580247
                    },
                    "recall_pct": {
                      "0": 89.58333333333333,
                      "1": 56.25,
                      "2": 79.16666666666667,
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
                    "brier": 0.3197940458187186,
                    "confusion": [
                      [
                        96,
                        13,
                        23,
                        12
                      ],
                      [
                        9,
                        93,
                        32,
                        10
                      ],
                      [
                        2,
                        7,
                        130,
                        5
                      ],
                      [
                        4,
                        10,
                        10,
                        120
                      ]
                    ],
                    "correct": 439,
                    "counts": [
                      111,
                      123,
                      195,
                      147
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 9.375,
                      "cross_errors_saved": -100,
                      "feet_tongue_direct": 93.05555555555556,
                      "foot_tongue_auc": 98.2301311728395,
                      "group_accuracy": 82.63888888888889,
                      "group_errors": 100,
                      "hand_auc": 94.75790895061728,
                      "hand_pred_pct": 40.625,
                      "hand_to_other": 77,
                      "left_hits": 96,
                      "nll_group": 0.36902810220665017,
                      "nll_within": 0.23405232719798205,
                      "other_to_hand": 23,
                      "right_hits": 93,
                      "true_hand_direct": 86.45833333333333,
                      "within_auc": 96.49402006172839,
                      "within_blocked": 78,
                      "within_correct": 517,
                      "within_errors_saved": -37
                    },
                    "macro_f1_pct": 76.03185774780938,
                    "minimum_count_errors": 54,
                    "nll": 0.6030804294046322,
                    "pairwise_auc": {
                      "0-1": 0.9475790895061729,
                      "0-2": 0.9735725308641975,
                      "0-3": 0.9769483024691358,
                      "1-2": 0.9527874228395061,
                      "1-3": 0.9713059413580247,
                      "2-3": 0.9823013117283951
                    },
                    "recall_pct": {
                      "0": 66.66666666666667,
                      "1": 64.58333333333333,
                      "2": 90.27777777777777,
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
                "seed15-outer3": {
                  "A": {
                    "brier": 0.5357132284287637,
                    "confusion": [
                      [
                        97,
                        16,
                        30,
                        1
                      ],
                      [
                        32,
                        74,
                        32,
                        6
                      ],
                      [
                        27,
                        20,
                        93,
                        4
                      ],
                      [
                        26,
                        21,
                        26,
                        71
                      ]
                    ],
                    "correct": 335,
                    "counts": [
                      182,
                      131,
                      181,
                      82
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 4.340277777777778,
                      "cross_errors_saved": -163,
                      "feet_tongue_direct": 82.63888888888889,
                      "foot_tongue_auc": 91.23746141975309,
                      "group_accuracy": 71.70138888888889,
                      "group_errors": 163,
                      "hand_auc": 87.22029320987654,
                      "hand_pred_pct": 54.34027777777778,
                      "hand_to_other": 69,
                      "left_hits": 97,
                      "nll_group": 0.5216742786314303,
                      "nll_within": 0.44483193657073766,
                      "other_to_hand": 94,
                      "right_hits": 74,
                      "true_hand_direct": 77.43055555555556,
                      "within_auc": 89.22887731481481,
                      "within_blocked": 126,
                      "within_correct": 461,
                      "within_errors_saved": -78
                    },
                    "macro_f1_pct": 58.347502977504604,
                    "minimum_count_errors": 75,
                    "nll": 0.9665062152021682,
                    "pairwise_auc": {
                      "0-1": 0.8722029320987654,
                      "0-2": 0.865210262345679,
                      "0-3": 0.9424189814814815,
                      "1-2": 0.8508391203703703,
                      "1-3": 0.9073591820987654,
                      "2-3": 0.9123746141975309
                    },
                    "recall_pct": {
                      "0": 67.36111111111111,
                      "1": 51.388888888888886,
                      "2": 64.58333333333333,
                      "3": 49.30555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.5753158653214777,
                    "confusion": [
                      [
                        95,
                        19,
                        30,
                        0
                      ],
                      [
                        35,
                        84,
                        23,
                        2
                      ],
                      [
                        27,
                        28,
                        83,
                        6
                      ],
                      [
                        38,
                        31,
                        25,
                        50
                      ]
                    ],
                    "correct": 312,
                    "counts": [
                      195,
                      162,
                      161,
                      58
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 11.979166666666666,
                      "cross_errors_saved": -179,
                      "feet_tongue_direct": 78.81944444444444,
                      "foot_tongue_auc": 90.78896604938272,
                      "group_accuracy": 68.92361111111111,
                      "group_errors": 179,
                      "hand_auc": 85.80729166666667,
                      "hand_pred_pct": 61.979166666666664,
                      "hand_to_other": 55,
                      "left_hits": 95,
                      "nll_group": 0.5680136809080122,
                      "nll_within": 0.4706616669068668,
                      "other_to_hand": 124,
                      "right_hits": 84,
                      "true_hand_direct": 77.43055555555556,
                      "within_auc": 88.2981288580247,
                      "within_blocked": 138,
                      "within_correct": 450,
                      "within_errors_saved": -85
                    },
                    "macro_f1_pct": 53.720084606919485,
                    "minimum_count_errors": 86,
                    "nll": 1.038675347814879,
                    "pairwise_auc": {
                      "0-1": 0.8580729166666666,
                      "0-2": 0.8536844135802469,
                      "0-3": 0.9439139660493827,
                      "1-2": 0.8427372685185185,
                      "1-3": 0.8927951388888888,
                      "2-3": 0.9078896604938271
                    },
                    "recall_pct": {
                      "0": 65.97222222222223,
                      "1": 58.333333333333336,
                      "2": 57.638888888888886,
                      "3": 34.72222222222222
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "G": {
                    "brier": 0.6006651723820416,
                    "confusion": [
                      [
                        80,
                        17,
                        47,
                        0
                      ],
                      [
                        33,
                        62,
                        42,
                        7
                      ],
                      [
                        19,
                        16,
                        107,
                        2
                      ],
                      [
                        23,
                        21,
                        47,
                        53
                      ]
                    ],
                    "correct": 302,
                    "counts": [
                      155,
                      116,
                      243,
                      62
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.951388888888889,
                      "cross_errors_saved": -175,
                      "feet_tongue_direct": 73.95833333333333,
                      "foot_tongue_auc": 87.57716049382717,
                      "group_accuracy": 69.61805555555556,
                      "group_errors": 175,
                      "hand_auc": 85.20929783950618,
                      "hand_pred_pct": 47.048611111111114,
                      "hand_to_other": 96,
                      "left_hits": 80,
                      "nll_group": 0.5457646515085057,
                      "nll_within": 0.5488573116968412,
                      "other_to_hand": 79,
                      "right_hits": 62,
                      "true_hand_direct": 77.77777777777777,
                      "within_auc": 86.39322916666667,
                      "within_blocked": 135,
                      "within_correct": 437,
                      "within_errors_saved": -99
                    },
                    "macro_f1_pct": 51.98937042006927,
                    "minimum_count_errors": 110,
                    "nll": 1.094621963205347,
                    "pairwise_auc": {
                      "0-1": 0.8520929783950617,
                      "0-2": 0.8425925925925926,
                      "0-3": 0.9513406635802469,
                      "1-2": 0.8391685956790124,
                      "1-3": 0.8747588734567902,
                      "2-3": 0.8757716049382716
                    },
                    "recall_pct": {
                      "0": 55.55555555555556,
                      "1": 43.05555555555556,
                      "2": 74.30555555555556,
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
                    "brier": 0.5899544445797624,
                    "confusion": [
                      [
                        52,
                        30,
                        57,
                        5
                      ],
                      [
                        9,
                        91,
                        40,
                        4
                      ],
                      [
                        9,
                        19,
                        103,
                        13
                      ],
                      [
                        6,
                        32,
                        41,
                        65
                      ]
                    ],
                    "correct": 311,
                    "counts": [
                      76,
                      172,
                      241,
                      87
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 6.944444444444445,
                      "cross_errors_saved": -172,
                      "feet_tongue_direct": 75.34722222222223,
                      "foot_tongue_auc": 85.99054783950618,
                      "group_accuracy": 70.13888888888889,
                      "group_errors": 172,
                      "hand_auc": 82.21932870370371,
                      "hand_pred_pct": 43.05555555555556,
                      "hand_to_other": 106,
                      "left_hits": 52,
                      "nll_group": 0.5462494715080534,
                      "nll_within": 0.5236397095862816,
                      "other_to_hand": 66,
                      "right_hits": 91,
                      "true_hand_direct": 73.61111111111111,
                      "within_auc": 84.10493827160494,
                      "within_blocked": 118,
                      "within_correct": 429,
                      "within_errors_saved": -93
                    },
                    "macro_f1_pct": 53.662803441284446,
                    "minimum_count_errors": 125,
                    "nll": 1.069889181094335,
                    "pairwise_auc": {
                      "0-1": 0.8221932870370371,
                      "0-2": 0.8114872685185185,
                      "0-3": 0.9148341049382716,
                      "1-2": 0.8492476851851852,
                      "1-3": 0.8912519290123457,
                      "2-3": 0.8599054783950617
                    },
                    "recall_pct": {
                      "0": 36.111111111111114,
                      "1": 63.19444444444444,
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
                  "S": {
                    "brier": 0.5662425519952234,
                    "confusion": [
                      [
                        82,
                        17,
                        45,
                        0
                      ],
                      [
                        31,
                        77,
                        32,
                        4
                      ],
                      [
                        22,
                        17,
                        99,
                        6
                      ],
                      [
                        30,
                        23,
                        33,
                        58
                      ]
                    ],
                    "correct": 316,
                    "counts": [
                      165,
                      134,
                      209,
                      68
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.9097222222222223,
                      "cross_errors_saved": -173,
                      "feet_tongue_direct": 78.81944444444444,
                      "foot_tongue_auc": 90.78896604938272,
                      "group_accuracy": 69.96527777777777,
                      "group_errors": 173,
                      "hand_auc": 85.80729166666667,
                      "hand_pred_pct": 51.90972222222222,
                      "hand_to_other": 81,
                      "left_hits": 82,
                      "nll_group": 0.5463605126580146,
                      "nll_within": 0.47066166690686667,
                      "other_to_hand": 92,
                      "right_hits": 77,
                      "true_hand_direct": 77.43055555555556,
                      "within_auc": 88.2981288580247,
                      "within_blocked": 134,
                      "within_correct": 450,
                      "within_errors_saved": -87
                    },
                    "macro_f1_pct": 54.81943745008612,
                    "minimum_count_errors": 86,
                    "nll": 1.0170221795648813,
                    "pairwise_auc": {
                      "0-1": 0.8580729166666666,
                      "0-2": 0.8536844135802469,
                      "0-3": 0.9439139660493827,
                      "1-2": 0.8427372685185185,
                      "1-3": 0.8927951388888888,
                      "2-3": 0.9078896604938271
                    },
                    "recall_pct": {
                      "0": 56.94444444444444,
                      "1": 53.47222222222222,
                      "2": 68.75,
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
                "seed15-outer4": {
                  "A": {
                    "brier": 0.5913483003024035,
                    "confusion": [
                      [
                        131,
                        9,
                        1,
                        3
                      ],
                      [
                        12,
                        125,
                        2,
                        5
                      ],
                      [
                        40,
                        63,
                        37,
                        4
                      ],
                      [
                        45,
                        72,
                        2,
                        25
                      ]
                    ],
                    "correct": 318,
                    "counts": [
                      228,
                      269,
                      42,
                      37
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 36.28472222222222,
                      "cross_errors_saved": -231,
                      "feet_tongue_direct": 83.33333333333333,
                      "foot_tongue_auc": 91.5895061728395,
                      "group_accuracy": 59.895833333333336,
                      "group_errors": 231,
                      "hand_auc": 97.01485339506173,
                      "hand_pred_pct": 86.28472222222223,
                      "hand_to_other": 11,
                      "left_hits": 131,
                      "nll_group": 0.8458578157593709,
                      "nll_within": 0.3098728986365375,
                      "other_to_hand": 220,
                      "right_hits": 125,
                      "true_hand_direct": 90.97222222222223,
                      "within_auc": 94.30217978395062,
                      "within_blocked": 184,
                      "within_correct": 502,
                      "within_errors_saved": -27
                    },
                    "macro_f1_pct": 49.59301270175944,
                    "minimum_count_errors": 209,
                    "nll": 1.1557307143959086,
                    "pairwise_auc": {
                      "0-1": 0.9701485339506173,
                      "0-2": 0.9371624228395061,
                      "0-3": 0.8535879629629629,
                      "1-2": 0.9103491512345679,
                      "1-3": 0.7951871141975309,
                      "2-3": 0.9158950617283951
                    },
                    "recall_pct": {
                      "0": 90.97222222222223,
                      "1": 86.80555555555556,
                      "2": 25.694444444444443,
                      "3": 17.36111111111111
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.6110906444923724,
                    "confusion": [
                      [
                        133,
                        10,
                        1,
                        0
                      ],
                      [
                        14,
                        126,
                        1,
                        3
                      ],
                      [
                        50,
                        58,
                        32,
                        4
                      ],
                      [
                        51,
                        70,
                        0,
                        23
                      ]
                    ],
                    "correct": 314,
                    "counts": [
                      248,
                      264,
                      34,
                      30
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 38.888888888888886,
                      "cross_errors_saved": -234,
                      "feet_tongue_direct": 85.76388888888889,
                      "foot_tongue_auc": 92.42380401234568,
                      "group_accuracy": 59.375,
                      "group_errors": 234,
                      "hand_auc": 97.33314043209876,
                      "hand_pred_pct": 88.88888888888889,
                      "hand_to_other": 5,
                      "left_hits": 133,
                      "nll_group": 0.9163550804390379,
                      "nll_within": 0.30439700788659557,
                      "other_to_hand": 229,
                      "right_hits": 126,
                      "true_hand_direct": 90.97222222222223,
                      "within_auc": 94.87847222222223,
                      "within_blocked": 195,
                      "within_correct": 509,
                      "within_errors_saved": -28
                    },
                    "macro_f1_pct": 48.00342163211662,
                    "minimum_count_errors": 224,
                    "nll": 1.2207520883256333,
                    "pairwise_auc": {
                      "0-1": 0.9733314043209876,
                      "0-2": 0.9290605709876543,
                      "0-3": 0.8590374228395061,
                      "1-2": 0.9271797839506173,
                      "1-3": 0.7876639660493827,
                      "2-3": 0.9242380401234568
                    },
                    "recall_pct": {
                      "0": 92.36111111111111,
                      "1": 87.5,
                      "2": 22.22222222222222,
                      "3": 15.972222222222221
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "G": {
                    "brier": 0.5777423791471095,
                    "confusion": [
                      [
                        136,
                        3,
                        2,
                        3
                      ],
                      [
                        17,
                        118,
                        3,
                        6
                      ],
                      [
                        61,
                        35,
                        42,
                        6
                      ],
                      [
                        65,
                        47,
                        2,
                        30
                      ]
                    ],
                    "correct": 326,
                    "counts": [
                      279,
                      203,
                      49,
                      45
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 33.68055555555556,
                      "cross_errors_saved": -222,
                      "feet_tongue_direct": 83.33333333333333,
                      "foot_tongue_auc": 92.03317901234568,
                      "group_accuracy": 61.458333333333336,
                      "group_errors": 222,
                      "hand_auc": 97.48263888888889,
                      "hand_pred_pct": 83.68055555555556,
                      "hand_to_other": 14,
                      "left_hits": 136,
                      "nll_group": 0.8178564805458788,
                      "nll_within": 0.30854602554062227,
                      "other_to_hand": 208,
                      "right_hits": 118,
                      "true_hand_direct": 91.31944444444444,
                      "within_auc": 94.75790895061728,
                      "within_blocked": 177,
                      "within_correct": 503,
                      "within_errors_saved": -28
                    },
                    "macro_f1_pct": 51.89586891463569,
                    "minimum_count_errors": 194,
                    "nll": 1.126402506086501,
                    "pairwise_auc": {
                      "0-1": 0.9748263888888888,
                      "0-2": 0.9251543209876543,
                      "0-3": 0.8582175925925926,
                      "1-2": 0.9162326388888888,
                      "1-3": 0.8150077160493827,
                      "2-3": 0.9203317901234568
                    },
                    "recall_pct": {
                      "0": 94.44444444444444,
                      "1": 81.94444444444444,
                      "2": 29.166666666666668,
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
                    "brier": 0.6580702351100424,
                    "confusion": [
                      [
                        129,
                        14,
                        0,
                        1
                      ],
                      [
                        25,
                        115,
                        0,
                        4
                      ],
                      [
                        71,
                        59,
                        13,
                        1
                      ],
                      [
                        63,
                        68,
                        0,
                        13
                      ]
                    ],
                    "correct": 270,
                    "counts": [
                      288,
                      256,
                      13,
                      19
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 44.44444444444444,
                      "cross_errors_saved": -266,
                      "feet_tongue_direct": 82.63888888888889,
                      "foot_tongue_auc": 89.74729938271605,
                      "group_accuracy": 53.81944444444444,
                      "group_errors": 266,
                      "hand_auc": 94.09722222222223,
                      "hand_pred_pct": 94.44444444444444,
                      "hand_to_other": 5,
                      "left_hits": 129,
                      "nll_group": 0.8706289998706032,
                      "nll_within": 0.3960963758140943,
                      "other_to_hand": 261,
                      "right_hits": 115,
                      "true_hand_direct": 85.76388888888889,
                      "within_auc": 91.92226080246914,
                      "within_blocked": 215,
                      "within_correct": 485,
                      "within_errors_saved": -40
                    },
                    "macro_f1_pct": 37.43341300544027,
                    "minimum_count_errors": 256,
                    "nll": 1.2667253756846975,
                    "pairwise_auc": {
                      "0-1": 0.9409722222222222,
                      "0-2": 0.9310378086419753,
                      "0-3": 0.8506462191358025,
                      "1-2": 0.8994984567901234,
                      "1-3": 0.7757523148148148,
                      "2-3": 0.8974729938271605
                    },
                    "recall_pct": {
                      "0": 89.58333333333333,
                      "1": 79.86111111111111,
                      "2": 9.027777777777779,
                      "3": 9.027777777777779
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.5733955916013761,
                    "confusion": [
                      [
                        133,
                        10,
                        1,
                        0
                      ],
                      [
                        13,
                        123,
                        1,
                        7
                      ],
                      [
                        42,
                        54,
                        44,
                        4
                      ],
                      [
                        49,
                        65,
                        1,
                        29
                      ]
                    ],
                    "correct": 329,
                    "counts": [
                      237,
                      252,
                      47,
                      40
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 34.895833333333336,
                      "cross_errors_saved": -219,
                      "feet_tongue_direct": 85.76388888888889,
                      "foot_tongue_auc": 92.42380401234568,
                      "group_accuracy": 61.979166666666664,
                      "group_errors": 219,
                      "hand_auc": 97.33314043209876,
                      "hand_pred_pct": 84.89583333333333,
                      "hand_to_other": 9,
                      "left_hits": 133,
                      "nll_group": 0.8212709718111311,
                      "nll_within": 0.3043970078865955,
                      "other_to_hand": 210,
                      "right_hits": 123,
                      "true_hand_direct": 90.97222222222223,
                      "within_auc": 94.87847222222223,
                      "within_blocked": 180,
                      "within_correct": 509,
                      "within_errors_saved": -28
                    },
                    "macro_f1_pct": 52.383130661711384,
                    "minimum_count_errors": 201,
                    "nll": 1.1256679796977265,
                    "pairwise_auc": {
                      "0-1": 0.9733314043209876,
                      "0-2": 0.9290605709876543,
                      "0-3": 0.8590374228395061,
                      "1-2": 0.9271797839506173,
                      "1-3": 0.7876639660493827,
                      "2-3": 0.9242380401234568
                    },
                    "recall_pct": {
                      "0": 92.36111111111111,
                      "1": 85.41666666666667,
                      "2": 30.555555555555557,
                      "3": 20.13888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed15-outer5": {
                  "A": {
                    "brier": 0.8201221988436567,
                    "confusion": [
                      [
                        35,
                        8,
                        30,
                        71
                      ],
                      [
                        4,
                        25,
                        39,
                        76
                      ],
                      [
                        4,
                        2,
                        91,
                        47
                      ],
                      [
                        4,
                        4,
                        11,
                        125
                      ]
                    ],
                    "correct": 276,
                    "counts": [
                      47,
                      39,
                      171,
                      319
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 35.06944444444444,
                      "cross_errors_saved": -230,
                      "feet_tongue_direct": 77.77777777777777,
                      "foot_tongue_auc": 87.38425925925925,
                      "group_accuracy": 60.06944444444444,
                      "group_errors": 230,
                      "hand_auc": 91.2229938271605,
                      "hand_pred_pct": 14.930555555555555,
                      "hand_to_other": 216,
                      "left_hits": 35,
                      "nll_group": 1.7045818103264547,
                      "nll_within": 0.5923398236931843,
                      "other_to_hand": 14,
                      "right_hits": 25,
                      "true_hand_direct": 82.98611111111111,
                      "within_auc": 89.30362654320987,
                      "within_blocked": 187,
                      "within_correct": 463,
                      "within_errors_saved": -70
                    },
                    "macro_f1_pct": 43.93626928865517,
                    "minimum_count_errors": 202,
                    "nll": 2.296921634019639,
                    "pairwise_auc": {
                      "0-1": 0.9122299382716049,
                      "0-2": 0.8907696759259259,
                      "0-3": 0.8697434413580247,
                      "1-2": 0.828125,
                      "1-3": 0.8215181327160493,
                      "2-3": 0.8738425925925926
                    },
                    "recall_pct": {
                      "0": 24.305555555555557,
                      "1": 17.36111111111111,
                      "2": 63.19444444444444,
                      "3": 86.80555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.7588946821974486,
                    "confusion": [
                      [
                        51,
                        7,
                        20,
                        66
                      ],
                      [
                        3,
                        34,
                        34,
                        73
                      ],
                      [
                        4,
                        6,
                        92,
                        42
                      ],
                      [
                        4,
                        4,
                        14,
                        122
                      ]
                    ],
                    "correct": 299,
                    "counts": [
                      62,
                      51,
                      160,
                      303
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 30.381944444444443,
                      "cross_errors_saved": -211,
                      "feet_tongue_direct": 78.125,
                      "foot_tongue_auc": 87.72183641975309,
                      "group_accuracy": 63.36805555555556,
                      "group_errors": 211,
                      "hand_auc": 93.3738425925926,
                      "hand_pred_pct": 19.618055555555557,
                      "hand_to_other": 193,
                      "left_hits": 51,
                      "nll_group": 1.4585910951062044,
                      "nll_within": 0.5688629499618538,
                      "other_to_hand": 18,
                      "right_hits": 34,
                      "true_hand_direct": 86.11111111111111,
                      "within_auc": 90.54783950617283,
                      "within_blocked": 174,
                      "within_correct": 473,
                      "within_errors_saved": -66
                    },
                    "macro_f1_pct": 49.87470088049491,
                    "minimum_count_errors": 175,
                    "nll": 2.027454045068058,
                    "pairwise_auc": {
                      "0-1": 0.9337384259259259,
                      "0-2": 0.888647762345679,
                      "0-3": 0.8679108796296297,
                      "1-2": 0.8461130401234568,
                      "1-3": 0.8440393518518519,
                      "2-3": 0.8772183641975309
                    },
                    "recall_pct": {
                      "0": 35.416666666666664,
                      "1": 23.61111111111111,
                      "2": 63.888888888888886,
                      "3": 84.72222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "G": {
                    "brier": 0.8322720321955619,
                    "confusion": [
                      [
                        33,
                        5,
                        31,
                        75
                      ],
                      [
                        3,
                        23,
                        37,
                        81
                      ],
                      [
                        2,
                        3,
                        95,
                        44
                      ],
                      [
                        3,
                        3,
                        11,
                        127
                      ]
                    ],
                    "correct": 278,
                    "counts": [
                      41,
                      34,
                      174,
                      327
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 36.979166666666664,
                      "cross_errors_saved": -235,
                      "feet_tongue_direct": 79.16666666666667,
                      "foot_tongue_auc": 86.81037808641975,
                      "group_accuracy": 59.201388888888886,
                      "group_errors": 235,
                      "hand_auc": 91.09278549382717,
                      "hand_pred_pct": 13.020833333333334,
                      "hand_to_other": 224,
                      "left_hits": 33,
                      "nll_group": 1.8159037402306606,
                      "nll_within": 0.6378227620165168,
                      "other_to_hand": 11,
                      "right_hits": 23,
                      "true_hand_direct": 81.94444444444444,
                      "within_auc": 88.95158179012346,
                      "within_blocked": 186,
                      "within_correct": 464,
                      "within_errors_saved": -63
                    },
                    "macro_f1_pct": 43.79865328533177,
                    "minimum_count_errors": 213,
                    "nll": 2.4537265022471773,
                    "pairwise_auc": {
                      "0-1": 0.9109278549382716,
                      "0-2": 0.8936149691358025,
                      "0-3": 0.8693576388888888,
                      "1-2": 0.8342496141975309,
                      "1-3": 0.8089313271604939,
                      "2-3": 0.8681037808641975
                    },
                    "recall_pct": {
                      "0": 22.916666666666668,
                      "1": 15.972222222222221,
                      "2": 65.97222222222223,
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
                    "brier": 0.850312442808755,
                    "confusion": [
                      [
                        32,
                        9,
                        39,
                        64
                      ],
                      [
                        5,
                        23,
                        47,
                        69
                      ],
                      [
                        4,
                        4,
                        92,
                        44
                      ],
                      [
                        7,
                        4,
                        20,
                        113
                      ]
                    ],
                    "correct": 260,
                    "counts": [
                      48,
                      40,
                      198,
                      290
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 34.72222222222222,
                      "cross_errors_saved": -238,
                      "feet_tongue_direct": 75.69444444444444,
                      "foot_tongue_auc": 82.55208333333333,
                      "group_accuracy": 58.68055555555556,
                      "group_errors": 238,
                      "hand_auc": 86.61265432098766,
                      "hand_pred_pct": 15.277777777777779,
                      "hand_to_other": 219,
                      "left_hits": 32,
                      "nll_group": 1.6128175313902762,
                      "nll_within": 0.6408349028650868,
                      "other_to_hand": 19,
                      "right_hits": 23,
                      "true_hand_direct": 79.16666666666667,
                      "within_auc": 84.5823688271605,
                      "within_blocked": 186,
                      "within_correct": 446,
                      "within_errors_saved": -78
                    },
                    "macro_f1_pct": 41.05205891071765,
                    "minimum_count_errors": 200,
                    "nll": 2.253652434255363,
                    "pairwise_auc": {
                      "0-1": 0.8661265432098766,
                      "0-2": 0.8848861882716049,
                      "0-3": 0.8419174382716049,
                      "1-2": 0.8338155864197531,
                      "1-3": 0.8037229938271605,
                      "2-3": 0.8255208333333334
                    },
                    "recall_pct": {
                      "0": 22.22222222222222,
                      "1": 15.972222222222221,
                      "2": 63.888888888888886,
                      "3": 78.47222222222223
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.7839233795146476,
                    "confusion": [
                      [
                        43,
                        6,
                        24,
                        71
                      ],
                      [
                        3,
                        32,
                        35,
                        74
                      ],
                      [
                        3,
                        4,
                        94,
                        43
                      ],
                      [
                        3,
                        4,
                        15,
                        122
                      ]
                    ],
                    "correct": 291,
                    "counts": [
                      52,
                      46,
                      168,
                      310
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 32.986111111111114,
                      "cross_errors_saved": -218,
                      "feet_tongue_direct": 78.125,
                      "foot_tongue_auc": 87.72183641975309,
                      "group_accuracy": 62.15277777777778,
                      "group_errors": 218,
                      "hand_auc": 93.3738425925926,
                      "hand_pred_pct": 17.01388888888889,
                      "hand_to_other": 204,
                      "left_hits": 43,
                      "nll_group": 1.5741516498683934,
                      "nll_within": 0.5688629499618538,
                      "other_to_hand": 14,
                      "right_hits": 32,
                      "true_hand_direct": 86.11111111111111,
                      "within_auc": 90.54783950617283,
                      "within_blocked": 182,
                      "within_correct": 473,
                      "within_errors_saved": -67
                    },
                    "macro_f1_pct": 47.89066629880117,
                    "minimum_count_errors": 190,
                    "nll": 2.143014599830247,
                    "pairwise_auc": {
                      "0-1": 0.9337384259259259,
                      "0-2": 0.888647762345679,
                      "0-3": 0.8679108796296297,
                      "1-2": 0.8461130401234568,
                      "1-3": 0.8440393518518519,
                      "2-3": 0.8772183641975309
                    },
                    "recall_pct": {
                      "0": 29.86111111111111,
                      "1": 22.22222222222222,
                      "2": 65.27777777777777,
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
                "seed15-outer6": {
                  "A": {
                    "brier": 0.3867638844906469,
                    "confusion": [
                      [
                        121,
                        6,
                        11,
                        6
                      ],
                      [
                        11,
                        113,
                        7,
                        13
                      ],
                      [
                        29,
                        12,
                        97,
                        6
                      ],
                      [
                        26,
                        21,
                        6,
                        91
                      ]
                    ],
                    "correct": 422,
                    "counts": [
                      187,
                      152,
                      121,
                      116
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 8.854166666666666,
                      "cross_errors_saved": -125,
                      "feet_tongue_direct": 89.93055555555556,
                      "foot_tongue_auc": 96.77854938271605,
                      "group_accuracy": 78.29861111111111,
                      "group_errors": 125,
                      "hand_auc": 97.52604166666667,
                      "hand_pred_pct": 58.854166666666664,
                      "hand_to_other": 37,
                      "left_hits": 121,
                      "nll_group": 0.4897437423854086,
                      "nll_within": 0.22404576572927734,
                      "other_to_hand": 88,
                      "right_hits": 113,
                      "true_hand_direct": 92.01388888888889,
                      "within_auc": 97.15229552469135,
                      "within_blocked": 102,
                      "within_correct": 524,
                      "within_errors_saved": -29
                    },
                    "macro_f1_pct": 73.167670249626,
                    "minimum_count_errors": 51,
                    "nll": 0.7137895081146859,
                    "pairwise_auc": {
                      "0-1": 0.9752604166666666,
                      "0-2": 0.9089988425925926,
                      "0-3": 0.9445891203703703,
                      "1-2": 0.9480131172839507,
                      "1-3": 0.9182098765432098,
                      "2-3": 0.9677854938271605
                    },
                    "recall_pct": {
                      "0": 84.02777777777777,
                      "1": 78.47222222222223,
                      "2": 67.36111111111111,
                      "3": 63.19444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.3788537393164404,
                    "confusion": [
                      [
                        125,
                        4,
                        11,
                        4
                      ],
                      [
                        8,
                        116,
                        12,
                        8
                      ],
                      [
                        32,
                        12,
                        97,
                        3
                      ],
                      [
                        23,
                        30,
                        7,
                        84
                      ]
                    ],
                    "correct": 422,
                    "counts": [
                      188,
                      162,
                      127,
                      99
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 10.76388888888889,
                      "cross_errors_saved": -132,
                      "feet_tongue_direct": 89.93055555555556,
                      "foot_tongue_auc": 97.0871913580247,
                      "group_accuracy": 77.08333333333333,
                      "group_errors": 132,
                      "hand_auc": 98.0516975308642,
                      "hand_pred_pct": 60.763888888888886,
                      "hand_to_other": 35,
                      "left_hits": 125,
                      "nll_group": 0.4768942603399522,
                      "nll_within": 0.21074283818342615,
                      "other_to_hand": 97,
                      "right_hits": 116,
                      "true_hand_direct": 94.09722222222223,
                      "within_auc": 97.56944444444444,
                      "within_blocked": 108,
                      "within_correct": 530,
                      "within_errors_saved": -22
                    },
                    "macro_f1_pct": 72.96017915490597,
                    "minimum_count_errors": 62,
                    "nll": 0.6876370985233784,
                    "pairwise_auc": {
                      "0-1": 0.980516975308642,
                      "0-2": 0.9225983796296297,
                      "0-3": 0.9533179012345679,
                      "1-2": 0.94921875,
                      "1-3": 0.9291087962962963,
                      "2-3": 0.9708719135802469
                    },
                    "recall_pct": {
                      "0": 86.80555555555556,
                      "1": 80.55555555555556,
                      "2": 67.36111111111111,
                      "3": 58.333333333333336
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "G": {
                    "brier": 0.4029103958006137,
                    "confusion": [
                      [
                        123,
                        8,
                        11,
                        2
                      ],
                      [
                        15,
                        103,
                        14,
                        12
                      ],
                      [
                        41,
                        5,
                        93,
                        5
                      ],
                      [
                        29,
                        14,
                        8,
                        93
                      ]
                    ],
                    "correct": 412,
                    "counts": [
                      208,
                      130,
                      126,
                      112
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 8.680555555555555,
                      "cross_errors_saved": -128,
                      "feet_tongue_direct": 90.97222222222223,
                      "foot_tongue_auc": 96.73514660493827,
                      "group_accuracy": 77.77777777777777,
                      "group_errors": 128,
                      "hand_auc": 97.18846450617283,
                      "hand_pred_pct": 58.68055555555556,
                      "hand_to_other": 39,
                      "left_hits": 123,
                      "nll_group": 0.49566744169888644,
                      "nll_within": 0.23749777993436755,
                      "other_to_hand": 89,
                      "right_hits": 103,
                      "true_hand_direct": 89.23611111111111,
                      "within_auc": 96.96180555555556,
                      "within_blocked": 107,
                      "within_correct": 519,
                      "within_errors_saved": -36
                    },
                    "macro_f1_pct": 71.65349606926934,
                    "minimum_count_errors": 64,
                    "nll": 0.733165221633254,
                    "pairwise_auc": {
                      "0-1": 0.9718846450617284,
                      "0-2": 0.9042245370370371,
                      "0-3": 0.9530285493827161,
                      "1-2": 0.9513888888888888,
                      "1-3": 0.9210551697530864,
                      "2-3": 0.9673514660493827
                    },
                    "recall_pct": {
                      "0": 85.41666666666667,
                      "1": 71.52777777777777,
                      "2": 64.58333333333333,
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
                    "brier": 0.4608331151186999,
                    "confusion": [
                      [
                        120,
                        12,
                        6,
                        6
                      ],
                      [
                        18,
                        114,
                        3,
                        9
                      ],
                      [
                        43,
                        22,
                        74,
                        5
                      ],
                      [
                        26,
                        31,
                        3,
                        84
                      ]
                    ],
                    "correct": 392,
                    "counts": [
                      207,
                      179,
                      86,
                      104
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 17.01388888888889,
                      "cross_errors_saved": -146,
                      "feet_tongue_direct": 87.5,
                      "foot_tongue_auc": 94.70003858024691,
                      "group_accuracy": 74.65277777777777,
                      "group_errors": 146,
                      "hand_auc": 94.3528163580247,
                      "hand_pred_pct": 67.01388888888889,
                      "hand_to_other": 24,
                      "left_hits": 120,
                      "nll_group": 0.5392472953115744,
                      "nll_within": 0.32030344085414014,
                      "other_to_hand": 122,
                      "right_hits": 114,
                      "true_hand_direct": 87.84722222222223,
                      "within_auc": 94.5264274691358,
                      "within_blocked": 113,
                      "within_correct": 505,
                      "within_errors_saved": -38
                    },
                    "macro_f1_pct": 67.76351631025337,
                    "minimum_count_errors": 98,
                    "nll": 0.8595507361657145,
                    "pairwise_auc": {
                      "0-1": 0.9435281635802469,
                      "0-2": 0.8993055555555556,
                      "0-3": 0.9288194444444444,
                      "1-2": 0.9375,
                      "1-3": 0.9037905092592593,
                      "2-3": 0.9470003858024691
                    },
                    "recall_pct": {
                      "0": 83.33333333333333,
                      "1": 79.16666666666667,
                      "2": 51.388888888888886,
                      "3": 58.333333333333336
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.3711046209504365,
                    "confusion": [
                      [
                        124,
                        3,
                        12,
                        5
                      ],
                      [
                        7,
                        113,
                        15,
                        9
                      ],
                      [
                        28,
                        11,
                        101,
                        4
                      ],
                      [
                        21,
                        27,
                        8,
                        88
                      ]
                    ],
                    "correct": 426,
                    "counts": [
                      180,
                      154,
                      136,
                      106
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 7.986111111111111,
                      "cross_errors_saved": -128,
                      "feet_tongue_direct": 89.93055555555556,
                      "foot_tongue_auc": 97.0871913580247,
                      "group_accuracy": 77.77777777777777,
                      "group_errors": 128,
                      "hand_auc": 98.0516975308642,
                      "hand_pred_pct": 57.986111111111114,
                      "hand_to_other": 41,
                      "left_hits": 124,
                      "nll_group": 0.4626924515272055,
                      "nll_within": 0.21074283818342615,
                      "other_to_hand": 87,
                      "right_hits": 113,
                      "true_hand_direct": 94.09722222222223,
                      "within_auc": 97.56944444444444,
                      "within_blocked": 104,
                      "within_correct": 530,
                      "within_errors_saved": -22
                    },
                    "macro_f1_pct": 73.73124829847424,
                    "minimum_count_errors": 46,
                    "nll": 0.6734352897106316,
                    "pairwise_auc": {
                      "0-1": 0.980516975308642,
                      "0-2": 0.9225983796296297,
                      "0-3": 0.9533179012345679,
                      "1-2": 0.94921875,
                      "1-3": 0.9291087962962963,
                      "2-3": 0.9708719135802469
                    },
                    "recall_pct": {
                      "0": 86.11111111111111,
                      "1": 78.47222222222223,
                      "2": 70.13888888888889,
                      "3": 61.111111111111114
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  }
                },
                "seed15-outer7": {
                  "A": {
                    "brier": 0.398447220300854,
                    "confusion": [
                      [
                        92,
                        4,
                        16,
                        32
                      ],
                      [
                        1,
                        110,
                        14,
                        19
                      ],
                      [
                        14,
                        24,
                        85,
                        21
                      ],
                      [
                        0,
                        7,
                        17,
                        120
                      ]
                    ],
                    "correct": 407,
                    "counts": [
                      107,
                      145,
                      132,
                      192
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 6.25,
                      "cross_errors_saved": -126,
                      "feet_tongue_direct": 81.94444444444444,
                      "foot_tongue_auc": 91.21817129629629,
                      "group_accuracy": 78.125,
                      "group_errors": 126,
                      "hand_auc": 98.16261574074075,
                      "hand_pred_pct": 43.75,
                      "hand_to_other": 81,
                      "left_hits": 92,
                      "nll_group": 0.4742570391807356,
                      "nll_within": 0.30883961203820615,
                      "other_to_hand": 45,
                      "right_hits": 110,
                      "true_hand_direct": 94.09722222222223,
                      "within_auc": 94.69039351851852,
                      "within_blocked": 100,
                      "within_correct": 507,
                      "within_errors_saved": -43
                    },
                    "macro_f1_pct": 70.61352867738428,
                    "minimum_count_errors": 49,
                    "nll": 0.7830966512189418,
                    "pairwise_auc": {
                      "0-1": 0.9816261574074074,
                      "0-2": 0.9186921296296297,
                      "0-3": 0.9713059413580247,
                      "1-2": 0.9222608024691358,
                      "1-3": 0.9604552469135802,
                      "2-3": 0.9121817129629629
                    },
                    "recall_pct": {
                      "0": 63.888888888888886,
                      "1": 76.38888888888889,
                      "2": 59.02777777777778,
                      "3": 83.33333333333333
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.41594986126327577,
                    "confusion": [
                      [
                        92,
                        7,
                        10,
                        35
                      ],
                      [
                        0,
                        108,
                        12,
                        24
                      ],
                      [
                        14,
                        22,
                        79,
                        29
                      ],
                      [
                        0,
                        4,
                        14,
                        126
                      ]
                    ],
                    "correct": 405,
                    "counts": [
                      106,
                      141,
                      115,
                      214
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 7.118055555555555,
                      "cross_errors_saved": -121,
                      "feet_tongue_direct": 81.25,
                      "foot_tongue_auc": 92.56847993827161,
                      "group_accuracy": 78.99305555555556,
                      "group_errors": 121,
                      "hand_auc": 98.77507716049382,
                      "hand_pred_pct": 42.88194444444444,
                      "hand_to_other": 81,
                      "left_hits": 92,
                      "nll_group": 0.5106771048746529,
                      "nll_within": 0.3102055594251809,
                      "other_to_hand": 40,
                      "right_hits": 108,
                      "true_hand_direct": 94.79166666666667,
                      "within_auc": 95.67177854938272,
                      "within_blocked": 102,
                      "within_correct": 507,
                      "within_errors_saved": -50
                    },
                    "macro_f1_pct": 70.19609903514637,
                    "minimum_count_errors": 70,
                    "nll": 0.8208826642998338,
                    "pairwise_auc": {
                      "0-1": 0.9877507716049383,
                      "0-2": 0.9140625,
                      "0-3": 0.9724633487654321,
                      "1-2": 0.9211516203703703,
                      "1-3": 0.9724633487654321,
                      "2-3": 0.9256847993827161
                    },
                    "recall_pct": {
                      "0": 63.888888888888886,
                      "1": 75.0,
                      "2": 54.861111111111114,
                      "3": 87.5
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "G": {
                    "brier": 0.39399088373836766,
                    "confusion": [
                      [
                        91,
                        7,
                        13,
                        33
                      ],
                      [
                        1,
                        109,
                        8,
                        26
                      ],
                      [
                        12,
                        23,
                        83,
                        26
                      ],
                      [
                        0,
                        4,
                        9,
                        131
                      ]
                    ],
                    "correct": 414,
                    "counts": [
                      104,
                      143,
                      113,
                      216
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 7.118055555555555,
                      "cross_errors_saved": -119,
                      "feet_tongue_direct": 83.68055555555556,
                      "foot_tongue_auc": 93.97665895061728,
                      "group_accuracy": 79.34027777777777,
                      "group_errors": 119,
                      "hand_auc": 98.11439043209876,
                      "hand_pred_pct": 42.88194444444444,
                      "hand_to_other": 80,
                      "left_hits": 91,
                      "nll_group": 0.4699803600295309,
                      "nll_within": 0.31010397082857555,
                      "other_to_hand": 39,
                      "right_hits": 109,
                      "true_hand_direct": 93.05555555555556,
                      "within_auc": 96.04552469135803,
                      "within_blocked": 95,
                      "within_correct": 509,
                      "within_errors_saved": -43
                    },
                    "macro_f1_pct": 71.67862559849935,
                    "minimum_count_errors": 72,
                    "nll": 0.7800843308581066,
                    "pairwise_auc": {
                      "0-1": 0.9811439043209876,
                      "0-2": 0.9296875,
                      "0-3": 0.9728973765432098,
                      "1-2": 0.9357156635802469,
                      "1-3": 0.9735243055555556,
                      "2-3": 0.9397665895061729
                    },
                    "recall_pct": {
                      "0": 63.19444444444444,
                      "1": 75.69444444444444,
                      "2": 57.638888888888886,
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
                    "brier": 0.41986270016317817,
                    "confusion": [
                      [
                        84,
                        16,
                        17,
                        27
                      ],
                      [
                        0,
                        124,
                        8,
                        12
                      ],
                      [
                        3,
                        39,
                        75,
                        27
                      ],
                      [
                        0,
                        14,
                        14,
                        116
                      ]
                    ],
                    "correct": 399,
                    "counts": [
                      87,
                      193,
                      114,
                      182
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 1.3888888888888888,
                      "cross_errors_saved": -120,
                      "feet_tongue_direct": 82.63888888888889,
                      "foot_tongue_auc": 91.43036265432099,
                      "group_accuracy": 79.16666666666667,
                      "group_errors": 120,
                      "hand_auc": 97.4440586419753,
                      "hand_pred_pct": 48.611111111111114,
                      "hand_to_other": 64,
                      "left_hits": 84,
                      "nll_group": 0.4268037045450325,
                      "nll_within": 0.3642461780988785,
                      "other_to_hand": 56,
                      "right_hits": 124,
                      "true_hand_direct": 88.54166666666667,
                      "within_auc": 94.43721064814815,
                      "within_blocked": 94,
                      "within_correct": 493,
                      "within_errors_saved": -57
                    },
                    "macro_f1_pct": 68.90573905845284,
                    "minimum_count_errors": 87,
                    "nll": 0.791049882643911,
                    "pairwise_auc": {
                      "0-1": 0.9744405864197531,
                      "0-2": 0.9341724537037037,
                      "0-3": 0.9735243055555556,
                      "1-2": 0.9256365740740741,
                      "1-3": 0.9580439814814815,
                      "2-3": 0.9143036265432098
                    },
                    "recall_pct": {
                      "0": 58.333333333333336,
                      "1": 86.11111111111111,
                      "2": 52.083333333333336,
                      "3": 80.55555555555556
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "S": {
                    "brier": 0.4118969793607894,
                    "confusion": [
                      [
                        93,
                        7,
                        10,
                        34
                      ],
                      [
                        0,
                        109,
                        11,
                        24
                      ],
                      [
                        14,
                        24,
                        77,
                        29
                      ],
                      [
                        0,
                        4,
                        14,
                        126
                      ]
                    ],
                    "correct": 405,
                    "counts": [
                      107,
                      144,
                      112,
                      213
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 6.423611111111111,
                      "cross_errors_saved": -121,
                      "feet_tongue_direct": 81.25,
                      "foot_tongue_auc": 92.56847993827161,
                      "group_accuracy": 78.99305555555556,
                      "group_errors": 121,
                      "hand_auc": 98.77507716049382,
                      "hand_pred_pct": 43.576388888888886,
                      "hand_to_other": 79,
                      "left_hits": 93,
                      "nll_group": 0.5043072674784707,
                      "nll_within": 0.31020555942518097,
                      "other_to_hand": 42,
                      "right_hits": 109,
                      "true_hand_direct": 94.79166666666667,
                      "within_auc": 95.67177854938272,
                      "within_blocked": 102,
                      "within_correct": 507,
                      "within_errors_saved": -50
                    },
                    "macro_f1_pct": 70.13562884898316,
                    "minimum_count_errors": 69,
                    "nll": 0.8145128269036516,
                    "pairwise_auc": {
                      "0-1": 0.9877507716049383,
                      "0-2": 0.9140625,
                      "0-3": 0.9724633487654321,
                      "1-2": 0.9211516203703703,
                      "1-3": 0.9724633487654321,
                      "2-3": 0.9256847993827161
                    },
                    "recall_pct": {
                      "0": 64.58333333333333,
                      "1": 75.69444444444444,
                      "2": 53.47222222222222,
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
                "seed15-outer8": {
                  "A": {
                    "brier": 0.49296209498564875,
                    "confusion": [
                      [
                        97,
                        41,
                        5,
                        1
                      ],
                      [
                        4,
                        98,
                        23,
                        19
                      ],
                      [
                        7,
                        31,
                        82,
                        24
                      ],
                      [
                        6,
                        5,
                        14,
                        119
                      ]
                    ],
                    "correct": 396,
                    "counts": [
                      114,
                      175,
                      124,
                      163
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.1736111111111111,
                      "cross_errors_saved": -97,
                      "feet_tongue_direct": 82.98611111111111,
                      "foot_tongue_auc": 91.9801311728395,
                      "group_accuracy": 83.15972222222223,
                      "group_errors": 97,
                      "hand_auc": 91.10725308641975,
                      "hand_pred_pct": 50.173611111111114,
                      "hand_to_other": 48,
                      "left_hits": 97,
                      "nll_group": 0.5871565223102111,
                      "nll_within": 0.5638377671645783,
                      "other_to_hand": 49,
                      "right_hits": 98,
                      "true_hand_direct": 79.86111111111111,
                      "within_auc": 91.54369212962963,
                      "within_blocked": 73,
                      "within_correct": 469,
                      "within_errors_saved": -83
                    },
                    "macro_f1_pct": 68.83856613434448,
                    "minimum_count_errors": 50,
                    "nll": 1.1509942894747893,
                    "pairwise_auc": {
                      "0-1": 0.9110725308641975,
                      "0-2": 0.9731867283950617,
                      "0-3": 0.9945987654320988,
                      "1-2": 0.8342496141975309,
                      "1-3": 0.9480131172839507,
                      "2-3": 0.9198013117283951
                    },
                    "recall_pct": {
                      "0": 67.36111111111111,
                      "1": 68.05555555555556,
                      "2": 56.94444444444444,
                      "3": 82.63888888888889
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "B": {
                    "brier": 0.5614380557582124,
                    "confusion": [
                      [
                        80,
                        58,
                        5,
                        1
                      ],
                      [
                        3,
                        104,
                        24,
                        13
                      ],
                      [
                        8,
                        34,
                        91,
                        11
                      ],
                      [
                        9,
                        12,
                        23,
                        100
                      ]
                    ],
                    "correct": 375,
                    "counts": [
                      100,
                      208,
                      143,
                      125
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 3.4722222222222223,
                      "cross_errors_saved": -106,
                      "feet_tongue_direct": 83.33333333333333,
                      "foot_tongue_auc": 92.09587191358025,
                      "group_accuracy": 81.59722222222223,
                      "group_errors": 106,
                      "hand_auc": 89.15895061728395,
                      "hand_pred_pct": 53.47222222222222,
                      "hand_to_other": 43,
                      "left_hits": 80,
                      "nll_group": 0.6427101971792527,
                      "nll_within": 0.722972722574841,
                      "other_to_hand": 63,
                      "right_hits": 104,
                      "true_hand_direct": 75.34722222222223,
                      "within_auc": 90.6274112654321,
                      "within_blocked": 82,
                      "within_correct": 457,
                      "within_errors_saved": -95
                    },
                    "macro_f1_pct": 65.607189027059,
                    "minimum_count_errors": 64,
                    "nll": 1.3656829197540938,
                    "pairwise_auc": {
                      "0-1": 0.8915895061728395,
                      "0-2": 0.9680266203703703,
                      "0-3": 0.9922839506172839,
                      "1-2": 0.8326581790123457,
                      "1-3": 0.9313271604938271,
                      "2-3": 0.9209587191358025
                    },
                    "recall_pct": {
                      "0": 55.55555555555556,
                      "1": 72.22222222222223,
                      "2": 63.19444444444444,
                      "3": 69.44444444444444
                    },
                    "truth": [
                      144,
                      144,
                      144,
                      144
                    ]
                  },
                  "G": {
                    "brier": 0.5300787668857644,
                    "confusion": [
                      [
                        94,
                        43,
                        6,
                        1
                      ],
                      [
                        7,
                        91,
                        32,
                        14
                      ],
                      [
                        13,
                        25,
                        94,
                        12
                      ],
                      [
                        9,
                        4,
                        27,
                        104
                      ]
                    ],
                    "correct": 383,
                    "counts": [
                      123,
                      163,
                      159,
                      131
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 0.3472222222222222,
                      "cross_errors_saved": -104,
                      "feet_tongue_direct": 81.25,
                      "foot_tongue_auc": 90.4176311728395,
                      "group_accuracy": 81.94444444444444,
                      "group_errors": 104,
                      "hand_auc": 86.78144290123457,
                      "hand_pred_pct": 49.65277777777778,
                      "hand_to_other": 53,
                      "left_hits": 94,
                      "nll_group": 0.6123853474232848,
                      "nll_within": 0.6933232953705072,
                      "other_to_hand": 51,
                      "right_hits": 91,
                      "true_hand_direct": 76.38888888888889,
                      "within_auc": 88.59953703703704,
                      "within_blocked": 71,
                      "within_correct": 454,
                      "within_errors_saved": -89
                    },
                    "macro_f1_pct": 66.84448522442553,
                    "minimum_count_errors": 34,
                    "nll": 1.3057086427937918,
                    "pairwise_auc": {
                      "0-1": 0.8678144290123457,
                      "0-2": 0.9519193672839507,
                      "0-3": 0.9908854166666666,
                      "1-2": 0.8244116512345679,
                      "1-3": 0.9379340277777778,
                      "2-3": 0.9041763117283951
                    },
                    "recall_pct": {
                      "0": 65.27777777777777,
                      "1": 63.19444444444444,
                      "2": 65.27777777777777,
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
                    "brier": 0.468931649166548,
                    "confusion": [
                      [
                        97,
                        37,
                        8,
                        2
                      ],
                      [
                        2,
                        83,
                        43,
                        16
                      ],
                      [
                        9,
                        20,
                        86,
                        29
                      ],
                      [
                        2,
                        1,
                        16,
                        125
                      ]
                    ],
                    "correct": 391,
                    "counts": [
                      110,
                      141,
                      153,
                      172
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 6.423611111111111,
                      "cross_errors_saved": -101,
                      "feet_tongue_direct": 80.55555555555556,
                      "foot_tongue_auc": 91.24710648148148,
                      "group_accuracy": 82.46527777777777,
                      "group_errors": 101,
                      "hand_auc": 93.40277777777777,
                      "hand_pred_pct": 43.576388888888886,
                      "hand_to_other": 69,
                      "left_hits": 97,
                      "nll_group": 0.6436776537940522,
                      "nll_within": 0.45878272783825913,
                      "other_to_hand": 32,
                      "right_hits": 83,
                      "true_hand_direct": 82.63888888888889,
                      "within_auc": 92.32494212962963,
                      "within_blocked": 79,
                      "within_correct": 470,
                      "within_errors_saved": -84
                    },
                    "macro_f1_pct": 67.91248718852101,
                    "minimum_count_errors": 37,
                    "nll": 1.1024603816323113,
                    "pairwise_auc": {
                      "0-1": 0.9340277777777778,
                      "0-2": 0.9654706790123457,
                      "0-3": 0.9976851851851852,
                      "1-2": 0.8209876543209876,
                      "1-3": 0.9560185185185185,
                      "2-3": 0.9124710648148148
                    },
                    "recall_pct": {
                      "0": 67.36111111111111,
                      "1": 57.638888888888886,
                      "2": 59.72222222222222,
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
                    "brier": 0.5578061188243816,
                    "confusion": [
                      [
                        80,
                        58,
                        5,
                        1
                      ],
                      [
                        3,
                        101,
                        25,
                        15
                      ],
                      [
                        8,
                        34,
                        91,
                        11
                      ],
                      [
                        9,
                        10,
                        23,
                        102
                      ]
                    ],
                    "correct": 374,
                    "counts": [
                      100,
                      203,
                      144,
                      129
                    ],
                    "denominator": 576,
                    "group": {
                      "abs_hand_bias_pp": 2.6041666666666665,
                      "cross_errors_saved": -107,
                      "feet_tongue_direct": 83.33333333333333,
                      "foot_tongue_auc": 92.09587191358025,
                      "group_accuracy": 81.42361111111111,
                      "group_errors": 107,
                      "hand_auc": 89.15895061728395,
                      "hand_pred_pct": 52.604166666666664,
                      "hand_to_other": 46,
                      "left_hits": 80,
                      "nll_group": 0.636196302283778,
                      "nll_within": 0.722972722574841,
                      "other_to_hand": 61,
                      "right_hits": 101,
                      "true_hand_direct": 75.34722222222223,
                      "within_auc": 90.6274112654321,
                      "within_blocked": 83,
                      "within_correct": 457,
                      "within_errors_saved": -95
                    },
                    "macro_f1_pct": 65.42668653641807,
                    "minimum_count_errors": 59,
                    "nll": 1.3591690248586188,
                    "pairwise_auc": {
                      "0-1": 0.8915895061728395,
                      "0-2": 0.9680266203703703,
                      "0-3": 0.9922839506172839,
                      "1-2": 0.8326581790123457,
                      "1-3": 0.9313271604938271,
                      "2-3": 0.9209587191358025
                    },
                    "recall_pct": {
                      "0": 55.55555555555556,
                      "1": 70.13888888888889,
                      "2": 63.19444444444444,
                      "3": 70.83333333333333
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
                "G-A": false,
                "G-B": false,
                "G-M4": true,
                "G-S": true
              },
              "interpretation": {
                "cross_guard": false,
                "directional_comparisons": {
                  "A-M4": {
                    "excess": {
                      "hand_to_other": 57,
                      "other_to_hand": -183
                    },
                    "net": -126,
                    "pp": {
                      "hand_to_other": 1.099537037037037,
                      "other_to_hand": -3.5300925925925926
                    },
                    "within_limits": false
                  },
                  "A-S": {
                    "excess": {
                      "hand_to_other": 11,
                      "other_to_hand": -101
                    },
                    "net": -90,
                    "pp": {
                      "hand_to_other": 0.21219135802469136,
                      "other_to_hand": -1.9483024691358024
                    },
                    "within_limits": true
                  },
                  "B-M4": {
                    "excess": {
                      "hand_to_other": -132,
                      "other_to_hand": 103
                    },
                    "net": -29,
                    "pp": {
                      "hand_to_other": -2.5462962962962963,
                      "other_to_hand": 1.9868827160493827
                    },
                    "within_limits": false
                  },
                  "B-S": {
                    "excess": {
                      "hand_to_other": -178,
                      "other_to_hand": 185
                    },
                    "net": 7,
                    "pp": {
                      "hand_to_other": -3.433641975308642,
                      "other_to_hand": 3.568672839506173
                    },
                    "within_limits": false
                  },
                  "G-A": {
                    "excess": {
                      "hand_to_other": 63,
                      "other_to_hand": 8
                    },
                    "net": 71,
                    "pp": {
                      "hand_to_other": 1.2152777777777777,
                      "other_to_hand": 0.15432098765432098
                    },
                    "within_limits": false
                  },
                  "G-B": {
                    "excess": {
                      "hand_to_other": 252,
                      "other_to_hand": -278
                    },
                    "net": -26,
                    "pp": {
                      "hand_to_other": 4.861111111111111,
                      "other_to_hand": -5.362654320987654
                    },
                    "within_limits": false
                  },
                  "G-M4": {
                    "excess": {
                      "hand_to_other": 120,
                      "other_to_hand": -175
                    },
                    "net": -55,
                    "pp": {
                      "hand_to_other": 2.314814814814815,
                      "other_to_hand": -3.3757716049382718
                    },
                    "within_limits": false
                  },
                  "G-S": {
                    "excess": {
                      "hand_to_other": 74,
                      "other_to_hand": -93
                    },
                    "net": -19,
                    "pp": {
                      "hand_to_other": 1.4274691358024691,
                      "other_to_hand": -1.7939814814814814
                    },
                    "within_limits": false
                  },
                  "S-M4": {
                    "excess": {
                      "hand_to_other": 46,
                      "other_to_hand": -82
                    },
                    "net": -36,
                    "pp": {
                      "hand_to_other": 0.8873456790123457,
                      "other_to_hand": -1.5817901234567902
                    },
                    "within_limits": true
                  }
                },
                "expansion_reviewable": false,
                "hand_error_reduction_vs_S_pp": -1.4274691358024691,
                "hand_errors_saved_vs_S_by_seed": [
                  -22,
                  -52
                ],
                "hand_hits_delta_vs_S": -62,
                "repair_checks": {
                  "S_repeats_hand_cost": false,
                  "both_seeds_reduce": false,
                  "hand_hits_not_lower": false,
                  "pooled_reduction": false,
                  "retained_within_auc": true
                },
                "repair_supported": false,
                "specific_support": false,
                "versus_A": false,
                "versus_B": false,
                "whole_utility": false
              },
              "outcome": "NO_SIGNAL",
              "peak_mib": {
                "A": 1345,
                "G": 1345,
                "M4": 1333,
                "S": 1345
              },
              "secondary_differences": {
                "abs_hand_bias_pp_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.3888888888888888,
                    "1": 1.0416666666666667,
                    "2": 6.597222222222222,
                    "3": -0.4340277777777778,
                    "4": -10.76388888888889,
                    "5": 1.2152777777777777,
                    "6": -7.291666666666667,
                    "7": 0.4340277777777778,
                    "8": -5.034722222222222
                  },
                  "by_seed": {
                    "14": -0.4243827160493827,
                    "15": -2.4305555555555554
                  },
                  "mean": -1.4274691358024691
                },
                "abs_hand_bias_pp_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.9965277777777777,
                    "1": 2.170138888888889,
                    "2": -1.6493055555555556,
                    "3": -3.3854166666666665,
                    "4": -3.3854166666666665,
                    "5": 1.7361111111111112,
                    "6": 0.08680555555555555,
                    "7": 0.0,
                    "8": -1.2152777777777777
                  },
                  "by_seed": {
                    "14": -2.1412037037037037,
                    "15": 0.44367283950617287
                  },
                  "mean": -0.8487654320987654
                },
                "abs_hand_bias_pp_B-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.9097222222222223,
                    "1": -12.586805555555555,
                    "2": 4.513888888888889,
                    "3": 7.8125,
                    "4": -5.555555555555555,
                    "5": -2.517361111111111,
                    "6": -3.5590277777777777,
                    "7": -0.5208333333333334,
                    "8": -3.4722222222222223
                  },
                  "by_seed": {
                    "14": -0.7908950617283951,
                    "15": -2.314814814814815
                  },
                  "mean": -1.552854938271605
                },
                "abs_hand_bias_pp_B-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.4756944444444444,
                    "1": -11.458333333333334,
                    "2": -3.732638888888889,
                    "3": 4.861111111111111,
                    "4": 1.8229166666666667,
                    "5": -1.9965277777777777,
                    "6": 3.8194444444444446,
                    "7": -0.9548611111111112,
                    "8": 0.3472222222222222
                  },
                  "by_seed": {
                    "14": -2.507716049382716,
                    "15": 0.5594135802469136
                  },
                  "mean": -0.9741512345679012
                },
                "abs_hand_bias_pp_G-A": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.0,
                    "1": 0.4340277777777778,
                    "2": 1.2152777777777777,
                    "3": -0.78125,
                    "4": 0.3472222222222222,
                    "5": 1.2152777777777777,
                    "6": 1.9965277777777777,
                    "7": -0.9548611111111112,
                    "8": 0.4340277777777778
                  },
                  "by_seed": {
                    "14": 0.5401234567901234,
                    "15": 0.3279320987654321
                  },
                  "mean": 0.4340277777777778
                },
                "abs_hand_bias_pp_G-B": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.5208333333333334,
                    "1": 14.0625,
                    "2": 3.298611111111111,
                    "3": -9.027777777777779,
                    "4": -4.861111111111111,
                    "5": 4.947916666666667,
                    "6": -1.7361111111111112,
                    "7": 0.0,
                    "8": -1.1284722222222223
                  },
                  "by_seed": {
                    "14": 0.9066358024691358,
                    "15": 0.21219135802469136
                  },
                  "mean": 0.5594135802469136
                },
                "abs_hand_bias_pp_G-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.3888888888888888,
                    "1": 1.4756944444444444,
                    "2": 7.8125,
                    "3": -1.2152777777777777,
                    "4": -10.416666666666666,
                    "5": 2.4305555555555554,
                    "6": -5.295138888888889,
                    "7": -0.5208333333333334,
                    "8": -4.600694444444445
                  },
                  "by_seed": {
                    "14": 0.11574074074074074,
                    "15": -2.1026234567901234
                  },
                  "mean": -0.9934413580246914
                },
                "abs_hand_bias_pp_G-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.9965277777777777,
                    "1": 2.6041666666666665,
                    "2": -0.4340277777777778,
                    "3": -4.166666666666667,
                    "4": -3.0381944444444446,
                    "5": 2.951388888888889,
                    "6": 2.0833333333333335,
                    "7": -0.9548611111111112,
                    "8": -0.78125
                  },
                  "by_seed": {
                    "14": -1.6010802469135803,
                    "15": 0.7716049382716049
                  },
                  "mean": -0.41473765432098764
                },
                "abs_hand_bias_pp_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 3.3854166666666665,
                    "1": -1.1284722222222223,
                    "2": 8.246527777777779,
                    "3": 2.951388888888889,
                    "4": -7.378472222222222,
                    "5": -0.5208333333333334,
                    "6": -7.378472222222222,
                    "7": 0.4340277777777778,
                    "8": -3.8194444444444446
                  },
                  "by_seed": {
                    "14": 1.716820987654321,
                    "15": -2.8742283950617282
                  },
                  "mean": -0.5787037037037037
                },
                "cross_errors_saved_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.0,
                    "1": 6.0,
                    "2": -26.0,
                    "3": 9.5,
                    "4": 45.0,
                    "5": 4.0,
                    "6": 22.0,
                    "7": -2.5,
                    "8": 4.0
                  },
                  "by_seed": {
                    "14": 7.555555555555555,
                    "15": 6.444444444444445
                  },
                  "mean": 7.0
                },
                "cross_errors_saved_A-S": {
                  "both_positive": true,
                  "by_person": {
                    "0": 22.5,
                    "1": 4.5,
                    "2": 9.5,
                    "3": 8.5,
                    "4": 7.5,
                    "5": -12.0,
                    "6": 3.5,
                    "7": -4.0,
                    "8": 5.0
                  },
                  "by_seed": {
                    "14": 5.888888888888889,
                    "15": 4.111111111111111
                  },
                  "mean": 5.0
                },
                "cross_errors_saved_B-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -17.0,
                    "1": -1.5,
                    "2": -28.0,
                    "3": -2.0,
                    "4": 31.0,
                    "5": 21.5,
                    "6": 10.5,
                    "7": 2.0,
                    "8": -2.0
                  },
                  "by_seed": {
                    "14": 2.3333333333333335,
                    "15": 0.8888888888888888
                  },
                  "mean": 1.6111111111111112
                },
                "cross_errors_saved_B-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 4.5,
                    "1": -3.0,
                    "2": 7.5,
                    "3": -3.0,
                    "4": -6.5,
                    "5": 5.5,
                    "6": -8.0,
                    "7": 0.5,
                    "8": -1.0
                  },
                  "by_seed": {
                    "14": 0.6666666666666666,
                    "15": -1.4444444444444444
                  },
                  "mean": -0.3888888888888889
                },
                "cross_errors_saved_G-A": {
                  "both_positive": false,
                  "by_person": {
                    "0": -28.0,
                    "1": -8.5,
                    "2": -5.0,
                    "3": 6.5,
                    "4": -3.0,
                    "5": -1.0,
                    "6": -8.5,
                    "7": 14.5,
                    "8": -2.5
                  },
                  "by_seed": {
                    "14": -3.111111111111111,
                    "15": -4.777777777777778
                  },
                  "mean": -3.9444444444444446
                },
                "cross_errors_saved_G-B": {
                  "both_positive": true,
                  "by_person": {
                    "0": -10.0,
                    "1": -1.0,
                    "2": -3.0,
                    "3": 18.0,
                    "4": 11.0,
                    "5": -18.5,
                    "6": 3.0,
                    "7": 10.0,
                    "8": 3.5
                  },
                  "by_seed": {
                    "14": 2.111111111111111,
                    "15": 0.7777777777777778
                  },
                  "mean": 1.4444444444444444
                },
                "cross_errors_saved_G-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -27.0,
                    "1": -2.5,
                    "2": -31.0,
                    "3": 16.0,
                    "4": 42.0,
                    "5": 3.0,
                    "6": 13.5,
                    "7": 12.0,
                    "8": 1.5
                  },
                  "by_seed": {
                    "14": 4.444444444444445,
                    "15": 1.6666666666666667
                  },
                  "mean": 3.0555555555555554
                },
                "cross_errors_saved_G-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -5.5,
                    "1": -4.0,
                    "2": 4.5,
                    "3": 15.0,
                    "4": 4.5,
                    "5": -13.0,
                    "6": -5.0,
                    "7": 10.5,
                    "8": 2.5
                  },
                  "by_seed": {
                    "14": 2.7777777777777777,
                    "15": -0.6666666666666666
                  },
                  "mean": 1.0555555555555556
                },
                "cross_errors_saved_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -21.5,
                    "1": 1.5,
                    "2": -35.5,
                    "3": 1.0,
                    "4": 37.5,
                    "5": 16.0,
                    "6": 18.5,
                    "7": 1.5,
                    "8": -1.0
                  },
                  "by_seed": {
                    "14": 1.6666666666666667,
                    "15": 2.3333333333333335
                  },
                  "mean": 2.0
                },
                "feet_tongue_direct_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 3.8194444444444446,
                    "1": 1.2152777777777777,
                    "2": 0.0,
                    "3": 5.555555555555555,
                    "4": 2.0833333333333335,
                    "5": 2.4305555555555554,
                    "6": 3.8194444444444446,
                    "7": 0.3472222222222222,
                    "8": 2.951388888888889
                  },
                  "by_seed": {
                    "14": 2.816358024691358,
                    "15": 2.121913580246914
                  },
                  "mean": 2.4691358024691357
                },
                "feet_tongue_direct_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.5208333333333334,
                    "1": -0.6944444444444444,
                    "2": -1.2152777777777777,
                    "3": 4.340277777777778,
                    "4": 1.7361111111111112,
                    "5": 1.5625,
                    "6": 0.0,
                    "7": -0.6944444444444444,
                    "8": 1.0416666666666667
                  },
                  "by_seed": {
                    "14": 1.9290123456790123,
                    "15": -0.46296296296296297
                  },
                  "mean": 0.7330246913580247
                },
                "feet_tongue_direct_B-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 3.298611111111111,
                    "1": 1.9097222222222223,
                    "2": 1.2152777777777777,
                    "3": 1.2152777777777777,
                    "4": 0.3472222222222222,
                    "5": 0.8680555555555556,
                    "6": 3.8194444444444446,
                    "7": 1.0416666666666667,
                    "8": 1.9097222222222223
                  },
                  "by_seed": {
                    "14": 0.8873456790123457,
                    "15": 2.5848765432098766
                  },
                  "mean": 1.7361111111111112
                },
                "feet_tongue_direct_B-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.0,
                    "1": 0.0,
                    "2": 0.0,
                    "3": 0.0,
                    "4": 0.0,
                    "5": 0.0,
                    "6": 0.0,
                    "7": 0.0,
                    "8": 0.0
                  },
                  "by_seed": {
                    "14": 0.0,
                    "15": 0.0
                  },
                  "mean": 0.0
                },
                "feet_tongue_direct_G-A": {
                  "both_positive": false,
                  "by_person": {
                    "0": -2.0833333333333335,
                    "1": 0.0,
                    "2": 1.7361111111111112,
                    "3": -6.25,
                    "4": -0.6944444444444444,
                    "5": -0.1736111111111111,
                    "6": 0.0,
                    "7": 2.951388888888889,
                    "8": -1.7361111111111112
                  },
                  "by_seed": {
                    "14": -0.9645061728395061,
                    "15": -0.4243827160493827
                  },
                  "mean": -0.6944444444444444
                },
                "feet_tongue_direct_G-B": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.5625,
                    "1": -0.6944444444444444,
                    "2": 0.5208333333333334,
                    "3": -1.9097222222222223,
                    "4": 1.0416666666666667,
                    "5": 1.3888888888888888,
                    "6": 0.0,
                    "7": 2.2569444444444446,
                    "8": -0.6944444444444444
                  },
                  "by_seed": {
                    "14": 0.9645061728395061,
                    "15": -0.8873456790123457
                  },
                  "mean": 0.038580246913580245
                },
                "feet_tongue_direct_G-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.7361111111111112,
                    "1": 1.2152777777777777,
                    "2": 1.7361111111111112,
                    "3": -0.6944444444444444,
                    "4": 1.3888888888888888,
                    "5": 2.2569444444444446,
                    "6": 3.8194444444444446,
                    "7": 3.298611111111111,
                    "8": 1.2152777777777777
                  },
                  "by_seed": {
                    "14": 1.8518518518518519,
                    "15": 1.6975308641975309
                  },
                  "mean": 1.7746913580246915
                },
                "feet_tongue_direct_G-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.5625,
                    "1": -0.6944444444444444,
                    "2": 0.5208333333333334,
                    "3": -1.9097222222222223,
                    "4": 1.0416666666666667,
                    "5": 1.3888888888888888,
                    "6": 0.0,
                    "7": 2.2569444444444446,
                    "8": -0.6944444444444444
                  },
                  "by_seed": {
                    "14": 0.9645061728395061,
                    "15": -0.8873456790123457
                  },
                  "mean": 0.038580246913580245
                },
                "feet_tongue_direct_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 3.298611111111111,
                    "1": 1.9097222222222223,
                    "2": 1.2152777777777777,
                    "3": 1.2152777777777777,
                    "4": 0.3472222222222222,
                    "5": 0.8680555555555556,
                    "6": 3.8194444444444446,
                    "7": 1.0416666666666667,
                    "8": 1.9097222222222223
                  },
                  "by_seed": {
                    "14": 0.8873456790123457,
                    "15": 2.5848765432098766
                  },
                  "mean": 1.7361111111111112
                },
                "foot_tongue_auc_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 5.714699074074074,
                    "1": 1.0464891975308641,
                    "2": 0.9645061728395061,
                    "3": 3.997878086419753,
                    "4": 1.7698688271604939,
                    "5": 4.774305555555555,
                    "6": 2.2690007716049383,
                    "7": -0.16637731481481483,
                    "8": 1.5600887345679013
                  },
                  "by_seed": {
                    "14": 2.7472350823045266,
                    "15": 2.1262002743484225
                  },
                  "mean": 2.436717678326475
                },
                "foot_tongue_auc_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.1477623456790123,
                    "1": -1.9266010802469136,
                    "2": -0.26765046296296297,
                    "3": 0.17843364197530864,
                    "4": 0.04822530864197531,
                    "5": -0.4677854938271605,
                    "6": -0.5232445987654321,
                    "7": -0.8415316358024691,
                    "8": 0.6341628086419753
                  },
                  "by_seed": {
                    "14": 0.2068329903978052,
                    "15": -0.6553283607681756
                  },
                  "mean": -0.22424768518518517
                },
                "foot_tongue_auc_B-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 4.566936728395062,
                    "1": 2.9730902777777777,
                    "2": 1.2321566358024691,
                    "3": 3.8194444444444446,
                    "4": 1.7216435185185186,
                    "5": 5.242091049382716,
                    "6": 2.7922453703703702,
                    "7": 0.6751543209876543,
                    "8": 0.9259259259259259
                  },
                  "by_seed": {
                    "14": 2.5404020919067216,
                    "15": 2.781528635116598
                  },
                  "mean": 2.66096536351166
                },
                "foot_tongue_auc_B-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.0,
                    "1": 0.0,
                    "2": 0.0,
                    "3": 0.0,
                    "4": 0.0,
                    "5": 0.0,
                    "6": 0.0,
                    "7": 0.0,
                    "8": 0.0
                  },
                  "by_seed": {
                    "14": 0.0,
                    "15": 0.0
                  },
                  "mean": 0.0
                },
                "foot_tongue_auc_G-A": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.8656442901234568,
                    "1": 1.8036265432098766,
                    "2": 0.27488425925925924,
                    "3": -2.1532600308641974,
                    "4": -0.4533179012345679,
                    "5": 0.1253858024691358,
                    "6": 0.4123263888888889,
                    "7": 1.2273341049382716,
                    "8": -1.0006751543209877
                  },
                  "by_seed": {
                    "14": -0.12484996570644719,
                    "15": -0.015003429355281208
                  },
                  "mean": -0.0699266975308642
                },
                "foot_tongue_auc_G-B": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.2821180555555556,
                    "1": -0.12297453703703703,
                    "2": 0.007233796296296296,
                    "3": -1.9748263888888888,
                    "4": -0.4050925925925926,
                    "5": -0.34239969135802467,
                    "6": -0.11091820987654322,
                    "7": 0.38580246913580246,
                    "8": -0.36651234567901236
                  },
                  "by_seed": {
                    "14": 0.08198302469135803,
                    "15": -0.6703317901234568
                  },
                  "mean": -0.2941743827160494
                },
                "foot_tongue_auc_G-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 4.849054783950617,
                    "1": 2.850115740740741,
                    "2": 1.2393904320987654,
                    "3": 1.8446180555555556,
                    "4": 1.3165509259259258,
                    "5": 4.8996913580246915,
                    "6": 2.681327160493827,
                    "7": 1.060956790123457,
                    "8": 0.5594135802469136
                  },
                  "by_seed": {
                    "14": 2.6223851165980796,
                    "15": 2.1111968449931413
                  },
                  "mean": 2.3667909807956105
                },
                "foot_tongue_auc_G-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.2821180555555556,
                    "1": -0.12297453703703703,
                    "2": 0.007233796296296296,
                    "3": -1.9748263888888888,
                    "4": -0.4050925925925926,
                    "5": -0.34239969135802467,
                    "6": -0.11091820987654322,
                    "7": 0.38580246913580246,
                    "8": -0.36651234567901236
                  },
                  "by_seed": {
                    "14": 0.08198302469135803,
                    "15": -0.6703317901234568
                  },
                  "mean": -0.2941743827160494
                },
                "foot_tongue_auc_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 4.566936728395062,
                    "1": 2.9730902777777777,
                    "2": 1.2321566358024691,
                    "3": 3.8194444444444446,
                    "4": 1.7216435185185186,
                    "5": 5.242091049382716,
                    "6": 2.7922453703703702,
                    "7": 0.6751543209876543,
                    "8": 0.9259259259259259
                  },
                  "by_seed": {
                    "14": 2.5404020919067216,
                    "15": 2.781528635116598
                  },
                  "mean": 2.66096536351166
                },
                "group_accuracy_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.1736111111111111,
                    "1": 1.0416666666666667,
                    "2": -4.513888888888889,
                    "3": 1.6493055555555556,
                    "4": 7.8125,
                    "5": 0.6944444444444444,
                    "6": 3.8194444444444446,
                    "7": -0.4340277777777778,
                    "8": 0.6944444444444444
                  },
                  "by_seed": {
                    "14": 1.3117283950617284,
                    "15": 1.1188271604938271
                  },
                  "mean": 1.2152777777777777
                },
                "group_accuracy_A-S": {
                  "both_positive": true,
                  "by_person": {
                    "0": 3.90625,
                    "1": 0.78125,
                    "2": 1.6493055555555556,
                    "3": 1.4756944444444444,
                    "4": 1.3020833333333333,
                    "5": -2.0833333333333335,
                    "6": 0.6076388888888888,
                    "7": -0.6944444444444444,
                    "8": 0.8680555555555556
                  },
                  "by_seed": {
                    "14": 1.0223765432098766,
                    "15": 0.7137345679012346
                  },
                  "mean": 0.8680555555555556
                },
                "group_accuracy_B-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -2.951388888888889,
                    "1": -0.2604166666666667,
                    "2": -4.861111111111111,
                    "3": -0.3472222222222222,
                    "4": 5.381944444444445,
                    "5": 3.732638888888889,
                    "6": 1.8229166666666667,
                    "7": 0.3472222222222222,
                    "8": -0.3472222222222222
                  },
                  "by_seed": {
                    "14": 0.4050925925925926,
                    "15": 0.15432098765432098
                  },
                  "mean": 0.2797067901234568
                },
                "group_accuracy_B-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.78125,
                    "1": -0.5208333333333334,
                    "2": 1.3020833333333333,
                    "3": -0.5208333333333334,
                    "4": -1.1284722222222223,
                    "5": 0.9548611111111112,
                    "6": -1.3888888888888888,
                    "7": 0.08680555555555555,
                    "8": -0.1736111111111111
                  },
                  "by_seed": {
                    "14": 0.11574074074074074,
                    "15": -0.2507716049382716
                  },
                  "mean": -0.06751543209876543
                },
                "group_accuracy_G-A": {
                  "both_positive": false,
                  "by_person": {
                    "0": -4.861111111111111,
                    "1": -1.4756944444444444,
                    "2": -0.8680555555555556,
                    "3": 1.1284722222222223,
                    "4": -0.5208333333333334,
                    "5": -0.1736111111111111,
                    "6": -1.4756944444444444,
                    "7": 2.517361111111111,
                    "8": -0.4340277777777778
                  },
                  "by_seed": {
                    "14": -0.5401234567901234,
                    "15": -0.8294753086419753
                  },
                  "mean": -0.6847993827160493
                },
                "group_accuracy_G-B": {
                  "both_positive": true,
                  "by_person": {
                    "0": -1.7361111111111112,
                    "1": -0.1736111111111111,
                    "2": -0.5208333333333334,
                    "3": 3.125,
                    "4": 1.9097222222222223,
                    "5": -3.2118055555555554,
                    "6": 0.5208333333333334,
                    "7": 1.7361111111111112,
                    "8": 0.6076388888888888
                  },
                  "by_seed": {
                    "14": 0.36651234567901236,
                    "15": 0.13503086419753085
                  },
                  "mean": 0.2507716049382716
                },
                "group_accuracy_G-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -4.6875,
                    "1": -0.4340277777777778,
                    "2": -5.381944444444445,
                    "3": 2.7777777777777777,
                    "4": 7.291666666666667,
                    "5": 0.5208333333333334,
                    "6": 2.34375,
                    "7": 2.0833333333333335,
                    "8": 0.2604166666666667
                  },
                  "by_seed": {
                    "14": 0.7716049382716049,
                    "15": 0.28935185185185186
                  },
                  "mean": 0.5304783950617284
                },
                "group_accuracy_G-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.9548611111111112,
                    "1": -0.6944444444444444,
                    "2": 0.78125,
                    "3": 2.6041666666666665,
                    "4": 0.78125,
                    "5": -2.2569444444444446,
                    "6": -0.8680555555555556,
                    "7": 1.8229166666666667,
                    "8": 0.4340277777777778
                  },
                  "by_seed": {
                    "14": 0.48225308641975306,
                    "15": -0.11574074074074074
                  },
                  "mean": 0.18325617283950618
                },
                "group_accuracy_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -3.732638888888889,
                    "1": 0.2604166666666667,
                    "2": -6.163194444444445,
                    "3": 0.1736111111111111,
                    "4": 6.510416666666667,
                    "5": 2.7777777777777777,
                    "6": 3.2118055555555554,
                    "7": 0.2604166666666667,
                    "8": -0.1736111111111111
                  },
                  "by_seed": {
                    "14": 0.28935185185185186,
                    "15": 0.4050925925925926
                  },
                  "mean": 0.3472222222222222
                },
                "group_errors_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.0,
                    "1": -6.0,
                    "2": 26.0,
                    "3": -9.5,
                    "4": -45.0,
                    "5": -4.0,
                    "6": -22.0,
                    "7": 2.5,
                    "8": -4.0
                  },
                  "by_seed": {
                    "14": -7.555555555555555,
                    "15": -6.444444444444445
                  },
                  "mean": -7.0
                },
                "group_errors_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -22.5,
                    "1": -4.5,
                    "2": -9.5,
                    "3": -8.5,
                    "4": -7.5,
                    "5": 12.0,
                    "6": -3.5,
                    "7": 4.0,
                    "8": -5.0
                  },
                  "by_seed": {
                    "14": -5.888888888888889,
                    "15": -4.111111111111111
                  },
                  "mean": -5.0
                },
                "group_errors_B-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 17.0,
                    "1": 1.5,
                    "2": 28.0,
                    "3": 2.0,
                    "4": -31.0,
                    "5": -21.5,
                    "6": -10.5,
                    "7": -2.0,
                    "8": 2.0
                  },
                  "by_seed": {
                    "14": -2.3333333333333335,
                    "15": -0.8888888888888888
                  },
                  "mean": -1.6111111111111112
                },
                "group_errors_B-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -4.5,
                    "1": 3.0,
                    "2": -7.5,
                    "3": 3.0,
                    "4": 6.5,
                    "5": -5.5,
                    "6": 8.0,
                    "7": -0.5,
                    "8": 1.0
                  },
                  "by_seed": {
                    "14": -0.6666666666666666,
                    "15": 1.4444444444444444
                  },
                  "mean": 0.3888888888888889
                },
                "group_errors_G-A": {
                  "both_positive": true,
                  "by_person": {
                    "0": 28.0,
                    "1": 8.5,
                    "2": 5.0,
                    "3": -6.5,
                    "4": 3.0,
                    "5": 1.0,
                    "6": 8.5,
                    "7": -14.5,
                    "8": 2.5
                  },
                  "by_seed": {
                    "14": 3.111111111111111,
                    "15": 4.777777777777778
                  },
                  "mean": 3.9444444444444446
                },
                "group_errors_G-B": {
                  "both_positive": false,
                  "by_person": {
                    "0": 10.0,
                    "1": 1.0,
                    "2": 3.0,
                    "3": -18.0,
                    "4": -11.0,
                    "5": 18.5,
                    "6": -3.0,
                    "7": -10.0,
                    "8": -3.5
                  },
                  "by_seed": {
                    "14": -2.111111111111111,
                    "15": -0.7777777777777778
                  },
                  "mean": -1.4444444444444444
                },
                "group_errors_G-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 27.0,
                    "1": 2.5,
                    "2": 31.0,
                    "3": -16.0,
                    "4": -42.0,
                    "5": -3.0,
                    "6": -13.5,
                    "7": -12.0,
                    "8": -1.5
                  },
                  "by_seed": {
                    "14": -4.444444444444445,
                    "15": -1.6666666666666667
                  },
                  "mean": -3.0555555555555554
                },
                "group_errors_G-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 5.5,
                    "1": 4.0,
                    "2": -4.5,
                    "3": -15.0,
                    "4": -4.5,
                    "5": 13.0,
                    "6": 5.0,
                    "7": -10.5,
                    "8": -2.5
                  },
                  "by_seed": {
                    "14": -2.7777777777777777,
                    "15": 0.6666666666666666
                  },
                  "mean": -1.0555555555555556
                },
                "group_errors_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 21.5,
                    "1": -1.5,
                    "2": 35.5,
                    "3": -1.0,
                    "4": -37.5,
                    "5": -16.0,
                    "6": -18.5,
                    "7": -1.5,
                    "8": 1.0
                  },
                  "by_seed": {
                    "14": -1.6666666666666667,
                    "15": -2.3333333333333335
                  },
                  "mean": -2.0
                },
                "hand_auc_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.24594907407407407,
                    "1": 6.341628086419753,
                    "2": 0.8535879629629629,
                    "3": 3.3130787037037037,
                    "4": 3.158757716049383,
                    "5": 4.783950617283951,
                    "6": 3.115354938271605,
                    "7": 0.4605516975308642,
                    "8": -1.3527199074074074
                  },
                  "by_seed": {
                    "14": 2.342142489711934,
                    "15": 2.197466563786008
                  },
                  "mean": 2.2698045267489713
                },
                "hand_auc_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.004822530864197531,
                    "1": -2.7826003086419755,
                    "2": 0.6293402777777778,
                    "3": 0.9837962962962963,
                    "4": -0.12056327160493827,
                    "5": -1.9073109567901234,
                    "6": 0.07957175925925926,
                    "7": -0.3062307098765432,
                    "8": 1.3478973765432098
                  },
                  "by_seed": {
                    "14": -0.06376457475994513,
                    "15": -0.3986625514403292
                  },
                  "mean": -0.2312135631001372
                },
                "hand_auc_B-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.24112654320987653,
                    "1": 9.124228395061728,
                    "2": 0.22424768518518517,
                    "3": 2.3292824074074074,
                    "4": 3.279320987654321,
                    "5": 6.691261574074074,
                    "6": 3.0357831790123457,
                    "7": 0.7667824074074074,
                    "8": -2.700617283950617
                  },
                  "by_seed": {
                    "14": 2.4059070644718794,
                    "15": 2.5961291152263373
                  },
                  "mean": 2.5010180898491083
                },
                "hand_auc_B-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.0,
                    "1": 0.0,
                    "2": 0.0,
                    "3": 0.0,
                    "4": 0.0,
                    "5": 0.0,
                    "6": 0.0,
                    "7": 0.0,
                    "8": 0.0
                  },
                  "by_seed": {
                    "14": 0.0,
                    "15": 0.0
                  },
                  "mean": 0.0
                },
                "hand_auc_G-A": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.398533950617284,
                    "1": 1.7144097222222223,
                    "2": -0.6462191358024691,
                    "3": -0.9403935185185185,
                    "4": -0.10127314814814815,
                    "5": 0.43643904320987653,
                    "6": -0.35445601851851855,
                    "7": 0.13020833333333334,
                    "8": -3.6458333333333335
                  },
                  "by_seed": {
                    "14": -0.11466906721536352,
                    "15": -0.3316829561042524
                  },
                  "mean": -0.22317601165980797
                },
                "hand_auc_G-B": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.3937114197530864,
                    "1": -1.0681905864197532,
                    "2": -0.016878858024691357,
                    "3": 0.043402777777777776,
                    "4": -0.22183641975308643,
                    "5": -1.4708719135802468,
                    "6": -0.27488425925925924,
                    "7": -0.17602237654320987,
                    "8": -2.2979359567901234
                  },
                  "by_seed": {
                    "14": -0.17843364197530864,
                    "15": -0.7303455075445816
                  },
                  "mean": -0.4543895747599451
                },
                "hand_auc_G-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.1525848765432098,
                    "1": 8.056037808641975,
                    "2": 0.20736882716049382,
                    "3": 2.372685185185185,
                    "4": 3.0574845679012346,
                    "5": 5.220389660493828,
                    "6": 2.760898919753086,
                    "7": 0.5907600308641975,
                    "8": -4.9985532407407405
                  },
                  "by_seed": {
                    "14": 2.2274734224965704,
                    "15": 1.8657836076817558
                  },
                  "mean": 2.0466285150891634
                },
                "hand_auc_G-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.3937114197530864,
                    "1": -1.0681905864197532,
                    "2": -0.016878858024691357,
                    "3": 0.043402777777777776,
                    "4": -0.22183641975308643,
                    "5": -1.4708719135802468,
                    "6": -0.27488425925925924,
                    "7": -0.17602237654320987,
                    "8": -2.2979359567901234
                  },
                  "by_seed": {
                    "14": -0.17843364197530864,
                    "15": -0.7303455075445816
                  },
                  "mean": -0.4543895747599451
                },
                "hand_auc_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.24112654320987653,
                    "1": 9.124228395061728,
                    "2": 0.22424768518518517,
                    "3": 2.3292824074074074,
                    "4": 3.279320987654321,
                    "5": 6.691261574074074,
                    "6": 3.0357831790123457,
                    "7": 0.7667824074074074,
                    "8": -2.700617283950617
                  },
                  "by_seed": {
                    "14": 2.4059070644718794,
                    "15": 2.5961291152263373
                  },
                  "mean": 2.5010180898491083
                },
                "hand_pred_pct_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.3888888888888888,
                    "1": -1.0416666666666667,
                    "2": -8.854166666666666,
                    "3": 3.90625,
                    "4": -10.76388888888889,
                    "5": -1.2152777777777777,
                    "6": -7.291666666666667,
                    "7": -0.4340277777777778,
                    "8": 6.25
                  },
                  "by_seed": {
                    "14": -4.128086419753086,
                    "15": -0.5015432098765432
                  },
                  "mean": -2.314814814814815
                },
                "hand_pred_pct_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.9965277777777777,
                    "1": -2.170138888888889,
                    "2": 1.6493055555555556,
                    "3": -5.989583333333333,
                    "4": -3.3854166666666665,
                    "5": -1.7361111111111112,
                    "6": 0.08680555555555555,
                    "7": 0.0,
                    "8": -0.1736111111111111
                  },
                  "by_seed": {
                    "14": -2.2183641975308643,
                    "15": 0.05787037037037037
                  },
                  "mean": -1.0802469135802468
                },
                "hand_pred_pct_B-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -1.9097222222222223,
                    "1": 12.586805555555555,
                    "2": -6.770833333333333,
                    "3": 14.756944444444445,
                    "4": -5.555555555555555,
                    "5": 2.517361111111111,
                    "6": -3.5590277777777777,
                    "7": 0.5208333333333334,
                    "8": 7.8125
                  },
                  "by_seed": {
                    "14": 1.716820987654321,
                    "15": 2.816358024691358
                  },
                  "mean": 2.2665895061728394
                },
                "hand_pred_pct_B-S": {
                  "both_positive": true,
                  "by_person": {
                    "0": 1.4756944444444444,
                    "1": 11.458333333333334,
                    "2": 3.732638888888889,
                    "3": 4.861111111111111,
                    "4": 1.8229166666666667,
                    "5": 1.9965277777777777,
                    "6": 3.8194444444444446,
                    "7": 0.9548611111111112,
                    "8": 1.3888888888888888
                  },
                  "by_seed": {
                    "14": 3.626543209876543,
                    "15": 3.3757716049382718
                  },
                  "mean": 3.5011574074074074
                },
                "hand_pred_pct_G-A": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.0,
                    "1": -0.4340277777777778,
                    "2": -1.2152777777777777,
                    "3": -3.5590277777777777,
                    "4": 0.3472222222222222,
                    "5": -1.2152777777777777,
                    "6": 1.9965277777777777,
                    "7": 0.9548611111111112,
                    "8": -1.6493055555555556
                  },
                  "by_seed": {
                    "14": 0.8873456790123457,
                    "15": -1.9483024691358024
                  },
                  "mean": -0.5304783950617284
                },
                "hand_pred_pct_G-B": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.5208333333333334,
                    "1": -14.0625,
                    "2": -3.298611111111111,
                    "3": -14.409722222222221,
                    "4": -4.861111111111111,
                    "5": -4.947916666666667,
                    "6": -1.7361111111111112,
                    "7": 0.0,
                    "8": -3.2118055555555554
                  },
                  "by_seed": {
                    "14": -4.957561728395062,
                    "15": -5.266203703703703
                  },
                  "mean": -5.111882716049383
                },
                "hand_pred_pct_G-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -1.3888888888888888,
                    "1": -1.4756944444444444,
                    "2": -10.069444444444445,
                    "3": 0.3472222222222222,
                    "4": -10.416666666666666,
                    "5": -2.4305555555555554,
                    "6": -5.295138888888889,
                    "7": 0.5208333333333334,
                    "8": 4.600694444444445
                  },
                  "by_seed": {
                    "14": -3.240740740740741,
                    "15": -2.4498456790123457
                  },
                  "mean": -2.845293209876543
                },
                "hand_pred_pct_G-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 1.9965277777777777,
                    "1": -2.6041666666666665,
                    "2": 0.4340277777777778,
                    "3": -9.54861111111111,
                    "4": -3.0381944444444446,
                    "5": -2.951388888888889,
                    "6": 2.0833333333333335,
                    "7": 0.9548611111111112,
                    "8": -1.8229166666666667
                  },
                  "by_seed": {
                    "14": -1.3310185185185186,
                    "15": -1.8904320987654322
                  },
                  "mean": -1.6107253086419753
                },
                "hand_pred_pct_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -3.3854166666666665,
                    "1": 1.1284722222222223,
                    "2": -10.503472222222221,
                    "3": 9.895833333333334,
                    "4": -7.378472222222222,
                    "5": 0.5208333333333334,
                    "6": -7.378472222222222,
                    "7": -0.4340277777777778,
                    "8": 6.423611111111111
                  },
                  "by_seed": {
                    "14": -1.9097222222222223,
                    "15": -0.5594135802469136
                  },
                  "mean": -1.2345679012345678
                },
                "hand_to_other_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 3.5,
                    "1": 0.0,
                    "2": 38.5,
                    "3": -16.0,
                    "4": 8.5,
                    "5": 1.5,
                    "6": 10.0,
                    "7": 2.5,
                    "8": -20.0
                  },
                  "by_seed": {
                    "14": 8.11111111111111,
                    "15": -1.7777777777777777
                  },
                  "mean": 3.1666666666666665
                },
                "hand_to_other_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -17.0,
                    "1": 4.0,
                    "2": -9.5,
                    "3": 13.0,
                    "4": 6.0,
                    "5": 11.0,
                    "6": -2.0,
                    "7": 2.0,
                    "8": -2.0
                  },
                  "by_seed": {
                    "14": 3.4444444444444446,
                    "15": -2.2222222222222223
                  },
                  "mean": 0.6111111111111112
                },
                "hand_to_other_B-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 14.0,
                    "1": -35.5,
                    "2": 33.5,
                    "3": -41.5,
                    "4": 0.5,
                    "5": -18.0,
                    "6": 5.0,
                    "7": -2.5,
                    "8": -21.5
                  },
                  "by_seed": {
                    "14": -6.111111111111111,
                    "15": -8.555555555555555
                  },
                  "mean": -7.333333333333333
                },
                "hand_to_other_B-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -6.5,
                    "1": -31.5,
                    "2": -14.5,
                    "3": -12.5,
                    "4": -2.0,
                    "5": -8.5,
                    "6": -7.0,
                    "7": -3.0,
                    "8": -3.5
                  },
                  "by_seed": {
                    "14": -10.777777777777779,
                    "15": -9.0
                  },
                  "mean": -9.88888888888889
                },
                "hand_to_other_G-A": {
                  "both_positive": false,
                  "by_person": {
                    "0": 14.0,
                    "1": 5.5,
                    "2": 6.0,
                    "3": 7.0,
                    "4": 0.5,
                    "5": 4.0,
                    "6": -1.5,
                    "7": -10.0,
                    "8": 6.0
                  },
                  "by_seed": {
                    "14": -1.0,
                    "15": 8.0
                  },
                  "mean": 3.5
                },
                "hand_to_other_G-B": {
                  "both_positive": true,
                  "by_person": {
                    "0": 3.5,
                    "1": 41.0,
                    "2": 11.0,
                    "3": 32.5,
                    "4": 8.5,
                    "5": 23.5,
                    "6": 3.5,
                    "7": -5.0,
                    "8": 7.5
                  },
                  "by_seed": {
                    "14": 13.222222222222221,
                    "15": 14.777777777777779
                  },
                  "mean": 14.0
                },
                "hand_to_other_G-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 17.5,
                    "1": 5.5,
                    "2": 44.5,
                    "3": -9.0,
                    "4": 9.0,
                    "5": 5.5,
                    "6": 8.5,
                    "7": -7.5,
                    "8": -14.0
                  },
                  "by_seed": {
                    "14": 7.111111111111111,
                    "15": 6.222222222222222
                  },
                  "mean": 6.666666666666667
                },
                "hand_to_other_G-S": {
                  "both_positive": true,
                  "by_person": {
                    "0": -3.0,
                    "1": 9.5,
                    "2": -3.5,
                    "3": 20.0,
                    "4": 6.5,
                    "5": 15.0,
                    "6": -3.5,
                    "7": -8.0,
                    "8": 4.0
                  },
                  "by_seed": {
                    "14": 2.4444444444444446,
                    "15": 5.777777777777778
                  },
                  "mean": 4.111111111111111
                },
                "hand_to_other_S-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 20.5,
                    "1": -4.0,
                    "2": 48.0,
                    "3": -29.0,
                    "4": 2.5,
                    "5": -9.5,
                    "6": 12.0,
                    "7": 0.5,
                    "8": -18.0
                  },
                  "by_seed": {
                    "14": 4.666666666666667,
                    "15": 0.4444444444444444
                  },
                  "mean": 2.5555555555555554
                },
                "left_hits_A-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -13.5,
                    "1": 8.5,
                    "2": -17.5,
                    "3": 30.0,
                    "4": 3.5,
                    "5": 5.5,
                    "6": -2.0,
                    "7": 9.0,
                    "8": -4.5
                  },
                  "by_seed": {
                    "14": 0.6666666666666666,
                    "15": 3.5555555555555554
                  },
                  "mean": 2.111111111111111
                },
                "left_hits_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": 4.0,
                    "1": 12.5,
                    "2": 17.5,
                    "3": -10.0,
                    "4": -3.5,
                    "5": -7.5,
                    "6": -5.0,
                    "7": 0.0,
                    "8": 1.0
                  },
                  "by_seed": {
                    "14": -3.3333333333333335,
                    "15": 5.333333333333333
                  },
                  "mean": 1.0
                },
                "left_hits_B-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": -15.5,
                    "1": 8.0,
                    "2": -29.5,
                    "3": 46.0,
                    "4": 7.0,
                    "5": 19.0,
                    "6": 4.5,
                    "7": 9.5,
                    "8": -4.5
                  },
                  "by_seed": {
                    "14": 7.777777777777778,
                    "15": 2.111111111111111
                  },
                  "mean": 4.944444444444445
                },
                "left_hits_B-S": {
                  "both_positive": true,
                  "by_person": {
                    "0": 2.0,
                    "1": 12.0,
                    "2": 5.5,
                    "3": 6.0,
                    "4": 0.0,
                    "5": 6.0,
                    "6": 1.5,
                    "7": 0.5,
                    "8": 1.0
                  },
                  "by_seed": {
                    "14": 3.7777777777777777,
                    "15": 3.888888888888889
                  },
                  "mean": 3.8333333333333335
                },
                "left_hits_G-A": {
                  "both_positive": false,
                  "by_person": {
                    "0": -9.0,
                    "1": -10.0,
                    "2": -1.5,
                    "3": 1.0,
                    "4": 4.0,
                    "5": -3.0,
                    "6": 1.5,
                    "7": 2.5,
                    "8": -3.5
                  },
                  "by_seed": {
                    "14": -0.6666666666666666,
                    "15": -3.3333333333333335
                  },
                  "mean": -2.0
                },
                "left_hits_G-B": {
                  "both_positive": false,
                  "by_person": {
                    "0": -7.0,
                    "1": -9.5,
                    "2": 10.5,
                    "3": -15.0,
                    "4": 0.5,
                    "5": -16.5,
                    "6": -5.0,
                    "7": 2.0,
                    "8": -3.5
                  },
                  "by_seed": {
                    "14": -7.777777777777778,
                    "15": -1.8888888888888888
                  },
                  "mean": -4.833333333333333
                },
                "left_hits_G-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -22.5,
                    "1": -1.5,
                    "2": -19.0,
                    "3": 31.0,
                    "4": 7.5,
                    "5": 2.5,
                    "6": -0.5,
                    "7": 11.5,
                    "8": -8.0
                  },
                  "by_seed": {
                    "14": 0.0,
                    "15": 0.2222222222222222
                  },
                  "mean": 0.1111111111111111
                },
                "left_hits_G-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -5.0,
                    "1": 2.5,
                    "2": 16.0,
                    "3": -9.0,
                    "4": 0.5,
                    "5": -10.5,
                    "6": -3.5,
                    "7": 2.5,
                    "8": -2.5
                  },
                  "by_seed": {
                    "14": -4.0,
                    "15": 2.0
                  },
                  "mean": -1.0
                },
                "left_hits_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -17.5,
                    "1": -4.0,
                    "2": -35.0,
                    "3": 40.0,
                    "4": 7.0,
                    "5": 13.0,
                    "6": 3.0,
                    "7": 9.0,
                    "8": -5.5
                  },
                  "by_seed": {
                    "14": 4.0,
                    "15": -1.7777777777777777
                  },
                  "mean": 1.1111111111111112
                },
                "nll_group_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.005623646560188794,
                    "1": -0.005297398083732752,
                    "2": 0.022150160886128756,
                    "3": -0.020806776357894796,
                    "4": -0.07927242420436065,
                    "5": 0.1446306185023326,
                    "6": -0.05101259991703841,
                    "7": 0.028968689770714956,
                    "8": -0.03253620228655685
                  },
                  "by_seed": {
                    "14": 0.0074070274991433725,
                    "15": -0.004640868639191892
                  },
                  "mean": 0.0013830794299757403
                },
                "nll_group_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.03374503951368918,
                    "1": -0.027232249517832763,
                    "2": -0.019931683123748295,
                    "3": -0.03243622785433731,
                    "4": -0.06723558178165989,
                    "5": 0.15759528044156146,
                    "6": 0.00010555004312948202,
                    "7": -0.020541559546301824,
                    "8": -0.011108780381715422
                  },
                  "by_seed": {
                    "14": -0.01178275920966402,
                    "15": -0.0003350832869123657
                  },
                  "mean": -0.006058921248288194
                },
                "nll_group_B-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.025872605916618663,
                    "1": -0.0009158704339379264,
                    "2": 0.02176802573969483,
                    "3": 0.021919281111730804,
                    "4": 0.028211254015088227,
                    "5": -0.11534268362954181,
                    "6": -0.033618500968868315,
                    "7": 0.04905554402444898,
                    "8": -0.017845081838399834
                  },
                  "by_seed": {
                    "14": 0.0010195637435907704,
                    "15": -0.005662991757627744
                  },
                  "mean": -0.0023217140070184872
                },
                "nll_group_B-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.01349608015725931,
                    "1": -0.022850721868037938,
                    "2": -0.02031381827018222,
                    "3": 0.010289829615288293,
                    "4": 0.04024809643778898,
                    "5": -0.10237802169031296,
                    "6": 0.017499648991299577,
                    "7": -0.000454705292567803,
                    "8": 0.0035823400664415916
                  },
                  "by_seed": {
                    "14": -0.018170222965216625,
                    "15": -0.0013572064053482176
                  },
                  "mean": -0.00976371468528242
                },
                "nll_group_G-A": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.018560167283940693,
                    "1": 0.021177498790800053,
                    "2": 0.002112493917213437,
                    "3": 0.0017032056600590484,
                    "4": 0.012102581295074744,
                    "5": 0.026288460397348667,
                    "6": 0.00957422655944748,
                    "7": -0.01557702327802149,
                    "8": 0.0314170438765044
                  },
                  "by_seed": {
                    "14": 0.006122381066042564,
                    "15": 0.01773509771226122
                  },
                  "mean": 0.011928739389151892
                },
                "nll_group_G-B": {
                  "both_positive": true,
                  "by_person": {
                    "0": -0.0016887920724891758,
                    "1": 0.016795971141005228,
                    "2": 0.0024946290636473634,
                    "3": -0.04102285180956655,
                    "4": -0.09538109692437413,
                    "5": 0.2862617625292231,
                    "6": -0.007819872388722615,
                    "7": -0.03566387753175551,
                    "8": 0.01672592342834739
                  },
                  "by_seed": {
                    "14": 0.012509844821595166,
                    "15": 0.01875722083069707
                  },
                  "mean": 0.01563353282614612
                },
                "nll_group_G-M4": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.024183813844129487,
                    "1": 0.0158801007070673,
                    "2": 0.024262654803342193,
                    "3": -0.019103570697835748,
                    "4": -0.0671698429092859,
                    "5": 0.17091907889968128,
                    "6": -0.04143837335759093,
                    "7": 0.013391666492693466,
                    "8": -0.0011191584100524454
                  },
                  "by_seed": {
                    "14": 0.013529408565185938,
                    "15": 0.013094229073069329
                  },
                  "mean": 0.013311818819127633
                },
                "nll_group_G-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.015184872229748486,
                    "1": -0.0060547507270327094,
                    "2": -0.017819189206534858,
                    "3": -0.03073302219427826,
                    "4": -0.05513300048658515,
                    "5": 0.18388374083891013,
                    "6": 0.009679776602576962,
                    "7": -0.036118582824323314,
                    "8": 0.02030826349478898
                  },
                  "by_seed": {
                    "14": -0.005660378143621457,
                    "15": 0.017400014425348855
                  },
                  "mean": 0.005869818140863699
                },
                "nll_group_S-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.03936868607387797,
                    "1": 0.02193485143410001,
                    "2": 0.04208184400987705,
                    "3": 0.011629451496442511,
                    "4": -0.012036842422700755,
                    "5": -0.01296466193922885,
                    "6": -0.05111814996016789,
                    "7": 0.04951024931701678,
                    "8": -0.021427421904841426
                  },
                  "by_seed": {
                    "14": 0.019189786708807395,
                    "15": -0.004305785352279527
                  },
                  "mean": 0.0074420006782639336
                },
                "nll_within_A-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.03374364949595321,
                    "1": -0.04714600193226762,
                    "2": -0.06821701308909822,
                    "3": -0.053051809699509705,
                    "4": -0.09086770881336831,
                    "5": -0.07211206391793817,
                    "6": -0.09605051418898969,
                    "7": -0.028850843625020883,
                    "8": 0.0984353958495724
                  },
                  "by_seed": {
                    "14": -0.04291576495471111,
                    "15": -0.044107392581416306
                  },
                  "mean": -0.04351157876806371
                },
                "nll_within_A-S": {
                  "both_positive": false,
                  "by_person": {
                    "0": -0.04339420003914146,
                    "1": 0.0019368081870982656,
                    "2": 0.001175445523506513,
                    "3": -0.04521014366622439,
                    "4": -0.011922493195393513,
                    "5": -0.011255962403601605,
                    "6": 0.009725959828412109,
                    "7": -0.0008950446840431947,
                    "8": -0.07984311500969399
                  },
                  "by_seed": {
                    "14": -0.02423132609566682,
                    "15": -0.01569817289524013
                  },
                  "mean": -0.019964749495453474
                },
                "nll_within_B-M4": {
                  "both_positive": false,
                  "by_person": {
                    "0": 0.009650550543188308,
                    "1": -0.04908281011936583,
                    "2": -0.06939245861260471,
                    "3": -0.007841666033285205,
                    "4": -0.07894521561797477,
                    "5": -0.06085610151433657,
                    "6": -0.1057764740174018,
                    "7": -0.027955798940977716,
                    "8": 0.17827851085926638
                  },
                  "by_seed": {
                    "14": -0.018684438859044243,
                    "15": -0.02840921968617618
                  },
                  "mean": -0.02354682927261021
                },
                "nll_within_B-S": {
                  "both_positive": true,
                  "by_person": {
                    "0": 5.551115123125783e-17,
                    "1": 5.551115123125783e-17,
                    "2": 2.7755575615628914e-17,
                    "3": 1.1102230246251565e-16,
                    "4": 2.7755575615628914e-17,
                    "5": 0.0,
                    "6": 0.0,
                    "7": -2.7755575615628914e-17,
                    "8": 0.0
                  },
                  "by_seed": {
                    "14": 4.3175339846533866e-17,
                    "15": 1.2335811384723961e-17
                  },
                  "mean": 2.7755575615628914e-17
                },
                "nll_within_G-A": {
                  "both_positive": true,
                  "by_person": {
                    "0": 0.050579700232142
```
